# セキュリティ設計

外部副作用を伴う業務操作を AI 基盤で扱う場合、利便性より境界設計を優先しました。Openclaw が生成した計画をそのまま実行するのではなく、Control Plane → Policy Gate → Command Registry → Job Queue → Sandbox Worker という経路で副作用を制御します。システム全体像とレイヤー構成は [アーキテクチャ](architecture.md) を参照してください。

## リスクと制御

| リスク | 制御 |
| --- | --- |
| 不正または誤った依頼が Slack から入る | Control Plane で `request_id` を発行し、Policy Gate で権限と操作種別を検証する |
| AI が危険な引数や条件を生成する | Command Registry と Action DSL により実行可能な操作を制限する |
| 対象外レコードへの操作が発生する | dry-run、対象件数しきい値、承認 ID、`idempotency_key` で実行前に止める |
| Execution Adapter が対象システムの変化で誤操作する | Platform Adapter による差分検知、証跡保存、NeedsReview 遷移で停止する |
| シークレットや個人情報が露出する | シークレット注入範囲を限定し、Slack 通知とログをマスキングする |
| Notion 更新失敗で状態がずれる | State Store を正とし、Notion 投影を Outbox から再実行する |
| 二重実行が発生する | `job_id` と `idempotency_key` で重複ジョブを排除する |
| 監査が追えなくなる | `plan_hash`、`approval_hash`、`correlation_id` を append-only で記録する |
| 再承認で同じ処理が別ジョブになる | `approval_id` を冪等キーから除外し、操作の同一性は別の stable key で判定する |
| Worker 停止後に外部副作用が未追跡になる | 操作前に `attempt_id` を永続化し、Reconciliation Job で対象システム側と照合する |
| 大量ジョブで対象システムが制限を受ける | `user / tenant / target_system / account` 単位の rate limit と backpressure を適用する |
| 監査ログが改ざんされる | hash chain と WORM 相当の保管・権限分離で保護する |
| シークレット漏えい後に権限が残る | rotation / revoke / emergency stop の手順で無効化する |

## 権限と承認

Slack に投稿できることと、外部システムへの操作を実行できることは分離しています。

操作可能な Slack ワークスペース、チャンネル、ユーザーを限定し、実行依頼・内容確認・承認・管理設定変更の権限を別々に管理します。外部システムへの副作用を伴う処理は、承認者ロールを持つユーザーの明示的な承認なしには開始されません。対象テナントや案件ごとに操作可能な担当者を限定し、権限変更は通常の実行フローとは切り離して監査可能な管理操作として扱います。

## シークレットとログ

シークレットは環境変数またはクラウドのシークレット管理機能から注入します。実行コンテナには処理に必要なシークレットだけを渡し、ソースコード・Slack 投稿・Notion ページ・実行ログには残しません。

Slack 通知とエラーログでは、トークン、Cookie、認証ヘッダー、個人情報をマスクします。Execution Adapter の認証セッションを保存する場合は、保存先・期限・アクセス権限を制限し、各連携先に rotation / revoke 手順を用意します。

## 監査

Slack 依頼、承認、実行開始、実行終了、エラーをイベントとして記録します。承認者が見た計画の `plan_hash`、実行時に照合した `approval_hash`、実行時の Action DSL と引数から生成した `execution_hash`、Slack 依頼から実行完了まで貫通する `correlation_id` を append-only で保管します。

承認者は自分が見た計画の hash を署名します。実行時の Action DSL がその hash と一致しない場合、チェーンが壊れ、計画と実行の乖離が検出されます。エラー時は影響範囲が確定するまで自動再実行しません。
