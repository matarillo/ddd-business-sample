# b2b-order-to-cash — BtoB受発注 & 請求・締め処理のドメイン分析・モデリング例

日本のBtoB商取引（受発注から検収・売上確定・締め・請求・入金まで、いわゆる Order-to-Cash）を題材に、**ドメイン駆動設計（DDD）の分析ドキュメント**と、**疑似言語によるドメインモデル記述**をひとそろいにしたサンプルです。学習・議論のたたき台として公開しています。

> [!NOTE]
> ここに書かれた内容は確定した仕様ではなく、顧客と開発チームが確認するための**仮説**です。数値目標や未決事項はあえて空欄（TBD／要確認）にしてあります。

## この題材を選んだ理由

日本の商習慣特有の「**与信**」「**検収**」「**締め処理**」「**赤黒訂正**」が絡むと、CRUD／トランザクションスクリプトでは業務ロジックが泥沼化しがちです。逆に言えば、集約の不変条件・境界づけられたコンテキスト・ドメインイベントといったDDDの道具立てが最も鮮やかに効く題材でもあります。本サンプルは次の3つの“難所”を軸に組み立てています。

1. **与信枠と並行注文（集約と不変条件）** — 「与信残高を超えて受注確定できない」を、同時注文（レースコンディション）でも守る。トランザクション境界を与信集約に閉じる。
2. **取引先の多面性（境界づけられたコンテキスト）** — 1つの巨大な取引先テーブルに与信・受注・納品・請求・会計を詰め込まず、文脈ごとに別モデル（与信対象／受注元／納品先／請求先）へ分ける。
3. **月末締め・赤黒訂正（ドメインイベントと状態）** — 「締め済み」の不変性を集約で保証し、過去伝票を直接UPDATEせず、赤伝（取消）＋黒伝（再発行）で翌締めに是正する。

視点は一貫して**売り手（供給側）**です。「取引先」は当社の得意先（買い手）であり、取引先の *発注* が当社の *受注*、当社の *納品* を取引先が *検収* して初めて売上が確定します。

## 何が入っているか

```
b2b-order-to-cash/
├─ README.md        … このファイル
├─ docs/            … 言葉・境界・ルール・未決事項・品質（DDD分析ドキュメント）
└─ models/          … 疑似言語によるドメインモデル（data / behavior / ワークフロー）
```

`docs/` は「言葉と方針」、`models/` は「構造」を担当します。両者は**同じユビキタス言語**を使い、齟齬が見つかれば突き合わせて是正する運用です（[docs/10_business_spec_working_method.md](docs/10_business_spec_working_method.md)）。

### docs/ — 分析ドキュメント

| ファイル | 内容 |
| --- | --- |
| [docs/00_readme.md](docs/00_readme.md) | 目的・読む順番・運用ルール |
| [docs/01_domain_vision.md](docs/01_domain_vision.md) | 一文の目的、対象範囲、品質の優先順位 |
| [docs/02_ubiquitous_language.md](docs/02_ubiquitous_language.md) | 混同しやすい用語の定義（与信/検収/締め/赤黒 ほか） |
| [docs/03_bounded_contexts.md](docs/03_bounded_contexts.md) | 8つのサブドメインと中核/支援/汎用の分類 |
| [docs/04_context_map.md](docs/04_context_map.md) | コンテキスト間の受け渡し契約と連携の実行モデル（非同期・補償・結果整合） |
| [docs/05_domain_rules_and_lifecycles.md](docs/05_domain_rules_and_lifecycles.md) | 重要ルール（R-ID）と状態遷移（ライフサイクル） |
| [docs/06_domain_events_and_scenarios.md](docs/06_domain_events_and_scenarios.md) | 境界を跨ぐドメインイベントと主要シナリオ |
| [docs/07_open_questions.md](docs/07_open_questions.md) | 実装前に決める未決事項（Q-ID / NQ-ID） |
| [docs/08_quality_drivers.md](docs/08_quality_drivers.md) | 品質・非機能要求の方針と品質シナリオ |
| [docs/10_business_spec_working_method.md](docs/10_business_spec_working_method.md) | 業務仕様の作り方・更新の仕方 |

