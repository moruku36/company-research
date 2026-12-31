# Sakana AI 企業研究（2026年）

[English](README.en.md) | [企業研究トップ](../README.ja.md)

**確認基準日：2026-12-31（JST）**　[時系列索引：公式ブログ95記事＋補足一次資料6件](2026-timeline.md)

## 12月末の追加確認

- [Applied Research Engineerの役割](https://sakana.ai/defense-are-interview-2026/)：顧客課題からAI採用の判断、設計、実装、検証を担当する職種を紹介。採用記事であり定量成果ではない。
- [Namazuの提供経路拡大](https://pepabo.com/news/press/202612211300/)・[顧客側のシミュレーション検証](https://monoai.co.jp/31157)：第三者の公式発表を追加。サービス提供と実施設での業務成果は区別。
- [NIIとの協定](https://sakana.ai/nii-press-release/)：国産オープンLLMのLLM-jpをFuguへ組み込み、タスク分担・安全性を研究。2027年の研究機関向け試験提供は計画段階。
- [NEDO事業採択](https://sakana.ai/nedo-sawara/)：自社事前学習による言語・世界モデル、AIエージェントを使う開発を進める。Sawaraと連携する計画で、モデル公開済みではない。

## 2026年の見取り図

```mermaid
flowchart LR
    R[研究: 集合知・自己改善・最適化] --> M[モデル: Fugu・Namazu]
    M --> P[製品: Marlin・Chat・Code・Aquarium・API]
    P --> C[企業実装: 金融・医療・一般企業]
    A[提携: クラウド・産業・資本] --> P
    G[安全性・監査・ソブリンAI] --> C
    C -. 実務からの学習 .-> R
```

図は公表内容を筆者が整理した概念図であり、実装構成・実績・因果の証明ではない。

## 分野別の主要な動き（公開事実）

| 領域 | 2026年の動き | 主な一次資料 |
|---|---|---|
| モデル・開発基盤 | 6月Fugu提供、8月Namazu API、9月Fugu Max/Ultra v2、12月Fugu Max v2とSakana Codeの公開。Code中核・CLIはApache-2.0。12/15時点、CodeデスクトップはmacOS、CLIはmacOS/Linux。 | [Fugu](https://sakana.ai/fugu-release/)・[Namazu API](https://sakana.ai/namazu-api/)・[Code](https://sakana.ai/sakana-code-release/) |
| 日本語・国内運用 | Namazu SmallはNVIDIA Nemotron 3 Nanoを土台とした30Bモデル。オンプレ提供の詳細は2027年1月以降に予定変更。Sawara小規模モデルは2027年春予定で、両者を混同しない。 | [Namazu Small](https://sakana.ai/namazu-small/)・[日立](https://sakana.ai/hitachi-sakanaai/) |
| 自律型業務製品 | Marlinの4月β・6月商用提供、秋以降Chat/Marlinの更新とAquarium、法人APIは10月の早期アクセスから12/1の正式提供告知へ移行（申込企業に順次案内）、12月アプリ。 | [Marlin](https://sakana.ai/marlin-release/)・[Aquarium](https://sakana.ai/aquarium-release/)・[API早期アクセス](https://sakana.ai/api-platform-earlyaccess/)・[法人API](https://sakana.ai/api-platform/) |
| 金融実装 | MUFGは融資支援の概念実証から実案件検証へ、SMBCは提案書作成支援の実務適用を開始、大和証券は資産管理業務支援の開発を本格化。全社導入や定量効果は発表の段階ごとに区別。 | [MUFG](https://sakana.ai/mufg-ai-lending/)・[SMBC](https://sakana.ai/smbc-proposal-ai/)・[大和](https://sakana.ai/daiwa-shoken-full-scale/) |
| 顧客実装 | Evidence FinderのNamazu採用。DeNAは12/14取材時点のMarlin利用が約70人で、初期調査などに使用。投資判断への定量寄与は未測定。 | [医療](https://sakana.ai/namazu-aillis/)・[DeNA](https://sakana.ai/dena-marlin/) |
| 研究 | AI ScientistのNature掲載、RSI Lab、MASS、Agentic Scientist、FIG、Applied Research Lab。研究を製品・実務課題へ還元する方向。 | [AI Scientist](https://sakana.ai/ai-scientist-nature/)・[RSI](https://sakana.ai/rsi-lab/)・[MASS](https://sakana.ai/mass/)・[Applied Research](https://sakana.ai/applied-research-lab/) |
| 安全性とガバナンス | Fugu Cyber、Security Research Group、CoffeeBench v2、日立とのOTを含む防御・ソブリンAI協業。実設備の変更は専門家の判断を前提。 | [Security Research](https://sakana.ai/security-research-group/)・[CoffeeBench v2](https://kpmg.com/jp/ja/media/press-releases/2026/12/kpmg-sakana-ai-coffee-bench.html)・[日立](https://www.hitachi.com/en/press/articles/2026/12/1211a/) |
| 資本・提携 | Google、Salesforce Ventures、Citi、Datadog、NVIDIA、SCSK/住友商事。Antlerを最初の相手とするスタートアップ支援も開始。出資・提携と売上は別。 | [Google](https://sakana.ai/google/)・[Citi](https://sakana.ai/citi/)・[Salesforce](https://sakana.ai/salesforce-ventures/)・[SCSK/住友商事](https://sakana.ai/scsk-sc-partnership/)・[Antler](https://sakana.ai/startup-program/) |
| 組織・採用 | 研究チームの組成、人材・イベント発信、11/27のSakana Defense子会社設立（11/30発表）。 | [FIG](https://sakana.ai/frontier-intelligence-group/)・[Defense](https://sakana.ai/sakana-defense/)・[Open House](https://sakana.ai/open-house-2026/) |

## 企業分析（仮説・今後の検証）

- **差別化**：独自の単一モデルの規模だけでなく、適切なモデル編成、ハーネス、日本語業務への適応を組み合わせることが鍵。基盤モデルや提供事業者が変わっても、品質・費用・データ条件を維持できるかが検証点。
- **事業化**：企業の研究・提案・融資業務が入口。PoCから本番化、継続利用、他業務へ展開する割合、顧客の時間・品質・費用の実測を見たい。単一顧客の利用人数や見通しはROIや全社収益を証明しない。
- **競争・運用**：フロンティアモデル提供企業や大手SI/クラウドとの協業と競争が並存。マルチモデルは特定ベンダー依存の緩和に寄与し得る一方、供給条件・価格・データ所在、評価・観測、運用責任が課題。
- **安全性**：専門領域のAIは誤答の少なさだけでなく、根拠、権限、再現性、人間レビュー、長期的な指標逸脱の検出が必要。CoffeeBenchは模擬評価であり実際の企業不正を示さない。
- **2027年の観測**：Namazu Smallオンプレ詳細とSawara予定、Fugu/Codeの品質・費用・実用性、Aquarium/APIの提供段階、金融・医療・一般企業での定量成果、組織拡大に伴う実装力。

会社の未開示の売上、営業利益、契約額、評価額などを推定していない。2026年の公開情報に限る。2025年の経緯は2026年発表の理解に必要な範囲のみ触れる。個人・社内・顧客非公開情報は扱わない。公式発表・研究評価・筆者仮説は別物として扱う。
