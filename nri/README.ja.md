# NRI・NRIセキュア 企業研究（2026年）

[English](README.md) | [企業研究トップ](../README.ja.md)

**公開情報確認基準日：2026-12-31（JST）**　[2026年の公開情報索引：181行](2026-timeline.md)

## 12月31日更新

公開解説16行を追加し、既存7行を精査（12月47行）。[CODE BLUE報告](https://www.nri-secure.co.jp/blog/code-blue-2026-agentic-soc)でAgenticBlueの限定対象アラートに対する社内計測（対応時間40%減、AI単独重要度判定と人の一致84%、本番では人の最終確認）を確認。顧客成果や全SOCへの一般化は未確認。12/4の有報訂正5本はEYネットワークに対する監査・非監査報酬の開示を訂正したもの。詳細は[12月公式資料差分](../sources/2026-12-official-update.md)。

## 12月25日更新（履歴）

[自動運転の実証レビュー](https://www.nri.com/jp/media/journal/20261225.html)・[金融市場の解説](https://www.nri.com/jp/media/column/financial_business_trends/20261225.html)等を索引に追加。12/24の[Claude英語発表](https://www.nri.com/en/news/info/20261224_1.html)は12/15の既存発表と同一事象。[資産運用年次資料](https://www.nri.com/en/knowledge/publication/jamb_2026/01.html)はAI統制も扱う。NRIセキュアのニュース・ブログでは12/24〜25掲載の新規項目を今回の確認範囲では確認できなかった。

## 2026年の見取り図

```mermaid
flowchart LR
    F[国内金融・産業IT・コンサル] --> A[AIによる事業変革: AFT・AIマーケター]
    F --> D[AI駆動開発・Java刷新]
    M[AI基盤: Claude・LiteLLM・QUMOA] --> A
    M --> D
    D --> O[本番運用: mPLAT/Flux]
    S[NRIセキュア: AI診断・SOC・ガバナンス] --> O
    S --> A
    A --> R[顧客成果・継続収益]
    O --> R
    G[経営計画・海外収益性・資本政策] -. 評価 .-> R
```

公開情報からの整理図であり、個々の製品間の実接続や成果を証明するものではない。

## 分野別の主要な動き（公開事実）

| 領域 | 2026年の主な動き | 一次資料 |
|---|---|---|
| 経営・財務 | 4月に中計2026–2028を策定。最新の連結決算は10/29公表の2027年3月期中間期。同日の業績・配当予想修正を実績と分けて評価。 | [中計](https://ir.nri.com/jp/ir/library/businessplan.html)・[決算](https://ir.nri.com/jp/ir/library/financial.html) |
| AI/AX・顧客実装 | AFTを8月に提供し、三菱重工とのAIを含む業務改革活動を9月開始。11月AIsure/CORE、12月AIマーケターの支援を公表。 | [AFT](https://www.nri.com/jp/news/newsrelease/20260803_1.html)・[三菱重工](https://www.nri.com/jp/news/info/20260916_1.html)・[AIマーケター](https://www.nri.com/jp/news/newsrelease/20261222_1.html) |
| モデル・プラットフォーム | 2月Anthropic Japanとの関係拡大、12月Claude Partner Network参加。LiteLLM商用ライセンスと日本語支援を開始。QUMOA組込は済み、YUIAIは予定。 | [Claude](https://www.nri.com/jp/news/info/20261215_1.html)・[LiteLLM](https://www.nri.com/jp/news/info/20261216_1.html) |
| AI駆動開発・運用 | 12月にJava向け刷新とmPLAT/Fluxを提供。コード量30〜70%減は会社検証ベース、保守開発工数最大60%減は別のAI駆動開発モデル適用を条件とした試算。 | [刷新](https://www.nri.com/jp/news/newsrelease/20261208_1.html)・[mPLAT/Flux](https://www.nri.com/jp/news/info/20261207_1.html) |
| 知識・オントロジー | 12月のコラムで文書検索と業務知識の構造化を比較。AIマーケターではPoCで適用を始め、判断規則・経験の継承を支援。 | [オントロジー解説](https://www.nri.com/jp/media/column/scs_blog/20261210.html)・[AIマーケター](https://www.nri.com/jp/news/newsrelease/20261222_1.html) |
| NRIセキュア：AI防御・運用 | 6月にAI対応診断、8月にAI統制基盤を活用したSOC強化、9月に診断コード国内処理強化。10月AI駆動開発の安全対策、11月OT評価を提供。 | [診断](https://www.nri.com/jp/news/newsrelease/20260623_1.html)・[SOC](https://www.nri-secure.co.jp/news/2026/0806)・[OT](https://www.nri-secure.co.jp/news/2026/1117) |
| NRIセキュア：統制・能力 | 6月・8月のSCS制度対応、9月のNIS2対応、11月ISO/IEC 27017認証支援、12月AI研修とCyber Decisions 2026。 | [SCS](https://www.nri-secure.co.jp/news/2026/0630)・[ISO](https://www.nri-secure.co.jp/news/2026/1130)・[研修](https://www.nri-secure.co.jp/news/2026/1208)・[経営判断](https://www.nri-secure.co.jp/news/2026/1209) |
| ガバナンス・海外 | 統合レポートで取締役会審議・グループのリスク把握の改善を論じる。海外減損への対応と収益性回復は今後も観測。 | [統合レポート](https://ir.nri.com/jp/ir/library/report/main/016/teaserItems2/0/link/ar2026_print.pdf)・[IRニュース](https://ir.nri.com/jp/ir/news.html) |

## 企業分析（仮説・観測点）

- **競争力**：業務知識、基幹システム、AI基盤、安全な運用を一体で提供できるか。製品の発表だけでは収益や顧客ROIを証明しない。
- **AI基盤**：マルチモデルの接続・認証・ログ・コスト管理とClaude導入の両面。実装後の利用率、価格、データ条件を確認したい。
- **NRIセキュア**：AI需要の拡大とともに、診断だけでなくSOC・経営判断・規制・教育への展開に注目。受賞や市場シェアと顧客の実測被害低減は別物。
- **2027年の観測**：中計進捗、AI関連売上と利益率、顧客成果、国内生産性、海外収益性、グループ監督。

## 既存の詳細分析・定期更新

| 分野 | 既存分析 |
|---|---|
| 経営・財務 | [01 経営](../01-management)・[02 財務・市場](../02-financial-market) |
| AI/AX・統制 | [03 AI/AX](../03-ai-ax)・[04 ガバナンス](../04-governance) |
| 競合・評価 | [05 競合](../05-competition)・[06 外部評価](../06-external-view) |
| 人材・結論 | [07 人材](../07-people-work)・[08 総合評価](../08-synthesis) |

[旧README（2026-09〜11の分析履歴・設定手順）](2026-analysis-archive.ja.md)・[12月公式資料差分](../sources/2026-12-official-update.md)・[11月公式資料差分](../sources/2026-11-official-update.md)・[NRIセキュア遡及記録](../sources/nri-secure-2026-backfill.md)・[一次資料一覧](../sources/official-sources.md)・[月次監視](../sources/latest-source-monitor.md)。

既存の分析章は基準日付きの記録。毎月1日09:15 JSTの公開情報監視を維持し、新資料は出典と時点を確認して反映する。公開一次情報のみ使用する個人研究であり、各社の公式資料・公式見解ではない。未公表の経営・社内・顧客・個人情報は取り扱わない。
