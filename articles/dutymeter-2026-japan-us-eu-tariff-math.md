---
title: "2026年 越境EC・個人輸入の関税計算エンジン設計（日本60%ルール・米国Sec 321・EU IOSS）"
emoji: "📦"
type: "tech"
topics: ["typescript", "python", "shopify", "ecommerce", "mcp"]
published: true
---

## はじめに：なぜ「商品価格 × 税率」は2026年の越境ECで破綻するのか

越境EC（Shopify / 楽天 / Yahoo!ショッピング / eBay）や海外通販の個人輸入（StockX / Farfetch / SSENSE / END.）において、関税・輸入消費税・VAT・通関手数料を正確に計算する需要が急増しています。しかし、2025年〜2026年にかけて日本・米国・EUの3大市場で課税評価と少額免税（De Minimis）の前提が大きく変化した結果、単純な `価格 × 関税率` では実務の請求額と数千円〜数万円単位でズレるケースが続出しています。

本記事では、実際の越境EC・個人輸入シミュレーターを設計・検証する中で整理した **2026年〜2027年時点の決定論的ルールエンジン仕様** を、そのまま実行できる TypeScript / Python コードおよび実計算テーブルとともに解説します。

扱う主な技術トピックは次の4点です。

1. **日本税関ルール**：個人輸入60%ルール（`¥16,666` 境界）、1,000円/100円未満の端数切捨て順序、1万円免税除外品目（HS 61 / 4202 / 64）、本革靴（HS 6403）の `¥4,300/足` 最低従量税、国際クーリエ立替手数料の逆転現象
2. **米国ルール**：旧 `$800` Section 321 少額免税の停止〜恒久廃止タイムラインと、CBP MPF（簡易通関 `$2.62` / 郵便 `$7.20` / フォーマル `0.3464%`）の分岐
3. **EUルール**：2026年7月の `€150` 関税免税廃止（`€3/HSライン` 定額関税）と、2026年11月の Union Handling Fee（UHF `€2.00` / EU倉庫 `€0.50`）、さらにVAT連鎖課税
4. **DDP価格設計とゼロアップロード設計**：Python 二分探索による目標粗利率リプライシング、ブラウザRAM完結アーキテクチャ、および AI エージェント向け Streamable-HTTP MCP 連携

:::message
本記事の数式・コード・試算テーブルは、2026年〜2027年時点の公開法令および税関運用基準に基づくエンジニアリング上の参考モデルです。実際の納付税額は、通関時の最終HS分類、EPA等の特恵原産地証明の有無、通関日の税関公示為替レートによって確定します。
:::

---

## 1. 日本税関ルールの実装ポイント：60%評価・端数切捨て・免税除外・HS 6403

日本向け輸入の計算ロジックは、**個人使用目的の輸入（`PERSONAL`）** と **販売・事業目的の商用輸入（`B2C_COMMERCIAL`）** で課税価格の定義から分岐します。

### 1.1 課税標準と `¥16,666` 境界

- **個人輸入（自己使用）**：送料・保険料を除外した `海外小売価格 × 0.6` が課税価格になります。したがって `¥16,666 × 0.6 = ¥9,999.6 ≦ ¥10,000` は一般品目であれば免税、`¥16,667 × 0.6 = ¥10,000.2 > ¥10,000` で課税が発動します。
- **商用輸入（転売・仕入れ）**：`商品代金 + 国際送料 + 保険料`（CIF 100%）が課税価格になります。

### 1.2 見落としやすい「輸入消費税の課税標準」端数処理バグ

日本税関の端数処理は、**課税標準が1,000円未満切捨て**、**算出税額（関税・輸入消費税）がそれぞれ100円未満切捨て** です。実装時に最もバグを作りやすいのが輸入消費税（JCT 10% / 軽減食品 8%）の課税標準です。

