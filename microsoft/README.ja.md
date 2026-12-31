# Microsoft Corporation・日本マイクロソフト 企業研究（2026年）

[English](README.md) | [企業研究トップ](../README.ja.md)

**公開情報の確認基準日：2026-12-31 JST**

- [Microsoft本社の月別索引：108件](2026-timeline.md)：公式本社ブログ、決算、主要製品・技術の補足資料。
- [日本法人・日本語発表の月別索引：66件](japan-2026-timeline.md)：日本市場の発表と本社発表の日本語掲載を区別。再掲載日は本社の発表日と一致しない場合がある。

## 2026年の見取り図

```mermaid
flowchart LR
    I["Azure・計算基盤"] --> F["Foundry・モデル"]
    F --> H["エージェント実行基盤"]
    H --> P["Copilot・開発・業務"]
    K["企業データ・知識"] --> H
    S["安全・デジタル主権"] --> P
    J["日本法人・パートナー"] --> P
```

公開発表を整理した概念図であり、製品間の実構成・販売実績を証明しない。

| 領域 | 2026年の主な動き | 一次資料 |
|---|---|---|
| AI計算基盤 | Maia 200を発表し、10月にMaiaシステム拡大計画を公表。稼働量や他アクセラレータとの優劣は別途検証。 | [Maia 200](https://blogs.microsoft.com/blog/2026/01/26/maia-200-the-ai-accelerator-built-for-inference/)・[10月計画](https://blogs.microsoft.com/blog/2026/10/12/microsoft-to-expand-azure-maia-system-to-multi-gigawatt-deployments/) |
| エージェントと製品 | Build、Copilot harness、IgniteのAI・業務製品を通じ、複数モデルや企業知識の活用へ展開。 | [Build](https://blogs.microsoft.com/blog/2026/06/02/microsoft-build-2026-be-yourself-at-work/)・[Harness](https://blogs.microsoft.com/blog/2026/10/28/introducing-the-microsoft-copilot-harness-unlocking-the-potential-of-truly-multi-model-agentic-work/)・[Ignite](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/) |
| 提携・競争 | OpenAIとの契約更新を4月に発表。契約条件の変化とMicrosoft製品の成果は分けて評価。 | [提携更新](https://blogs.microsoft.com/blog/2026/04/27/the-next-phase-of-the-microsoft-openai-partnership/) |
| ソブリン・セキュリティ | 切断環境向けSovereign Cloud対応とAIエージェント内在リスク対策を紹介。 | [クラウド](https://blogs.microsoft.com/blog/2026/02/24/microsoft-sovereign-cloud-adds-governance-productivity-and-support-for-large-ai-models-securely-running-even-when-completely-disconnected/)・[エージェント防御](https://blogs.microsoft.com/blog/2026/10/19/securing-the-agentic-insider/) |
| 日本市場 | 2026〜29年に国内AIインフラ・安全保障・人材へ100億ドル（約1.6兆円）を投じる計画、国内GPU活用の共同検討、顧客導入・官民連携。投資額と実行済み支出は別。 | [国内投資計画](https://news.microsoft.com/source/asia/features/microsoft-commitment-to-japan10-billion-investment-in-ai-infrastructure-cybersecurity-and-workforce-in-japan/?lang=ja)・[SoftBankとの共同検討](https://www.softbank.jp/corp/news/press/sbkk/2026/20260403_01/)・[警察庁との協定](https://news.microsoft.com/source/asia/features/microsoft-japan-national-police-agency-cybersecurity-agreement/?lang=ja) |
| 経営・財務 | 決算はMicrosoft Corporationの会計年度ベースで、暦年発表日で索引化する。日本法人の単独業績と混同しない。 | [投資家情報](https://www.microsoft.com/en-us/investor/) |

## 12月末の追補
- [PQC移行](https://news.microsoft.com/microsoft-responds/2026/12/18/microsoft-responds-to-ai-advances-with-an-accelerated-post-quantum-cryptography-timeline)：重要な製品・サービスの移行目標を2029年から2027年末に前倒し。完了実績ではない。
- [エージェントのコードレビュー研究](https://commandline.microsoft.com/software-factory-experiment-learning-loop-vs-conversation-loop/)：67件のマージ済みPRで通常指摘の59.1%、意図的に不要な指摘の37.0%に編集報告または約束があった。限定的な同社実験で、独立した製品全体の効果測定ではない。
- [日本法人の相談・無償評価窓口](https://news.microsoft.com/source/asia/features/security-assessment-support-japan/?lang=ja)：国内企業向け。12月日本語掲載7件（うち本社記事6件）を保持して本文を精査。

## 今後の観測点（分析仮説）
- AIインフラ投資、計算資源の利用効率、クラウド粗利の関係。
- AIエージェントを本番業務で安全に利用するための監査・権限・モデル評価、結果の検証と利用者の責任。
- 日本市場の国内データ管理、顧客業務への適応、人材育成。発表された目標と実績は区別する。

公開一次資料のみ扱い、未公表情報を推定しない。全Azure更新・個別セキュリティアドバイザリ・全世界の導入事例の網羅ではない。詳細な収録範囲は各索引を参照。
