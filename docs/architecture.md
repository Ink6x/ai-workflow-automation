# アーキテクチャ

このシステムの設計の核心は一つです。Openclaw が実行計画を生成しますが、外部副作用を伴う操作は Policy Gate の検証と人間の承認を通過するまで実行されません。

agent-with-tools 構成は選びませんでした。ツールを直接呼べるエージェントは、プロンプト品質に依存してフェイルクローズします。必要だったのは、AI の出力とは独立してスキーマで機械的に閉じられるゲートでした。

## システム全体像

```mermaid
flowchart LR
    User[運用担当者 / 承認者]
    Slack[Slack\n操作インターフェース]
    CP[Control Plane\n受付・状態管理・承認]
    Agent[Openclaw\n計画生成・要約]
    Policy[Policy Gate\n権限・承認・しきい値]
    Registry[Command Registry\nAction DSL定義]
    Queue[Job Queue\n非同期実行・冪等性]
    Worker[Sandbox Worker\nコンテナ隔離環境]
    Adapter[Execution Adapter\n対象システム操作]
    State[State Store\nrequest/job/idempotency]
    Outbox[Outbox / Projection Queue\nNotion反映]
    Recon[Reconciliation Job\nシステム照合]
    Store[Operations Store\nNotion projection]
    Audit[Audit / Observability\n構造化ログ・監査]

    User --> Slack
    Slack --> CP
    CP --> Agent
    Agent --> CP
    CP --> Policy
    Policy --> Registry
    Policy --> State
    Policy -- 許可済み --> Queue
    Policy -- 要対応 --> Slack
    Queue --> Worker
    Queue --> State
    Queue --> Recon
    Worker --> State
    Worker --> Audit
    Worker --> Adapter
    Adapter --> Worker
    Worker --> Outbox
    Outbox --> Store
    Recon --> State
    Recon --> Audit
    CP --> State
    CP --> Store
    CP --> Audit
    Slack --> Audit
    Store --> Agent
```

## レイヤー構成

**Slack** は自然言語の入口であり、確認通知と承認インターフェースを兼ねます。担当者が日常的に使っているチャンネルをそのまま操作窓口にすることで、専用 UI を別途作るより定着コストを下げられました。

**Control Plane** は依頼受付、状態遷移、承認管理、ジョブ登録を担います。AI と実行基盤を直接つなぐのではなく Control Plane を経由させることで、依頼の追跡と状態管理を一元化しました。

**Openclaw** は依頼の解釈、実行計画の生成、処理結果の要約を担います。AI が実行するのではなく、AI が計画し、人間と Policy Gate が実行を許可する構成です。

**Policy Gate** は権限、承認、許可操作、件数しきい値、dry-run 完了、冪等キーの重複を機械的に検証します。Openclaw の出力をそのまま実行せず、型付き Action DSL との照合を必ず挟みます。

**Command Registry** は実行可能な業務操作の allowlist です。自然言語から任意コマンドを生成して実行するのではなく、型付き Action DSL として定義された操作のみを受け付けます。

**Job Queue** は非同期実行、タイムアウト管理、リトライ、冪等性制御、レート制限を担います。Slack のリクエストと長時間実行を切り離し、対象システムの backpressure を Control Plane に返します。

**Sandbox Worker** はコンテナ隔離環境で動作し、Execution Adapter 経由で対象システムを操作します。実行範囲、通信範囲、書き込み範囲を限定することで、副作用の影響を封じ込めます。

**State Store** は `request_id`、`plan_id`、`approval_id`、`job_id`、`idempotency_key`、実行状態、エラー分類を管理します。Notion の更新が失敗しても実行事実を失わないよう、State Store を正として扱います。

**Outbox / Reconciliation** は State Store から Notion への投影と、対象システムとの状態照合を担います。この 2 つが両方必要な理由は後述します。

**Audit / Observability** は構造化ログと監査証跡を append-only で記録します。誰が、何を承認し、どの操作が実行されたかを追跡できることが、システムの説明可能性を担保します。

## Policy Gate

判定項目：

- Slack ユーザーが操作権限を持つか
- 対象テナントを操作できる担当者か
- 実行操作が Command Registry に登録されているか
- 引数が Action DSL スキーマに合っているか
- 対象件数がしきい値内か
- dry-run が完了しているか
- 承認者の明示的な承認があるか
- 同一 `idempotency_key` のジョブが未実行か

```mermaid
flowchart TD
    Plan[Openclaw が生成した実行計画]
    Auth[ユーザー権限確認]
    Command[許可操作確認]
    Args[引数スキーマ検証]
    Impact[影響範囲・件数判定]
    Approval{承認が必要か}
    Approved{承認済みか}
    Enqueue[ジョブ登録]
    Hold[要対応として保留]
    Reject[拒否]

    Plan --> Auth
    Auth -- NG --> Reject
    Auth -- OK --> Command
    Command -- NG --> Reject
    Command -- OK --> Args
    Args -- NG --> Reject
    Args -- OK --> Impact
    Impact -- しきい値超過 --> Hold
    Impact -- OK --> Approval
    Approval -- No --> Enqueue
    Approval -- Yes --> Approved
    Approved -- Yes --> Enqueue
    Approved -- No --> Hold
```