- **誤った実装**：`truncate1000(dutyBase + dutyJpy)`（先に1,000円未満を切り捨てた `dutyBase` に関税を足してしまう）
- **正確な実装**：`truncate1000(exactCustomsValue + dutyJpy)`（切捨て前の課税価格に関税額を合算してから1,000円未満を切り捨てる）

たとえば、`¥16,000` のニットパーカー（HS 6109、MFN 10.9%、免税除外）を個人輸入する場合、課税価格は `¥9,600` です。

- 関税課税標準：`floor1000(9,600) = ¥9,000` → 関税：`floor100(9,000 × 0.109) = ¥900`
- 消費税課税標準：誤実装だと `floor1000(9,000 + 900) = ¥9,000`（消費税 ¥900）になりますが、正確には `floor1000(9,600 + 900) = ¥10,000`（消費税 **¥1,000**）となり、ここで **¥100 の差異** が発生します。

### 1.3 1万円免税の適用除外品目と HS 6403 革靴トラップ

関税定率法第14条第18号により、次の代表カテゴリは課税価格が ¥10,000 以下（海外小売価格 ¥16,666 以下）であっても免税対象から除外されます。

- **ニット製衣類（HS 61類）**：Tシャツ、スウェット、パーカー、セーター等（代表 MFN `10.9%`）
- **革製バッグ・財布（HS 4202）**：ハンドバッグ、バックパック、レザーウォレット等（代表 MFN `14.0%`）
- **履物全般（HS 64類）**：メッシュスニーカー（HS 6404：代表 MFN `8.0%`）、および本革靴・レザースニーカー（HS 6403）

特に **本革靴（HS 6403：アッパー表面積の過半が天然皮革・スエード等）** には関税割当枠外の二次税率が適用され、個人輸入であっても以下の下限付き計算式が発動します。

$$
\text{Duty}_{\text{HS6403}} = \max\Big(\text{floor}_{100}\big(\text{floor}_{1000}(V_{\text{customs}}) \times 0.30\big),\; 4300 \times \text{pairs}\Big)
$$

