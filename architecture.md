# Architecture

採用オペレーションで AI を使う場合、重要なのは自然言語で依頼できることよりも、外部副作用を持つ処理をどう制御するかです。

この構成では、AI が直接 CLI を実行しません。Slack からの自然言語依頼を Control Plane が受け付け、Openclaw が実行計画を生成し、Policy Gate と Command Registry が許可された Action DSL へ制限し、Job Queue と Sandbox Worker が隔離環境で実行します。実行状態は State Store、現場向けの運用状態は Notion、証跡は Audit / Observability に分けて管理します。

## System Overview

```mermaid
flowchart LR
    User[運用担当者 / 承認者]
    Slack[Slack\n操作インターフェース]
    CP[Control Plane\n受付・状態管理・承認]
    Agent[Openclaw\n計画生成・要約]
    Policy[Policy Gate\n権限・承認・しきい値]
    Registry[Command Registry\nAction DSL定義]
    Queue[Job Queue\n非同期実行・冪等性]
    Worker[Sandbox Worker\nDocker / AWS]
    Browser[CLI / Playwright\n採用プラットフォーム操作]
    State[State Store\nrequest/job/idempotency]
    Outbox[Outbox / Projection Queue\nNotion反映]
    Recon[Reconciliation Job\nプラットフォーム照合]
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
    Worker --> Browser
    Browser --> Worker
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

## Layer Responsibilities

| レイヤー | 責務 | 技術的な価値 |
| --- | --- | --- |
| Slack | 自然言語の入口、確認、承認、通知 | 現場導線を変えずに運用へ組み込む |
| Control Plane | 依頼受付、状態遷移、承認、ジョブ登録 | AI と実行基盤を直接つながない |
| Openclaw | 依頼解釈、計画生成、結果要約 | AI を実行主体ではなく計画支援に使う |
| Policy Gate | 権限、承認、許可操作、件数しきい値の検証 | 誤実行を設計で止める |
| Command Registry | 実行可能な業務操作と Action DSL の定義 | 任意シェル実行を避ける |
| Job Queue | 非同期実行、タイムアウト、リトライ、冪等性、レート制御 | Slack リクエストと長時間実行を分離する |
| Sandbox Worker | Docker / AWS 上の隔離実行 | 実行範囲、通信範囲、書き込み範囲を限定する |
| CLI / Playwright | 採用プラットフォームの実操作 | UI 変更や送信前確認に耐える |
| State Store | 内部実行状態、承認、冪等キー | Notion 更新失敗時も実行事実を失わない |
| Operations Store | Notion への運用状態投影 | 現場向けに進捗、条件、次回アクションを提示する |
| Audit / Observability | 構造化ログ、監査、メトリクス | 成果数値と運用品質を説明可能にする |
| Outbox / Reconciliation | Notion 再投影、外部状態照合 | 外部副作用後の状態不整合を復旧する |

## Policy Gate

Policy Gate は、AI 実行基盤の中で最も重要な境界です。Openclaw の計画をそのまま実行せず、許可された操作かどうかを機械的に判定します。

判定項目:

- Slack ユーザーが操作権限を持つか
- 対象クライアントを操作できる担当者か
- 実行操作が Command Registry に登録されているか
- 引数がスキーマに合っているか
- 送信件数がしきい値を超えていないか
- dry-run が完了しているか
- 承認者の明示的な承認があるか
- 前回実行との重複がないか

```mermaid
flowchart TD
    Plan[AIが生成した実行計画]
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

## Command Registry and Action DSL

Command Registry は、実行できる業務操作の allowlist です。自然言語から任意のシェルコマンドを作って実行するのではなく、実行対象を型付き Action DSL として定義します。

```text
Action {
  action_id: "execute_send"
  client_id: "Client-A"
  platform: "Platform-1"
  mode: "dry_run" | "execute"
  filters: {...}
  approval_id: "appr_..."
  requested_by: "user_..."
}
```

| 操作ID | 操作内容 | 承認 | dry-run | 主な検証 |
| --- | --- | --- | --- | --- |
| `check_send_status` | 送信済み数・未送信数を確認 | 不要 | 不要 | クライアントID、プラットフォーム種別 |
| `preview_send_plan` | 送信対象と除外条件を確認 | 不要 | 必須 | 件数、除外条件 |
| `update_send_conditions` | 送信条件を更新 | 必要 | 必須 | 差分、更新者、承認者 |
| `execute_send` | 承認済み送信を実行 | 必要 | 必須 | 承認ID、対象件数、冪等キー |
| `mark_manual_review` | 要対応へ移行 | 不要 | 不要 | 理由、担当者 |

## Queue, State, and Audit

送信処理や Playwright 操作は時間がかかり、失敗や中断も起きます。Slack のリクエストに同期して実行せず、Job Queue に積み、Worker が非同期に処理します。

- Slack 依頼時に `request_id`、承認時に `approval_id`、実行時に `job_id` を発行する
- 実行対象、操作ID、対象集合ハッシュ、条件ハッシュ、業務期間から `idempotency_key` を作る
- `approval_id` は監査属性として扱い、`idempotency_key` には含めない
- 同じ冪等キーのジョブは二重登録しない
- 外部送信前に `attempt_id` を State Store と Audit に永続化する
- user / client / platform / account 単位で rate limit と concurrency limit を適用する
- platform / account 単位の backpressure を Control Plane に返す

Notion は現場が見る運用ダッシュボードです。内部ジョブの厳密な状態管理や監査ログは State Store と Audit に分けます。

- Notion: 担当者が見る運用状態、送信済み数、未送信数、要対応事項、次回アクション
- State Store: `request_id`、`plan_id`、`approval_id`、`job_id`、`idempotency_key`、実行状態、エラー分類
- Outbox: State Store から Notion へ投影する予定イベント
- Reconciliation: State Store と採用プラットフォーム側の状態照合
- Audit: 誰が、いつ、何を承認し、どの操作が実行されたか

## Design Decisions

Cron は固定処理には向いていますが、採用条件、ヒアリング内容、クライアント事情が頻繁に変わる業務には弱い。条件変更、承認、例外対応を扱うには、状態管理と人間の承認が必要です。

専用管理画面は定型操作には有効ですが、現場担当者が日常的に使っている Slack 導線を外すと定着コストが上がります。Slack を入口にし、状態管理は State Store、現場表示は Notion に分けることで、既存運用に乗せやすい構成にしました。

AI は自然言語を扱えますが、実行可否の最終判断は任せません。AI は計画生成に使い、実行判断は Policy Gate、承認、Command Registry で制御しました。
