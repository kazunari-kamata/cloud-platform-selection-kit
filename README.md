# cloud-platform-selection-kit

AWS、Azure、Google Cloud（GCP）を、開発チームがワークロード単位で比較・選定するための Markdown キットです。特定クラウドを一律に推奨するものではありません。機能要件だけでなく、既存の ID・データ基盤、運用責任、セキュリティ境界、退出可能性、実測コストを根拠に選びます。

製品名、料金、利用可能なリージョン、制限は変わります。実装・契約の決定前には、必ず [公式情報一覧](references.md) と対象リージョンの最新情報で確認してください。

## 収録内容

| パス | 用途 |
| --- | --- |
| [docs/use-case-comparison.md](docs/use-case-comparison.md) | 用途別に比較を始めるための論点と候補サービス |
| [docs/service-map.md](docs/service-map.md) | 主要サービスの対応関係と選ぶ際の注意点 |
| [docs/evaluation-method.md](docs/evaluation-method.md) | ゲート、重み付き評価、PoC の進め方 |
| [templates/workload-profile.md](templates/workload-profile.md) | ワークロード要件の整理票 |
| [templates/decision-record.md](templates/decision-record.md) | 選定理由・却下理由を残す ADR 形式の記録 |
| [templates/poc-plan.md](templates/poc-plan.md) | 比較可能な PoC 計画 |
| [examples/b2b-web-api.md](examples/b2b-web-api.md) | B2B Web API を題材にした記入例 |
| [examples/data-analytics.md](examples/data-analytics.md) | 分析基盤を題材にした記入例 |
| [references.md](references.md) | 公式ドキュメントと料金計算機へのリンク |

## 使い方

1. [ワークロード整理票](templates/workload-profile.md)を埋め、必須条件とまだ不明な点を明確にします。
2. [評価方法](docs/evaluation-method.md)のゲートで、満たせない候補を先に除外します。点数が高くても必須条件を満たさない候補は採用しません。
3. [用途別比較](docs/use-case-comparison.md)と[サービス対応表](docs/service-map.md)から、比較する実装候補を各クラウドで一つずつに絞ります。
4. 同じ負荷・データ量・SLO・セキュリティ条件で PoC を実施し、料金計算機の見積もりと実測を記録します。
5. [決定記録](templates/decision-record.md)に採否、トレードオフ、見直し条件、責任者を残します。

## 選定の原則

- **クラウド名ではなくワークロードを選ぶ。** 一つの組織で全ワークロードを同じクラウドに置くことと、クラウドを増やすことは別の判断です。
- **既存資産を要求として扱う。** ID、端末管理、データ所在地、ネットワーク接続、運用スキル、契約やサポート窓口は実装コストに影響します。
- **マネージドサービスの運用境界を確認する。** サーバー管理が減っても、アクセス制御、データ保護、監視、障害対応、アプリケーション更新の責任は残ります。
- **比較は同じ粒度で行う。** 例えばコンテナ API を比較するなら、VM、Kubernetes、関数を混ぜず、可用性・スケール・ネットワーク・監視の条件を揃えます。
- **マルチクラウドは目的を明文化する。** 規制、買収、顧客指定、可用性、特定サービスなどの根拠がない限り、重複する ID、ネットワーク、監視、スキル、サポートのコストを正当化できるか確認します。

## このキットが扱わないこと

- 料金表だけでの最安クラウド判定
- 特定リージョンでの提供可否、法令適合、契約条件の断定
- 性能ベンチマークの一般化
- 完全なサービス一覧や各製品の設定手順

これらはワークロード、リージョン、利用契約、時点で結果が変わるため、PoC と公式情報で検証してください。