商品価格 `¥14,000` の本革ブーツを個人輸入すると、60%評価額は `¥8,400` ですが、免税除外かつ `¥4,300/足` の最低従量税が発動します。さらに `floor1000(8,400 + 4,300) = ¥12,000` に対する消費税 `¥1,200` と DHL/UPS の立替手数料を加算すると、商品代金 ¥14,000 に対して税・手数料計が **¥6,710（商品価格の約48%）** に達します。海外ファッション通販の具体的なプラットフォーム比較（DDP込み vs 着払いDAP）は [StockX・Farfetch・SSENSE 個人輸入 関税計算シミュレーター](https://dutymeter.com/ja/stockx-farfetch-ssense-import-duty-calculator/) でも実測値を確認できます。

### 1.4 DHL / FedEx / UPS 立替手数料と日本郵便 EMS（¥200）のコスト逆転

着払い（DAP）輸入では、法定の関税・消費税とは別にキャリアの立替納税手数料が請求されます。

- **DHL / UPS 目安**：`max(¥1,100, 立替税額 × 2%) × 1.10`（国内消費税10%込で最低 **¥1,210**）
- **FedEx 目安**：`max(¥1,000, 立替税額 × 2%) × 1.10`（最低 **¥1,100**）
- **日本郵便 EMS / 国際小包**：課税価格20万円以下の賦課課税貨物で一律 **¥200**（非課税）
- **DDP（関税込み前払い）**：受取時の立替手数料 **¥0**

少額の免税除外スニーカー（¥12,000）では、法定税額の合計が ¥1,200（関税 ¥500 + 消費税 ¥700）であるにもかかわらず、DHL/UPS の立替手数料が ¥1,210 となり **「税金より手数料が高い」逆転現象** が発生します。各社ごとの損益分岐ラインの詳細は [DHL・FedEx・UPS・EMS 関税立替手数料 比較シミュレーター](https://dutymeter.com/ja/dhl-fedex-ups-customs-clearance-fee-japan/) にまとめています。

---

## 2. 米国（Section 321廃止後）と EU（€3 + €2 UHF）のステートマシン設計

日本から海外へ販売する越境EC（JP → US / EU）では、`effectiveDate`（通関日）に応じた時系列ルール分岐が不可欠です。

### 2.1 米国：Section 321（`$800` 免税）停止〜恒久廃止と CBP MPF

米国向け輸出の課税評価ベースは **FOB（国際送料・保険料を除外した商品価格）** です。旧 `$800` Section 321 免税は段階的に廃止へ移行しています。

1. `2025-05-02`（EO 14256）：中国・香港原産の `$800` 免税を停止
2. `2025-08-29`（EO 14324）：日本原産を含む全世界の `$800` 免税を停止
3. `2026-06-24`（CBP Interim Final Rule）：全世界停止を無期限延長
4. `2027-07-01`（法改正）：Section 321 商業少額免税を恒久廃止

免税停止後は、たとえ化粧品（HS 3304）や書籍など **基本 MFN 関税率が 0% の商品であっても**、全件で電子 HTS 申告と CBP MPF（Merchandise Processing Fee）が発生します。

- **クーリエ簡易通関（`FOB ≦ $2,500`）**：固定 **`$2.62`**
- **国際郵便チャネル（`FOB ≦ $2,500`）**：CBP 郵便通関料 **`$7.20`**
- **フォーマル通関（`FOB > $2,500`）**：`clamp(FOB × 0.003464, $32.71, $634.62)`

### 2.2 EU：2026年7月 `€3` 定額関税 ＋ 2026年11月 `€2` UHF と VAT 連鎖課税

EU（27加盟国）の課税評価ベースは **CIF（商品代金 + 国際送料 + 保険料）** です。

- **2026年7月1日〜2028年6月30日（暫定措置）**：`€150` 以下の小口免税を廃止し、**異なる6桁HSコード品目ラインごとに `€3.00` の定額関税**（`€3 × distinctItemLines`）を課税
- **2026年11月1日〜**：EU域外直送小包に **`€2.00` の Union Handling Fee（UHF）** を追加（EU域内の保税/3PL倉庫からの発送は **`€0.50`** に軽減）
- **2028年7月1日〜**：`€150` の IOSS 上限を撤廃し、全帯域で TARIC 従価税へ完全移行

設計上の大きな落とし穴が2つあります。第1に、1つの小包に「化粧品・陶器・食品」など **異なる3つのHSコードを同梱すると定額関税だけで `€3 × 3 = €9.00`** に跳ね上がる点です。第2に、EU VAT指令 Art. 85–86 により輸入 VAT の課税標準は `CIF + 関税 + UHF` となるため、**`€3` 定額関税と `€2` UHF の上にもドイツ 19% やフランス 20% の VAT が連鎖課税** されます。Shopify Markets の決済手数料比較や輸出消費税還付を含む越境EC全体設計は [楽天・Yahoo!・Shopify 越境EC 2026年DDP価格設計ガイド](https://dutymeter.com/ja/rakuten-yahoo-shopify-cross-border-ddp-guide/) で詳細に解説しています。

---

## 3. TypeScript による決定論的関税計算エンジンの実装

以下は、外部パッケージに一切依存せず Node.js とブラウザの双方でそのまま実行できる、日本・米国・EUの3市場対応エンジンです。

```ts:tariff-engine-2026.ts
export type Incoterm = "DDP" | "DAP" | "IOSS";
export type Channel = "COURIER" | "POSTAL";

const truncateJpy = (amount: number, unit: 100 | 1000): number =>
  amount <= 0 ? 0 : Math.floor(amount / unit) * unit;

const round2 = (amount: number): number =>
  Math.round((amount + 1e-12) * 100) / 100;

export function estimateJapanCourierFee(
  statutoryTaxJpy: number,
  carrier: "DHL" | "FEDEX" | "UPS" | "EMS"
): number {
  if (statutoryTaxJpy <= 0) return 0;
  if (carrier === "EMS") return 200; // 20万円以下の国際郵便通関料（非課税）
  const baseMin = carrier === "FEDEX" ? 1000 : 1100;
  const rawFee = Math.max(baseMin, Math.round(statutoryTaxJpy * 0.02));
  return Math.round(rawFee * 1.1); // 国内消費税10%込
}

export interface JapanImportParams {
  retailJpy: number;
  shippingJpy: number;
  mfnRate: number;
  personalUse: boolean;
  excludedFrom10k: boolean;
  isLeatherFootwearHs6403?: boolean;
  pairs?: number;
  jctRate?: number; // 標準 0.10 / 軽減食品 0.08
  incoterm: "DDP" | "DAP";
  carrier?: "DHL" | "FEDEX" | "UPS" | "EMS";
}

export function calcJapanImport(p: JapanImportParams) {
  const exactCustomsVal = p.personalUse
    ? p.retailJpy * 0.6
    : p.retailJpy + p.shippingJpy;
  const customsValDisplay = Math.floor(exactCustomsVal);

  if (exactCustomsVal <= 10_000 && !p.excludedFrom10k) {
    return {
      customsVal: customsValDisplay,
      dutyJpy: 0,
      jctJpy: 0,
      carrierFeeJpy: 0,
      totalTaxesAndFeesJpy: 0,
      landedTotalJpy: p.retailJpy + p.shippingJpy,
    };
  }

  const dutyBase = truncateJpy(exactCustomsVal, 1000);
  let dutyJpy = truncateJpy(dutyBase * p.mfnRate, 100);
  if (p.isLeatherFootwearHs6403) {
    dutyJpy = Math.max(dutyJpy, 4_300 * (p.pairs ?? 1));
  }

  // 重要: 切捨て前の課税価格に関税を足してから1,000円未満切捨て
  const jctBase = truncateJpy(exactCustomsVal + dutyJpy, 1000);
  const jctJpy = truncateJpy(jctBase * (p.jctRate ?? 0.1), 100);
  const statutoryTax = dutyJpy + jctJpy;

  const carrierFeeJpy =
    p.incoterm === "DAP"
      ? estimateJapanCourierFee(statutoryTax, p.carrier ?? "DHL")
      : 0;

  const totalTaxesAndFeesJpy = statutoryTax + carrierFeeJpy;
  return {
    customsVal: customsValDisplay,
    dutyJpy,
    jctJpy,
    carrierFeeJpy,
    totalTaxesAndFeesJpy,
    landedTotalJpy: p.retailJpy + p.shippingJpy + totalTaxesAndFeesJpy,
  };
}

export function calcUsImport(params: {
  origin: string;
  fobUsd: number;
  shippingUsd: number;
  mfnRate: number;
  additionalTariffRate?: number;
  effectiveDate: string; // YYYY-MM-DD
  channel: Channel;
  incoterm: "DDP" | "DAP";
}) {
  const isCnHk = params.origin === "CN" || params.origin === "HK";
  const under800 = params.fobUsd <= 800;
  const sec321Exempt =
    under800 &&
    (params.effectiveDate < "2025-05-02" ||
      (!isCnHk && params.effectiveDate < "2025-08-29"));

  if (sec321Exempt) {
    return {
      dutyUsd: 0,
      mpfUsd: 0,
      carrierFeeUsd: 0,
      totalTaxesAndFeesUsd: 0,
      landedTotalUsd: round2(params.fobUsd + params.shippingUsd),
    };
  }

  const dutyUsd = round2(
    params.fobUsd * (params.mfnRate + (params.additionalTariffRate ?? 0))
  );
  const mpfUsd =
    params.fobUsd > 2500
      ? Math.min(634.62, Math.max(32.71, round2(params.fobUsd * 0.003464)))
      : params.channel === "POSTAL"
        ? 7.2
        : 2.62;

  const carrierFeeUsd =
    params.incoterm === "DAP" ? (params.channel === "POSTAL" ? 8.55 : 14.0) : 0;

  const totalTaxesAndFeesUsd = round2(dutyUsd + mpfUsd + carrierFeeUsd);
  return {
    dutyUsd,
    mpfUsd,
    carrierFeeUsd,
    totalTaxesAndFeesUsd,
    landedTotalUsd: round2(params.fobUsd + params.shippingUsd + totalTaxesAndFeesUsd),
  };
}

export function calcEuImport(params: {
  goodsEur: number;
  shippingEur: number;
  mfnRate: number;
  vatRate: number; // 例: DE 0.19, FR 0.20
  distinctItemLines: number;
  effectiveDate: string; // YYYY-MM-DD
  euWarehouseDispatched?: boolean;
}) {
  const cifEur = round2(params.goodsEur + params.shippingEur);
  const under150 = params.goodsEur <= 150;

  let dutyEur = 0;
  let uhfEur = 0;

  if (params.effectiveDate >= "2026-07-01" && params.effectiveDate < "2028-07-01" && under150) {
    dutyEur = round2(3.0 * Math.max(1, params.distinctItemLines));
    if (params.effectiveDate >= "2026-11-01") {
      uhfEur = params.euWarehouseDispatched ? 0.5 : 2.0;
    }
  } else if (!under150 || params.effectiveDate >= "2028-07-01") {
    dutyEur = round2(cifEur * params.mfnRate);
    if (params.effectiveDate >= "2028-07-01") {
      uhfEur = params.euWarehouseDispatched ? 0.5 : 2.0;
    }
  }

  // EU VAT 指令 Art. 85-86: 関税および UHF も VAT 課税標準に含める
  const vatBaseEur = round2(cifEur + dutyEur + uhfEur);
  const vatEur = round2(vatBaseEur * params.vatRate);
  const totalTaxesAndFeesEur = round2(dutyEur + uhfEur + vatEur);

  return {
    cifEur,
    dutyEur,
    uhfEur,
    vatBaseEur,
    vatEur,
    totalTaxesAndFeesEur,
    landedTotalEur: round2(cifEur + totalTaxesAndFeesEur),
  };
}
```

---

## 4. 主要10シナリオの決定論的実計算テーブル（2026年11月基準）

上記 TypeScript エンジンをそのまま実行して算出した検証テーブルです（日本着払いは DHL 基準 ¥1,210 税込を適用）。

| シナリオ / ルート | 分類・条件 | 商品＋送料 | 関税 / MPF / UHF | 消費税 / VAT | 立替手数料 | 税・手数料計 | 着地総額 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **1. 織物シャツ（US→JP 個人DAP）** | HS 6205（免税対象・課税価格 ¥9,600） | ¥16,000 + ¥3,000 | ¥0 | ¥0 | ¥0 | **¥0** | **¥19,000** |
| **2. ニットパーカー（US→JP 個人DAP）** | HS 6109（免税除外・課税価格 ¥9,600） | ¥16,000 + ¥3,000 | 関税 ¥900 | ¥1,000 | ¥1,210 | **¥3,110** | **¥22,110** |
| **3. StockX スニーカー（US→JP 個人DDP）** | HS 6404（8%・免税除外） | ¥28,000 + ¥3,200 | 関税 ¥1,200 | ¥1,800 | ¥0 | **¥3,000** | **¥34,200** |
| **4. GOAT スニーカー（US→JP 個人DAP）** | HS 6404（8%・DHL着払い） | ¥28,000 + ¥3,200 | 関税 ¥1,200 | ¥1,800 | ¥1,210 | **¥4,210** | **¥35,410** |
| **5. END. 本革スニーカー（GB→JP 個人DAP）** | HS 6403（30% = ¥5,700 > ¥4,300） | ¥32,000 + ¥3,000 | 関税 ¥5,700 | ¥2,400 | ¥1,210 | **¥9,310** | **¥44,310** |
| **6. 低価格本革ブーツ（GB→JP 個人DAP）** | HS 6403（最低従量税 ¥4,300 発動） | ¥14,000 + ¥3,000 | 関税 ¥4,300 | ¥1,200 | ¥1,210 | **¥6,710** | **¥23,710** |
| **7. Farfetch 革バッグ（IT→JP 個人 vs 商用）** | HS 4202（個人60% DDP / 商用CIF 100%） | ¥145,000 + ¥4,500 | ¥12,100 / ¥20,800 | ¥9,900 / ¥17,000 | ¥0 | **¥22,000 / ¥37,800** | **¥171,500 / ¥187,300** |
| **8. 日本コスメ輸出（JP→US クーリエDDP）** | HS 3304（MFN 0% + 簡易MPF） | `$85 + $16` | 関税 `$0.00` + MPF `$2.62` | `$0.00` | `$0.00` | **`$2.62`** | **`$103.62`** |
| **9. 日本製アパレル輸出（JP→US クーリエDDP）** | HS 6205（MFN 16.5% + 簡易MPF） | `$180 + $24` | 関税 `$29.70` + MPF `$2.62` | `$0.00` | `$0.00` | **`$32.32`** | **`$236.32`** |
| **10. 日本雑貨3種同梱（JP→DE EU IOSS）** | 3 HSライン（€3×3 + €2 UHF + 19% VAT） | €110 + €18 | 固定 €9.00 + UHF €2.00 | €26.41 | €0.00 | **€37.41** | **€165.41** |

シナリオ1と2は商品代金が同じ `¥16,000` ですが、織物かニットか（HS 62 vs HS 61）だけで受取時の追加負担が **¥0 vs ¥3,110** に分岐します。また、シナリオ10の EU 向け3品目同梱では、EU域内3PL倉庫出荷（UHF `€0.50`）へ切り替えると VAT 連鎖分も含めて `€1.78` 圧縮（税・手数料計 `€35.63`）できます。

:::details 補足：¥12,000スニーカー（HS 6404）と¥180,000革バッグ（HS 4202）のキャリア別受取コスト比較

| 商品条件（個人輸入・2026年11月） | 法定税額（関税＋消費税） | DDP前払（手数料 ¥0） | 日本郵便 EMS（¥200） | FedEx DAP（最低¥1,100） | DHL / UPS DAP（最低¥1,210） |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **¥12,000 スニーカー（HS 6404）** | ¥1,200（¥500+¥700） | **¥1,200** | **¥1,400** | **¥2,300** | **¥2,410**（手数料が税額を超過） |
| **¥180,000 革バッグ（HS 4202）** | ¥27,400（¥15,100+¥12,300） | **¥27,400** | **¥27,600** | **¥28,500** | **¥28,610** |

:::

---

## 5. Python 二分探索による DDP 目標粗利率リプライシング

越境EC事業者が 2026年ルール下で DDP（関税込み）販売価格を自動改定したい場合、次のような連立関係が発生します。

- 販売価格 `P` を上げると、関税（`P × r_duty`）と決済手数料（`P × 2.9% + $0.30`）も連動して増える
- さらに米国の `$2,500` フォーマル通関境界や EU の `€150` 境界でコスト関数が不連続にジャンプする

このため、単純な `原価 / (1 - 粗利率)` の閉形式では解が一致しません。以下のように Python 標準ライブラリのみで **二分探索ソルバー（Bisection Solver）** を実装すると、不連続点を含む関税関数でも1セント単位の厳密な推奨 DDP 価格を1ミリ秒未満で求められます。

```python:ddp_margin_solver.py
from dataclasses import dataclass

@dataclass(frozen=True)
class DdpQuote:
    recommended_price_usd: float
    duty_usd: float
    mpf_usd: float
    payment_fee_usd: float
    net_profit_usd: float
    net_margin_pct: float

def solve_us_ddp_price(
    cogs_usd: float,
    shipping_usd: float,
    mfn_rate: float,
    target_margin: float,
    additional_tariff_rate: float = 0.0,
    payment_rate: float = 0.029,
    payment_fixed_usd: float = 0.30,
    postal: bool = False,
) -> DdpQuote:
    """2026年米国Section 321廃止後の目標純粗利率を満たす最小DDP販売価格を二分探索で算出"""
    def evaluate(price: float) -> DdpQuote:
        duty = round(price * (mfn_rate + additional_tariff_rate), 2)
        if price > 2500.0:
            mpf = min(634.62, max(32.71, round(price * 0.003464, 2)))
        else:
            mpf = 7.20 if postal else 2.62
        pay_fee = round(price * payment_rate + payment_fixed_usd, 2)
        net_profit = round(price - cogs_usd - shipping_usd - duty - mpf - pay_fee, 2)
        margin_pct = round((net_profit / price) * 100, 2) if price > 0 else -100.0
        return DdpQuote(round(price, 2), duty, mpf, pay_fee, net_profit, margin_pct)

    lo = max(1.0, cogs_usd + shipping_usd)
    hi = 10_000.0
    for _ in range(60):
        mid = (lo + hi) / 2.0
        quote = evaluate(mid)
        if quote.net_profit_usd / mid >= target_margin:
            hi = mid
        else:
            lo = mid
    return evaluate(round(hi, 2))

if __name__ == "__main__":
    # 例1: JP->US 日本製織物アパレル（原価$54, 送料$24, MFN 16.5%, 目標純粗利35%）
    print("JP->US Apparel:", solve_us_ddp_price(54.0, 24.0, 0.165, 0.35))
    # 例2: JP->US 日本コスメ（原価$24, 送料$16, MFN 0%, 目標純粗利40%）
    print("JP->US Cosmetics:", solve_us_ddp_price(24.0, 16.0, 0.0, 0.40))
    # 例3: CN->US 織物アパレル（原価$36, 送料$22, MFN 16.5% + Sec301 25%, 目標純粗利35%）
    print("CN->US Apparel +Sec301:", solve_us_ddp_price(36.0, 22.0, 0.165, 0.35, additional_tariff_rate=0.25))
```

実行すると以下の結果が得られます。

- **JP→US 織物アパレル**（原価 `$54`）：推奨 DDP 価格 **`$177.47`**（関税 `$29.28` + MPF `$2.62` + 決済手数料 `$5.45` → 純利益 `$62.12` / `35.0%`）
- **JP→US 日本コスメ**（原価 `$24`）：推奨 DDP 価格 **`$75.17`**（関税 `$0.00` + MPF `$2.62` + 決済手数料 `$2.48` → 純利益 `$30.07` / `40.0%`）
- **CN→US 織物アパレル +25% 追加関税**（原価 `$36`）：推奨 DDP 価格 **`$295.74`**（関税 `$122.73` + MPF `$2.62` + 決済手数料 `$8.88` → 純利益 `$103.51` / `35.0%`）

仕入原価が安い中国生産（`$36`）であっても、41.5% の合算関税を織り込んで純粗利35%を守ろうとすると、日本生産（`$54`）より販売価格を `$118` 以上高く設定する必要が生じる構造が、コードで即座に可視化できます。

---

## 6. ブラウザRAM完結設計・通関インボイスPDF・AIエージェント MCP 連携

### 6.1 仕入原価 CSV を外部サーバーへ送らないアーキテクチャ

数千 SKU の仕入原価（COGS）や売価マージンを一括試算する際、EC 事業者にとって最大の導入障壁は「機密性の高い原価 CSV を外部 SaaS サーバーへアップロードできない」というセキュリティ要件です。

前節のような純粋関数として関税計算エンジンを実装しておけば、バックエンド API へのデータ送信を完全に排除し、**100% ブラウザローカル RAM（Web Workers + IndexedDB）** で完結できます。

- **Web Workers**：CSV パース・HS カテゴリ照合・6市場（US/EU/GB/JP/CA/AU）の二分探索 DDP 計算を別スレッドで実行し、数千行でもメイン UI をブロックしない
- **ローカル PDF 生成**：海外発送やサイズ交換返品に必要な HS コード・FOB/CIF 内訳入りの書類も、クライアント側のみで生成可能（日本語UIの実用ツール例：[英語コマーシャルインボイス自動生成ツール](https://dutymeter.com/ja/commercial-invoice-generator/)）

### 6.2 AI コーディング環境からのリモート MCP（Streamable-HTTP）呼び出し

LLM にプロンプトだけで 2026年の関税計算を行わせると、旧 `$800` Section 321 免税を適用したり、日本の 1,000円/100円切捨てや EU の `€3+€2` 連鎖 VAT を計算ミスするハルシネーションが頻発します。

そのため、Claude Code や Cursor などの AI エージェントから同一の決定論エンジンを直接呼び出せるステートレスな **Streamable-HTTP MCP サーバー** が公開されています。設定ファイルへ次のエンドポイントを追加するだけで利用できます。

```json:mcp-config.json
{
  "mcpServers": {
    "dutymeter": {
      "type": "streamable-http",
      "url": "https://api.novaerp.vn/mcp/dutymeter"
    }
  }
}
```

公開されている主な決定論ツールは以下の5つです（いずれも読み取り専用・冪等）。

- `calculate_2026_landed_cost`：33か国（EU 27加盟国個別 VAT 含む）の 2026〜2027年関税・VAT/GST/JCT・MPF/UHF 試算
- `compare_us_section_321_repeal`：旧 `$800` 免税 vs 廃止後の差額と簡易/郵便/フォーマル MPF 比較
- `compare_supplier_origins`：CN / VN / IN / MX / KR / BD 間の原産国別関税・FTA（USMCA / KORUS / EVFTA / CPTPP 等）比較
- `lookup_de_minimis_2026`：主要6市場および EU 各国の最新少額免税閾値ルックアップ
- `compare_6_markets_ddp_margin`：6市場の純粗利率ランキングと二分探索による推奨 DDP 販売価格の算出

---

## まとめ：2026年関税計算エンジンの実装チェックリスト

越境ECや個人輸入の計算基盤を自社開発・保守する際は、最低限次の6点を単体テストに組み込んでおくと実務トラブルを大幅に減らせます。

- [ ] 日本個人輸入：`¥16,666`（免税）と `¥16,667`（課税）の境界、および輸入消費税課税標準の `floor1000(exactCustomsVal + duty)` 検証
- [ ] 日本免税除外：HS 61 / 4202 / 64 の除外判定と、HS 6403 本革靴の `¥4,300/足` 下限発動テスト
- [ ] 日本着払い手数料：DHL/UPS（最低 ¥1,210）・FedEx（最低 ¥1,100）・EMS（¥200）・DDP（¥0）の分岐
- [ ] 米国：`effectiveDate` による Section 321 タイムライン分岐と、MFN 0% 商品への MPF `$2.62` / `$7.20` / フォーマル `$32.71〜$634.62` 適用
- [ ] EU：`€3 × distinctItemLines`、`€2.00` vs `€0.50` UHF、および `CIF + 関税 + UHF` に対する仕向国 VAT 連鎖課税
- [ ] DDP 価格改定：二分探索による目標粗利率の厳密収束と、原価 CSV のゼロアップロード処理
