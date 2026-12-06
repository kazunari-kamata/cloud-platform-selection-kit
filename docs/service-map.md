# 主要サービス対応表

## 前提

この表は、比較の入口を作るための概略対応表です。機能、責任分界、サービスレベル、料金、利用可能なリージョンは同一ではありません。名称が近くても「置き換え可能」とは判断せず、対象ワークロードの要件を [評価方法](evaluation-method.md) で検証してください。

## 基盤・開発・運用

| 領域 | AWS | Azure | Google Cloud | 比較の着眼点 |
| --- | --- | --- | --- |
| 組織・アカウント階層 | AWS Organizations、AWS Control Tower | Management Groups、Azure Landing Zones | Resource hierarchy、Landing zones | 課金分離、ポリシー適用、監査ログ集約、委任管理 |
| ID・アクセス管理 | AWS IAM、IAM Identity Center | Microsoft Entra ID、Azure RBAC | Cloud IAM、Cloud Identity | 人・サービス・外部 ID の認証、最小権限、特権操作、監査 |
| 仮想ネットワーク | Amazon VPC | Azure Virtual Network | Virtual Private Cloud | アドレス設計、DNS、プライベート接続、出口制御、オンプレミス接続 |
| VM | Amazon EC2 | Azure Virtual Machines | Compute Engine | OS・パッチ・可用性・イメージ・容量予約の責任 |
| コンテナのレジストリ | Amazon ECR | Azure Container Registry | Artifact Registry | イメージ署名・脆弱性検査・権限・保持期間 |
| マネージドコンテナ | AWS App Runner、Amazon ECS on AWS Fargate | Azure Container Apps | Cloud Run | HTTP/TCP、ジョブ、イベント、スケールゼロ、VPC 接続、リビジョン管理 |
| マネージド Kubernetes | Amazon EKS | AKS | GKE | ノード、アップグレード、ネットワークポリシー、ワークロード ID、拡張機能 |
| 関数・イベント実行 | AWS Lambda | Azure Functions | Cloud Run functions | トリガー、実行時間、並列数、再試行、ローカル開発、観測性 |
| API 管理 | Amazon API Gateway | Azure API Management | Apigee、API Gateway | 認証、レート制限、バージョニング、開発者ポータル、内部 API |
| CI/CD・IaC | AWS CDK、AWS CloudFormation | Bicep、ARM templates | Terraform、Google Cloud の IaC 選択肢 | 既存パイプライン、状態管理、レビュー、シークレット、ドリフト検知 |
| 監視・ログ | Amazon CloudWatch、AWS X-Ray | Azure Monitor、Application Insights | Cloud Monitoring、Cloud Logging、Cloud Trace | メトリクス・ログ・トレース相関、保持、アラート、SIEM 連携 |
| シークレット・鍵 | AWS Secrets Manager、AWS KMS | Azure Key Vault | Secret Manager、Cloud KMS | ローテーション、アプリ ID、暗号鍵管理、監査、復旧 |

## データ・統合・AI

| 領域 | AWS | Azure | Google Cloud | 比較の着眼点 |
| --- | --- | --- | --- |
| オブジェクトストレージ | Amazon S3 | Azure Blob Storage | Cloud Storage | データ保護、ライフサイクル、暗号化、イベント、データ転送 |
| リレーショナル DB | Amazon RDS、Amazon Aurora | Azure SQL Database、Azure Database 系サービス | Cloud SQL、AlloyDB | 互換エンジン、HA、バックアップ、接続、移行、運用責任 |
| NoSQL | Amazon DynamoDB | Azure Cosmos DB | Firestore、Bigtable | パーティション、整合性、クエリ、グローバル複製、容量課金 |
| DWH・分析 | Amazon Redshift | Microsoft Fabric Warehouse、Azure データサービス | BigQuery | SQL、同時実行、取込、カタログ、BI、コンピュート課金 |
| ストリーム・イベント | Amazon Kinesis、Amazon SQS/SNS/EventBridge | Event Hubs、Service Bus、Event Grid | Pub/Sub、Eventarc | 順序、配信保証、再試行、DLQ、保持、スキーマ |
| ETL・データ処理 | AWS Glue、Amazon EMR | Azure Data Factory、Azure Databricks、Fabric | Dataflow、Dataproc、BigQuery | バッチ/ストリーム、言語、運用、カタログ、データ品質 |
| 機械学習・生成 AI | Amazon Bedrock、Amazon SageMaker | Microsoft Foundry、Azure Machine Learning | Vertex AI | モデル、リージョン、評価、データ境界、ガードレール、MLOps |

## 対応表の使い方

1. ワークロードで必要な行だけを残します。利用しない領域まで採点すると、サービス数の比較になりやすくなります。
2. 各セルから一つの具体的な実装候補を選びます。例えば「マネージドコンテナ」と「Kubernetes」は別案として扱います。
3. 次の差分を、公式ドキュメントと PoC で確認します。

   - 対象リージョン、可用性ゾーン、データ所在地
   - ID、プライベートネットワーク、DNS、証明書、秘密情報の連携
   - スケール上限、実行時間、コネクション、API 制限
   - 可観測性データの保持、検索、外部エクスポート、費用
   - バックアップ、復元、削除保護、障害時の運用手順
   - 料金計算に含まれる実行・ストレージ・転送・サポート・人件費

## 共通化できるものと、無理に共通化しないもの

複数クラウドを比較・併用する場合、次の区別を先に置くと判断しやすくなります。

| 種別 | 例 | 方針 |
| --- | --- | --- |
| できるだけ共通化する | Git の運用、アプリケーションのテスト、コンテナイメージの規約、OpenTelemetry の計装、Terraform の設計原則 | 開発体験と統制を揃えます。ただし各クラウドの責任分界まで隠さないようにします。 |
| クラウド固有として設計する | IAM/RBAC、ネットワーク、鍵管理、監視・請求、マネージド DB、障害対応 | 共通抽象化のために安全性・可観測性・運用性を下げないよう、固有の設計と担当を記録します。 |
| 移植性の検証対象にする | データ形式、API 契約、キューのメッセージ形式、バックアップ出力、CI/CD 定義 | 移行頻度と退出要件に応じて、変換手順と復元試験を用意します。 |

各クラウドの Well-Architected 系ガイドは、信頼性、セキュリティ、運用、性能、コストをトレードオフとして扱います。このキットの評価軸も同じ考え方で、単一の総合順位ではなく「要件に対する根拠」を残すことを目的にしています。参照先は[公式情報一覧](../references.md)です。