## Command Registry と Action DSL

Command Registry は許可された業務操作の allowlist です。自然言語から任意シェルコマンドを生成するのではなく、型付き Action DSL として実行可能な操作を定義します。

```text
Action {
  action_id:     "execute_action"
  tenant_id:     "tenant-a"
  target_system: "system-1"
  mode:          "dry_run" | "execute"
  selector:      {...}
  approval_id:   "appr_..."
  requested_by:  "user_..."
}
```

| 操作 ID | 内容 | 承認 | dry-run |
| --- | --- | :---: | :---: |
| `check_status` | 処理済み数・未処理数の確認 | 不要 | 不要 |
| `preview_plan` | 実行対象と除外条件の確認 | 不要 | 必須 |
| `update_conditions` | 実行条件の更新 | 必要 | 必須 |
| `execute_action` | 承認済み実行 | 必要 | 必須 |
| `mark_manual_review` | 要対応への移行 | 不要 | 不要 |

## State, Idempotency, Outbox, Reconciliation

ジョブ実行は非同期で、失敗・中断・再試行が起きます。以下の原則で制御しました。

**冪等キーの構成**

```
idempotency_key = hash(action_id + target_set + selector + business_period)
```

`approval_id` は意図的に除外しています。最初は含めていましたが、Slack のネットワーク再送で再承認が発行されたとき、同一操作が別ジョブとして登録されて二重実行になりました。`approval_id` は承認の監査属性であり、操作の同一性とは分離すべきです。

**State Store を正とし、Notion を投影先として扱う理由**

Notion の API は eventual consistency で rate limit があります。Notion への反映が失敗しても、実行事実は失ってはなりません。State Store に実行状態を持ち、Outbox 経由で Notion に投影する構成にすることで、Notion 障害と実行制御の影響を切り分けました。

**Outbox と Reconciliation の両方が必要な理由**

Outbox は State Store の状態変化を Notion へ前向きに伝播します。Reconciliation は対象システム側の実状態を State Store と照合して乖離を検出します。Worker がクラッシュした場合、Outbox イベントが書き込まれていないことはあります。しかし対象システムへの副作用はすでに発生している可能性があります。Reconciliation がなければ、その副作用は追跡不能になります。

**外部副作用前の `attempt_id` 永続化**

対象システムへの操作実行前に `attempt_id` を State Store と Audit に書き込みます。Worker が操作後にクラッシュしても、どの試行が副作用を起こしたかを追跡できます。これがないと、属因不明の外部副作用が残ります。

**rate limit の粒度**

`user / tenant / target_system / account` 単位でレート制限と同時実行制限を適用し、backpressure を Control Plane に返します。対象システムのアカウント単位で制限が異なるため、account 単位が最小粒度として必要でした。

## 設計判断の記録

**Cron を使わなかった理由**  
対象システムの実行条件、ヒアリング内容、運用状況が頻繁に変わる業務では、固定スケジュールでの自動実行より、条件確認・承認・例外対応に人が介在できる構造の方が適切でした。Cron は条件が安定した定型処理に向いています。

**専用管理画面を作らなかった理由**  
担当者が日常的に使っている Slack を操作窓口にする方が定着コストは低い。専用 UI を別途作るより、Slack に状態通知・承認フローを乗せる設計を選びました。状態の管理は State Store と Notion が担うため、UI はなくても制御できます。

**agent-with-tools を使わなかった理由**  
ツールを直接呼べるエージェントは、プロンプト品質に依存してフェイルクローズします。Policy Gate という独立した検証レイヤーを置くことで、AI の出力品質に関わらず、スキーマで機械的に副作用をゲートできます。「tool-calling agents fail closed only as well as the prompt」は設計の出発点でした。

**Notion をコントロールプレーンの State Store にしなかった理由**  
Notion の eventual consistency と API rate limit は、実行制御の状態管理に不適切です。State Store を別に持ち、Notion を運用表示の投影先として扱うことで、Notion 障害と実行制御の影響範囲を切り分けました。

## 変えるとしたら

Reconciliation のトリガーは現状ポーリングです。対象システムが webhook を提供しているなら、それを使う方が状態ずれの検出が速くなります。

Command Registry の DSL 定義の追加・変更を運用担当者が自分でできる管理 UI がありません。条件変更のたびに開発者が介在する構造は長期的に摩擦になるので、DSL の管理を担当者に委譲できる設計にすべきでした。

Slack 通知のロジックが Control Plane に混在しています。通知チャンネルを増やすたびに Control Plane が肥大化するため、通知専用レイヤーとして切り出すべきでした。