**おすすめの読む順番**: 01 →  02 → 03 → 04 → 05 → 06 → 07 → 08

### models/ — ドメインモデル（疑似言語）

8つの境界づけられたコンテキストを1ファイルずつ、加えて共通の値（共有カーネル）を1ファイルにまとめています。

| ファイル | コンテキスト | 種別 | 主眼 |
| --- | --- | --- | --- |
| [models/00_readme.md](models/00_readme.md) | 索引・記法の要点 | — | 読み方の約束、コンテキスト間イベント |
| [models/01_shared_kernel.md](models/01_shared_kernel.md) | 共有カーネル | — | 金額・通貨・税区分・識別子・監査など共有の値 |
| [models/10_partner.md](models/10_partner.md) | 取引先管理 | 支援 | 取引先の状態と多面性 |
| [models/20_credit.md](models/20_credit.md) | 与信管理 | **中核** | 与信枠集約・引当・解放・超過ゼロの不変条件 |
| [models/30_quotation.md](models/30_quotation.md) | 見積 | 支援 | 見積の版と状態、有効期限 |
| [models/40_order.md](models/40_order.md) | 受注 | 支援 | 未検証→検証済み、受注確定と与信引当依頼 |
| [models/50_shipping.md](models/50_shipping.md) | 出荷・納品 | 支援 | 出荷・納品・分割納品、過納品の防止 |
| [models/60_acceptance.md](models/60_acceptance.md) | 検収 | 準中核 | 検収・みなし検収・売上確定の発火 |
| [models/70_billing_closing.md](models/70_billing_closing.md) | 請求・締め | **中核** | 締めの冪等・不変性、赤黒訂正、繰越 |
| [models/80_payment.md](models/80_payment.md) | 入金消込 | 支援 | 消込・前受金・滞留・貸倒 |

主な特徴:

- **状態はフラグ・ステータスコードではなく `OR` で列挙**し、遷移は `behavior` で表す。
- **不変条件は `INV-*`**、対応する業務ルールは `R-NN`（[docs/05](docs/05_domain_rules_and_lifecycles.md)）、未決事項は `Q-NN`（[docs/07](docs/07_open_questions.md)）で相互参照する。
- 振る舞いは**全域性**を満たすため、失敗・拒否も出力の `OR` で返し、例外に頼らない。
- コンテキストを跨ぐ連携はすべて**非同期イベント**（過去形トリガー）で、上流は下流結果を同期的に待たない。

## モデル記述の参考

`models/` の疑似言語（ドメイン記述ミニ言語）は、次の2つを参考にしています。

- 書籍 **『関数型ドメインモデリング』**（Scott Wlaschin 著。原題 *Domain Modeling Made Functional*）。型でドメインを表し、状態を代数的データ型（`AND`／`OR`）で、処理を関数（入力 → 出力）で記述する考え方を採用しています。
- **kawasima 氏の Scrapbox『ドメイン記述ミニ言語』** — <https://scrapbox.io/kawasima/%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E8%A8%98%E8%BF%B0%E3%83%9F%E3%83%8B%E8%A8%80%E8%AA%9E>
  `data` / `behavior` / `AND` / `OR` / `->` / `List<>` / `?` / `//` といった記号でドメインを記述するミニ言語や、ワークフローの記述様式を参考にしています。

記法の要点は [models/00_readme.md](models/00_readme.md) にも要約しています。

## 想定する使い方

- DDDの分析成果物（ユビキタス言語・境界づけ・ルール表・ライフサイクル・イベント）と、それに整合するモデル記述を**セットで**眺めるための例として。
- 「与信超過ゼロ」「締めの冪等・不変」「赤黒のペア整合」といった、業務事故に直結する不変条件をどうモデルに落とすかの議論の素材として。

## ライセンス / 位置づけ

学習・議論用の**サンプル**であり、特定の実在企業・製品を表すものではありません。
