# AI Workflow Automation Case Study

採用オペレーション向けに、AI 実行基盤と運用ダッシュボードを設計・実装したケーススタディです。

対象業務では、採用プラットフォームごとに CLI コマンドを更新・実行し、送信状況やヒアリング内容を Slack、CLI、Notion に分散して管理していました。この構造を、Slack から自然言語で確認・更新・承認・実行できる業務導線へ再設計しました。

AI は実行主体ではなく、計画生成と要約に使っています。実行可否は Control Plane、Policy Gate、Command Registry、Job Queue、State Store、Audit / Observability で制御し、外部候補者への送信のような副作用を持つ処理は承認、冪等性、監査証跡、サンドボックス実行を通して扱いました。

## Results

- 最大で社員 1 人あたり月 20 時間の工数削減
- チーム全体で約 60 時間 / 月を削減
- コマンド更新時間を約 4 分の 1 に圧縮
- 送信数確認を 10 分から 1 分へ短縮

## Documents

1. [Case Study](case-study.md)
2. [Architecture](docs/architecture.md)
3. [Security Design](docs/security.md)
4. [Reliability Design](docs/reliability.md)
5. [Operations Workflow](docs/operations-workflow.md)
6. [Dashboard Design](docs/dashboard-design.md)
7. [Results](docs/results.md)

## Public Data Policy

この repository には、実コード、実クライアント名、候補者情報、認証情報、実コマンド、内部トークン、詳細な運用手順は含めていません。

公開対象は、機密情報ではなく設計判断です。Control Plane、Policy Gate、Command Registry、Job Queue、State Store、Audit / Observability の責務分離、承認フロー、冪等性、監査、サンドボックス、レート制御、reconciliation の設計を中心にまとめています。
