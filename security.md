# Security Design

採用オペレーションでは、AI の利便性よりも、候補者情報、クライアント条件、送信処理を安全に扱う境界設計が重要です。

Slack からの依頼を Control Plane が受け付け、Openclaw が実行計画を作成し、Policy Gate が権限・承認・許可操作を検証したうえで、Job Queue 経由で Docker / AWS 上の Sandbox Worker が CLI と Playwright を実行します。結果は State Store、Notion、Audit / Observability に分けて反映します。

採用プラットフォーム、候補者情報、クライアント条件、送信処理を扱うため、AI エージェントに自由な実行権限を与えません。

## Principles

- AI エージェントに任せるのは、依頼内容の整理、実行計画の作成、結果要約を中心にする
- 本番データや外部候補者に影響する処理は、人間の確認または承認を挟む
- Control Plane、Policy Gate、Command Registry、Job Queue、Sandbox Worker の責務を分ける
- 実行環境、権限、許可コマンド、シークレット、ログを分離して管理する
- State Store を実行制御の正とし、Notion は現場向けの投影先として扱う

## Risk Controls

| リスク | 制御 |
| --- | --- |
| Slack から誤った依頼が入る | Control Plane で request_id を発行し、Policy Gate で権限と操作種別を検証する |
| AI が危険な引数や条件を生成する | Command Registry と Action DSL により実行可能な操作を制限する |
| 対象外候補者への送信が発生する | dry-run、対象件数しきい値、承認ID、idempotency_key で送信前に止める |
| Playwright が UI 変更で誤操作する | Platform Adapter、UI 差分検知、証跡保存、NeedsReview 遷移で停止する |
| シークレットや候補者情報が露出する | シークレット注入範囲を限定し、Slack 通知とログをマスキングする |
| Notion 更新失敗で状態がずれる | State Store を正とし、Notion 投影を再実行する |
| 二重送信が発生する | job_id と idempotency_key で重複ジョブを排除する |
| 監査不能になる | plan_hash、approval_hash、correlation_id を append-only に記録する |
| 承認や Slack 再送で同じ処理が別ジョブになる | approval_id を冪等キーから外し、外部副作用の同一性で stable key を生成する |
| 外部送信後に Worker が停止する | 送信前 attempt 永続化と reconciliation job で採用プラットフォーム側状態を照合する |
| 大量ジョブで採用プラットフォームやアカウントが制限される | user / client / platform / account 単位の rate limit と backpressure を適用する |
| 監査ログが改ざんされる | hash chain または WORM 相当の保管と権限分離を行う |
| シークレット漏えい後に権限が残る | rotation / revoke / emergency stop の手順で無効化する |

## Execution Boundary

Openclaw は実行計画を作ります。実行可否の判断は Policy Gate が行い、実行は Job Queue を通し、Sandbox Worker が許可された業務操作だけを処理します。

```mermaid
flowchart LR
    Slack[Slack依頼]
    CP[Control Plane\n状態・承認管理]
    AI[Openclaw\n計画生成]
    Policy[Policy Gate\n権限・承認・しきい値]
    Registry[Command Registry\n許可操作]
    Queue[Job Queue\n冪等性・非同期実行]
    Worker[Sandbox Worker\nDocker / AWS]
    Audit[Audit Log]

    Slack --> CP
    CP --> AI
    AI --> CP
    CP --> Policy
    Policy --> Registry
    Policy -- OK --> Queue
    Policy -- NG --> CP
    Queue --> Worker
    CP --> Audit
    Policy --> Audit
    Worker --> Audit
```

## Permission and Approval

Slack に投稿できることと、本番処理を実行できることは分けて扱います。

- 操作可能な Slack ワークスペース、チャンネル、ユーザーを限定する
- 実行依頼、内容確認、承認、管理設定変更の権限を分ける
- 本番データに影響する処理は、承認者ロールを持つユーザーの明示的な承認を要求する
- 実行対象のクライアントや案件ごとに、操作可能な担当者を限定する
- 権限変更は通常の実行フローとは分け、監査可能な管理操作として扱う

## Secrets and Logs

Slack トークン、Notion API キー、採用プラットフォームの認証情報、Openclaw や関連 API のキーは、ソースコード、Slack 投稿、Notion ページ、実行ログに残しません。

- シークレットは環境変数またはクラウドのシークレット管理機能から注入する
- 実行コンテナには処理に必要なシークレットだけを渡す
- Slack 通知やエラーログではトークン、Cookie、認証ヘッダー、候補者の個人情報をマスクする
- Playwright の認証セッションを保存する場合は、保存先、期限、アクセス権限を制限する
- Slack、Notion、採用プラットフォーム、Playwright session それぞれに rotation / revoke 手順を用意する

## Audit

AI 実行基盤では、何が、誰の依頼で、どの条件で、いつ実行され、どの結果になったかを追跡できることが重要です。ただし、ログに候補者情報やシークレットを残しすぎると別のリスクが生まれます。

- Slack 依頼、承認、実行開始、実行終了、エラーをイベントとして記録する
- 実行した許可操作、引数の要約、対象案件 ID、実行者、承認者、実行時刻を記録する
- 承認対象の `plan_hash` と、実行時の `approval_hash` を記録する
- 実行時 Action DSL とパラメータの `execution_hash` を記録する
- Slack 依頼から実行完了までを追跡する `correlation_id` を記録する
- 標準出力やエラー出力は、機密情報をマスクして保存する
- エラー時は影響範囲が不明なまま自動再実行しない
