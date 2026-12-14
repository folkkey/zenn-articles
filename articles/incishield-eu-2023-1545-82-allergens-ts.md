---
title: "EU化粧品規則2023/1545（82種アレルゲン）閾値計算とINCI 1%ライン整形の実装"
emoji: "🧪"
type: "tech"
topics: ["typescript", "python", "compliance", "webdev", "mcp"]
published: true
---

## はじめに：なぜ2026年のEU化粧品輸出で「Excel VLOOKUP」が破綻するのか

日本のスキンケア・コスメブランド（J-Beauty）や国内化粧品 OEM/ODM メーカーが欧州（EU/EEA）市場へ製品を輸出する際、**欧州委員会規則 Commission Regulation (EU) 2023/1545**（EU化粧品規則 `(EC) No 1223/2009` Annex III の改正）へのシステム対応が不可避になっています。

実務上、押さえるべき移行期限は次の2点です。

- **2026年7月31日**：EU/EEA 市場へ新規上市（Placing on the market）する全化粧品で **82種の香料アレルゲン表示** が必須化
- **2028年7月31日**：すでに市場流通している既存在庫についても、旧26種基準ラベルでの販売（Making available on the market）が完全終了

日本の薬機法では全成分表示に「香料」と一括表記できる場面が多い一方、EU化粧品規則第19条1項(g)では **製品区分に応じた閾値を超える全アレルゲンを公式 INCI グルーピング名で個別表示** する義務があります。

従来の26種リストの時代は、Excel の `VLOOKUP` で香料サプライヤーのアレルゲン表と突合する手作業も機能していました。しかし **新規追加された56項目** によりデータ構造が根本的に変わり、単純な1対1の文字列照合は破綻します。

1. **原料横断の合算（Cross-Ingredient Aggregation）**：柚子果皮油・ベルガモット精油・調合香料・防腐剤（`Benzyl Alcohol`）など複数原料にまたがる同一物質を最終処方ベースで全合算する必要がある
2. **異性体・複数 CAS 番号のグルーピング統合**：`d-Limonene (5989-27-5)`、`l-Limonene (5989-54-8)`、`Dipentene (138-86-3)` は合算して単一の公式ラベル `Limonene` として出力する（`Citral`、`Pinene`、`Terpineol`、`Rose Ketones`、`Tetramethyl Acetyloctahydronaphthalenes / Iso E Super` 等も同様）
3. **29種の全体精油（Natural Complex Substances）の二重展開**：たとえばベルガモットFCF精油やラベンダー精油は、精油自体（`Citrus Aurantium Bergamia Peel Oil`、`Lavandula Oil/Extract`）が表示義務対象になるのと同時に、含有される `Limonene` や `Linalyl Acetate`、`Linalool` などの構成成分も合算対象になる
4. **EU Annex II 禁止成分の混入防止**：旧26種リストに掲載されていた `HICC / Lyral (CAS 31906-04-4)` や、その後禁止された `Butylphenyl Methylpropional / Lilial (CAS 80-54-6)` は表示義務ではなく **EU上市そのものが禁止** のため、処方データから即エラー検知する必要がある

本記事では、これらの要件をバグなく実装するための決定論的アルゴリズムと、実行可能な TypeScript / Python コード、J-Beauty 実処方3パターンの検証テーブルを詳しく解説します。制度面の全体像や CPNP 届出・EU責任者（Responsible Person）向け実務要件については [J-Beauty・日本化粧品OEM向け EU 82香料アレルゲン輸出対応ガイド](https://inci.novaerp.vn/ja/eu-cosmetics-82-allergens-export-guide/) も併せて参照できます。

:::message
本記事の計算ロジックおよび処方試算例は、EU化粧品規則 `(EC) No 1223/2009` および `Commission Regulation (EU) 2023/1545` の公開技術仕様に基づく R&D スクリーニング用設計です。実際の EU 上市・CPNP 届出にあたっては、各原料ロットの最新 IFRA 証明書・GC-MS 分析表（COA/SDS）を突き合わせた上で、EU域内責任者（Responsible Person）および安全性評価者（CPSR）による最終承認を取得してください。
:::

---

## 1. 決定論エンジンの仕様設計：閾値・浮動小数点誤差・1%ライン INCI 整形

### 1.1 製品区分ごとの表示義務閾値と「厳密超過（`>`）」判定

EU Annex III の表示義務は「以上（`>=`）」ではなく **厳密な超過（`>`）** で定義されています。

- **リーヴオン製品（Leave-on：美容液、クリーム、化粧水、日焼け止め等）**：最終処方中 **`> 0.001% w/w`**（**`10 ppm` 超**）
- **リンスオフ製品（Rinse-off：洗顔料、クレンジング、シャンプー等）**：最終処方中 **`> 0.01% w/w`**（**`100 ppm` 超**）

原料 $i$ の最終処方配合率を $C_i\;(\%\;\text{w/w})$、その原料中に含まれるアレルゲン $g$ の含有率を $A_{i,g}\;(\%\;\text{w/w})$ とすると、最終処方中の合算濃度 $F_g$ は次式で決まります。

$$
F_g = \sum_{i} \frac{C_i \times A_{i,g}}{100}, \qquad \text{ppm}_g = F_g \times 10{,}000
$$

ここで JavaScript / TypeScript 実装時に踏みやすいのが **IEEE 754 浮動小数点誤差** です。たとえば `0.1 * 1.0 / 100` や `0.0003 + 0.0007` の合算で `0.0010000000000000002` のような微小ノイズが発生すると、ちょうど `10.00 ppm`（法的には非表示）の成分が誤って表示義務ありと判定されます。そのため比較時には `finalPct > thresholdPct + 1e-9`（または Python の `decimal.Decimal` による10進固定精度演算）を用いるのが安全です。

また、実務上は閾値の **80%〜100% 帯（リーヴオンで `8〜10 ppm`、リンスオフで `80〜100 ppm`）** にある成分を **ニア閾値警告（Near-Threshold Watch）** としてフラグ立てしておくことが重要です。天然精油は収穫期や産地ロットごとに GC-MS 組成が数%変動するため、ギリギリ下回る処方は次ロットで閾値超過するリスクがあります。

### 1.2 EU Art. 19(1)(g) 準拠の「1%ライン INCI 全成分ソート」

アレルゲン算出後のパッケージ表示（INCI 全成分リスト）の整形ルールも、プログラムで機械検証できるようにしておきます。

1. **同一 INCI 成分の事前統合**：複数の混合原料（プレミックス原料）に共通して含まれる `Aqua` や `Glycerin`、`Butylene Glycol` は、合算した最終配合率で順位判定する
2. **`>= 1.0% w/w` ゾーン**：厳密な重量比（`% w/w`）の **降順** で並べる（順序の入れ替え不可）
3. **`< 1.0% w/w` ゾーン**：1% 未満の成分は任意順（順不同）で記載可能
4. **閾値超過アレルゲンの末尾展開と重複排除**：ベース成分表にすでに公式グルーピング名（例：`Citrus Aurantium Bergamia Peel Oil` や防腐剤として配合した `Benzyl Alcohol`）が記載されている場合は二重表記を避け、未記載の閾値超過アレルゲンのみを公式グルーピング名で追記する
5. **酸化防止チェック**：`Limonene`、`Linalool`、`Pinene`、`Alpha-Terpinene`、`Terpinolene` など過酸化物価制限（`< 10 mmol/L`）が付くテルペン類を自動フラグ付けする

---

## 2. TypeScript による 82種アレルゲン合算＋1%ライン INCI 整形実装

以下は、Annex II 禁止成分チェック・複数原料の異性体グルーピング合算・ニア閾値警告・1%ライン INCI 自動整形までを一気通貫で実行できるゼロ依存 TypeScript コードです。

```ts:eu-allergen-inci-engine.ts
export type ProductType = "leave-on" | "rinse-off";

export interface AllergenSpec {
  id: string;
  groupingLabel: string;
  annexIIIRef: string;
  casNumbers: readonly string[];
  isOriginal26: boolean;
  peroxideLimitMmolL?: number;
}

export interface FormulaIngredientInput {
  name: string;
  inciName: string;
  concentrationPct: number; // 最終処方中 % w/w
  casNumber?: string;
  allergens?: ReadonlyArray<{
    allergenId: string;
    pctInRawMaterial: number; // 原料(GC-MS/IFRA証明書)中の % w/w
  }>;
}

const FLOAT_EPSILON = 1e-9;

// 禁止成分ガード（EU Annex II：上市不可）
const PROHIBITED_ANNEX_II = [
  {
    inciName: "Hydroxyisohexyl 3-Cyclohexene Carboxaldehyde",
    aliases: ["hicc", "lyral", "31906-04-4", "51414-25-6"],
    ref: "Annex II/1380 (2021年8月より全面禁止)",
  },
  {
    inciName: "Butylphenyl Methylpropional",
    aliases: ["lilial", "bmhca", "80-54-6"],
    ref: "Annex II/1666 (2022年3月より全面禁止)",
  },
] as const;

// 代表的な Annex III アレルゲン定義（抜粋・実行用）
export const ANNEX_III_CATALOG: Record<string, AllergenSpec> = {
  limonene: {
    id: "limonene",
    groupingLabel: "Limonene",
    annexIIIRef: "Annex III/88",
    casNumbers: ["5989-27-5", "5989-54-8", "138-86-3"],
    isOriginal26: true,
    peroxideLimitMmolL: 10,
  },
  linalool: {
    id: "linalool",
    groupingLabel: "Linalool",
    annexIIIRef: "Annex III/84",
    casNumbers: ["78-70-6", "126-91-0", "126-90-9"],
    isOriginal26: true,
    peroxideLimitMmolL: 10,
  },
  citral: {
    id: "citral",
    groupingLabel: "Citral",
    annexIIIRef: "Annex III/70",
    casNumbers: ["5392-40-5", "141-27-5", "106-26-3"],
    isOriginal26: true,
  },
  geraniol: {
    id: "geraniol",
    groupingLabel: "Geraniol",
    annexIIIRef: "Annex III/78",
    casNumbers: ["106-24-1"],
    isOriginal26: true,
  },
  pinene: {
    id: "pinene",
    groupingLabel: "Pinene",
    annexIIIRef: "Annex III/109",
    casNumbers: ["80-56-8", "7785-70-8", "127-91-3", "18172-67-3"],
    isOriginal26: false,
    peroxideLimitMmolL: 10,
  },
  terpineol: {
    id: "terpineol",
    groupingLabel: "Terpineol",
    annexIIIRef: "Annex III/133",
    casNumbers: ["8000-41-7", "98-55-5", "138-87-4", "586-81-2"],
    isOriginal26: false,
  },
  "beta-caryophyllene": {
    id: "beta-caryophyllene",
    groupingLabel: "Beta-Caryophyllene",
    annexIIIRef: "Annex III/332",
    casNumbers: ["87-44-5"],
    isOriginal26: false,
  },
  "linalyl-acetate": {
    id: "linalyl-acetate",
    groupingLabel: "Linalyl Acetate",
    annexIIIRef: "Annex III/337",
    casNumbers: ["115-95-7"],
    isOriginal26: false,
  },
  terpinolene: {
    id: "terpinolene",
    groupingLabel: "Terpinolene",
    annexIIIRef: "Annex III/343",
    casNumbers: ["586-62-9"],
    isOriginal26: false,
    peroxideLimitMmolL: 10,
  },
  "alpha-terpinene": {
    id: "alpha-terpinene",
    groupingLabel: "Alpha-Terpinene",
    annexIIIRef: "Annex III/344",
    casNumbers: ["99-86-5"],
    isOriginal26: false,
    peroxideLimitMmolL: 10,
  },
  "citrus-aurantium-bergamia-peel-oil": {
    id: "citrus-aurantium-bergamia-peel-oil",
    groupingLabel: "Citrus Aurantium Bergamia Peel Oil",
    annexIIIRef: "Annex III/352",
    casNumbers: ["8007-75-8", "89957-91-5"],
    isOriginal26: false,
  },
};

const norm = (s: string) => s.trim().toLowerCase().replace(/\s+/g, " ");

export function evaluateAndSortEuInci(
  productType: ProductType,
  ingredients: readonly FormulaIngredientInput[]
) {
  const thresholdPct = productType === "leave-on" ? 0.001 : 0.01;
  const prohibitedHits: string[] = [];
  const baseMap = new Map<string, { displayInci: string; pct: number; order: number }>();
  const allergenTotals = new Map<
    string,
    { spec: AllergenSpec; finalPct: number; sources: string[] }
  >();

  ingredients.forEach((ing, idx) => {
    // 1. Annex II 禁止成分チェック
    const probe = `${norm(ing.inciName)} ${norm(ing.name)} ${norm(ing.casNumber ?? "")}`;
    for (const banned of PROHIBITED_ANNEX_II) {
      if (banned.aliases.some((alias) => probe.includes(alias))) {
        prohibitedHits.push(`${ing.inciName}: ${banned.inciName} (${banned.ref})`);
      }
    }

    // 2. ベース成分の重複合算（1%ライン判定前）
    const key = norm(ing.inciName);
    const existing = baseMap.get(key);
    if (existing) {
      existing.pct = Number((existing.pct + ing.concentrationPct).toFixed(6));
    } else {
      baseMap.set(key, {
        displayInci: ing.inciName.trim(),
        pct: Number(ing.concentrationPct.toFixed(6)),
        order: idx,
      });
    }

    // 3. 原料横断のアレルゲン合算
    for (const contrib of ing.allergens ?? []) {
      const spec = ANNEX_III_CATALOG[contrib.allergenId];
      if (!spec || contrib.pctInRawMaterial <= 0) continue;
      const addedPct = (ing.concentrationPct * contrib.pctInRawMaterial) / 100;
      const prev = allergenTotals.get(spec.id);
      const sourceNote = `${ing.name}:${(addedPct * 10_000).toFixed(2)}ppm`;
      if (prev) {
        prev.finalPct += addedPct;
        prev.sources.push(sourceNote);
      } else {
        allergenTotals.set(spec.id, { spec, finalPct: addedPct, sources: [sourceNote] });
      }
    }
  });

  const evaluated = Array.from(allergenTotals.values())
    .map((entry) => {
      const finalPct = Number(entry.finalPct.toFixed(6));
      const finalPpm = Number((entry.finalPct * 10_000).toFixed(2));
      const declarable = entry.finalPct > thresholdPct + FLOAT_EPSILON;
      const nearThreshold =
        !declarable && entry.finalPct >= thresholdPct * 0.8 - FLOAT_EPSILON;
      return {
        groupingLabel: entry.spec.groupingLabel,
        annexIIIRef: entry.spec.annexIIIRef,
        isOriginal26: entry.spec.isOriginal26,
        peroxideLimitMmolL: entry.spec.peroxideLimitMmolL ?? null,
        finalPct,
        finalPpm,
        declarable,
        nearThreshold,
        sources: entry.sources,
      };
    })
    .sort((a, b) => b.finalPct - a.finalPct);

  // 4. EU Art. 19(1)(g) 1%ライン整形
  const baseRows = Array.from(baseMap.values());
  const gteOne = baseRows
    .filter((r) => r.pct >= 1.0 - FLOAT_EPSILON)
    .sort((a, b) => b.pct - a.pct || a.order - b.order);
  const ltOne = baseRows
    .filter((r) => r.pct < 1.0 - FLOAT_EPSILON)
    .sort((a, b) => a.order - b.order);

  const seenInci = new Set([...gteOne, ...ltOne].map((r) => norm(r.displayInci)));
  const appendedAllergens = evaluated
    .filter((a) => a.declarable && !seenInci.has(norm(a.groupingLabel)))
    .map((a) => a.groupingLabel);

  const totalPct = Number(
    baseRows.reduce((acc, r) => acc + r.pct, 0).toFixed(4)
  );

  return {
    totalFormulaPct: totalPct,
    isTotalBalanced: Math.abs(totalPct - 100) <= 0.01,
    prohibitedHits,
    declarableAllergens: evaluated.filter((a) => a.declarable),
    nearThresholdWatch: evaluated.filter((a) => a.nearThreshold),
    inciLabel: [
      ...gteOne.map((r) => r.displayInci),
      ...ltOne.map((r) => r.displayInci),
      ...appendedAllergens,
    ].join(", "),
  };
}
```

---

## 3. J-Beauty 3大実処方の決定論的検証テーブル（旧26種 vs 新82種）

日本発の輸出処方で特に相談が多い3パターンについて、上記アルゴリズムで算出した全数値を検証します。

### 3.1 処方例1：柚子果皮油（`0.30%`）＋ベルガモットFCF（`0.15%`）発酵保湿美容液（リーヴオン・`10 ppm` 閾値）

国産ユズ果皮油（`Citrus Junos Peel Oil`）自体は29種の指定全体精油リストに含まれません。しかし、低温圧搾ユズ果皮油の代表的な GC-MS 構成成分（Limonene `70.0%`、Pinene `2.8%`、Linalool `2.0%`、Alpha-Terpinene `0.9%`、Terpinolene `0.5%`、Beta-Caryophyllene `0.35%`、Citral `0.2%`）をベルガモットFCF精油と合算すると、**旧26種基準では3項目だった表示義務が、新82種基準では9項目へ3倍増** します。

| 公式 INCI グルーピング名 | EU Annex III 根拠 | 合算内訳（ppm） | 最終濃度（% w/w / ppm） | 区分 | 設計・品質管理上の注意点 |
| :--- | :--- | :--- | ---: | :--- | :--- |
| `Limonene` | Annex III/88 | 柚子 2,100 + ベルガモット 570 | `0.267000%` (`2,670.0 ppm`) | 旧26種 | 異性体統合・過酸化物価 `< 10 mmol/L` 要管理 |
| `Citrus Aurantium Bergamia Peel Oil` | Annex III/352 | ベルガモット 1,500 | `0.150000%` (`1,500.0 ppm`) | **新規56種** | FCF（フロクマリン除去）グレードでも精油名自体が必須 |
| `Linalyl Acetate` | Annex III/337 | ベルガモット 420 | `0.042000%` (`420.0 ppm`) | **新規56種** | 柑橘・ラベンダー系処方で高頻度に超過 |
| `Linalool` | Annex III/84 | 柚子 60 + ベルガモット 165 | `0.022500%` (`225.0 ppm`) | 旧26種 | 過酸化物価 `< 10 mmol/L` 要管理 |
| `Pinene` | Annex III/109 | 柚子 84 + ベルガモット 97.5 | `0.018150%` (`181.5 ppm`) | **新規56種** | α/β-ピネン合算・過酸化物価 `< 10 mmol/L` |
| `Alpha-Terpinene` | Annex III/344 | 柚子 27 | `0.002700%` (`27.0 ppm`) | **新規56種** | ユズ単体0.30%配合だけで 10 ppm 超過 |
| `Citral` | Annex III/70 | 柚子 6 + ベルガモット 10.5 | `0.001650%` (`16.5 ppm`) | 旧26種 | Geranial + Neral 合算・複数原料の合算が必須 |
| `Terpinolene` | Annex III/343 | 柚子 15 | `0.001500%` (`15.0 ppm`) | **新規56種** | 過酸化物価 `< 10 mmol/L` 要管理 |
| `Beta-Caryophyllene` | Annex III/332 | 柚子 10.5 | `0.001050%` (`10.5 ppm`) | **新規56種** | **10 ppm ギリギリ超過** のためロット変動に要注意 |

※ なお、同処方内の `Terpineol`（`6.0 ppm`）および `Geraniol`（`2.25 ppm`）は `10 ppm` 以下のため非表示となります。もし処方変更で柚子とベルガモット双方の `Citral` が各 `6 ppm`（単体では非表示）になっても、合算すると `12 ppm` で義務が発生するため、原料単位の事前フィルタリングは絶対に行ってはなりません。

### 3.2 処方例2・処方例3 の旧26種 vs 新82種 差分サマリー

| 処方パターン | 製品区分（閾値） | 旧26種 該当数 | 新82種 該当数 | 新規56種で追加される主な表示必須成分 |
| :--- | :--- | ---: | ---: | :--- |
| **処方1：柚子(0.30%)＋ベルガモットFCF(0.15%) 美容液** | リーヴオン (`10 ppm`) | `3` 項目 | **`9` 項目 (+6)** | `Citrus Aurantium Bergamia Peel Oil`, `Linalyl Acetate`, `Pinene`, `Alpha-Terpinene`, `Terpinolene`, `Beta-Caryophyllene` |
| **処方2：ラベンダー精油(0.35%) 椿オイルクリーム** | リーヴオン (`10 ppm`) | `3` 項目 | **`9` 項目 (+6)** | `Lavandula Oil/Extract` (`3,500 ppm`), `Linalyl Acetate` (`1,470 ppm`), `Beta-Caryophyllene` (`122.5 ppm`), `Terpineol` (`42 ppm`), `Camphor` (`17.5 ppm`), `Pinene` (`14 ppm`) |
| **処方3：柚子(0.60%)＋オレンジ(0.80%)＋ハッカ(0.35%) 洗顔ジェル** | リンスオフ (`100 ppm`) | `2` 項目 | **`6` 項目 (+4)** | `Citrus Aurantium Peel Oil` (`8,000 ppm`), `Mentha Piperita Oil` (`3,500 ppm`), `Menthol` (`1,575 ppm`), `Pinene` (`260.5 ppm`) |

処方3（リンスオフ洗顔ジェル）では `Beta-Caryophyllene` が柚子 `21.0 ppm` + ペパーミント `52.5 ppm` = `73.5 ppm`、`Alpha-Terpinene` が `54.0 ppm` と `100 ppm` 未満に収まるため、リーヴオンに比べて表示負荷を抑えつつも、`Citrus Aurantium Peel Oil`（スイートオレンジのグルーピング名）と `Mentha Piperita Oil` / `Menthol` の4項目が新規追加されます。

:::details 処方例1の EU Art. 19(1)(g) 1%ライン整形済み INCI 全成分表示出力例

ベース処方：`Aqua (76.55%)`, `Butylene Glycol (10.00%)`, `Saccharomyces/Rice Ferment Filtrate (8.00%)`, `Glycerin (5.00%)`, `Citrus Junos Peel Oil (0.30%)`, `Citrus Aurantium Bergamia Peel Oil (0.15%)`（合計 `100.00%`）

- **`>= 1.0%` 厳密降順ゾーン**：`Aqua, Butylene Glycol, Saccharomyces/Rice Ferment Filtrate, Glycerin`
- **`< 1.0%` 任意順ゾーン**：`Citrus Junos Peel Oil, Citrus Aurantium Bergamia Peel Oil`
- **閾値超過アレルゲン自動追記（重複排除済）**：`Limonene, Linalyl Acetate, Linalool, Pinene, Alpha-Terpinene, Citral, Terpinolene, Beta-Caryophyllene`

最終出力文字列（`Citrus Aurantium Bergamia Peel Oil` はベース成分として記載済みのため重複なし）：

```text
INGREDIENTS: Aqua, Butylene Glycol, Saccharomyces/Rice Ferment Filtrate, Glycerin, Citrus Junos Peel Oil, Citrus Aurantium Bergamia Peel Oil, Limonene, Linalyl Acetate, Linalool, Pinene, Alpha-Terpinene, Citral, Terpinolene, Beta-Caryophyllene
```

:::

---

## 4. Python によるサプライヤー SDS CSV 集計＆PIF Annex III 陰性証明表生成

日本の化粧品 OEM が EU 責任者（Responsible Person）および安全性評価者（CPSR Part A）へ提出する **PIF（Product Information File）** では、「検出された9項目だけの一覧」では差し戻されるケースが大半です。**「残り73項目を含めた全82行すべてについて、最終製品中濃度 `0.000000% (0.00 ppm)` の陰性証明（Not Present）を明記した定量表」** が求められます。

以下は、Python 標準ライブラリ（`decimal.Decimal` + `csv`）のみで丸め誤差なくサプライヤーのアレルゲンマトリクスを集計し、スプレッドシート数式インジェクション（`=`, `+`, `-`, `@` 先頭文字列）対策も施した PIF Annex III 申告用 CSV を出力するスクリプトです。

```python:pif_annex_iii_builder.py
import csv
from decimal import Decimal, ROUND_HALF_UP
from io import StringIO
from typing import Dict, List, Tuple

D_HUNDRED = Decimal("100")
D_PPM = Decimal("10000")

# (allergen_id, official_inci_label, annex_iii_ref) — 実運用時は全82行を定義
ANNEX_III_ROWS: List[Tuple[str, str, str]] = [
    ("citral", "Citral", "Annex III/70"),
    ("geraniol", "Geraniol", "Annex III/78"),
    ("linalool", "Linalool", "Annex III/84"),
    ("limonene", "Limonene", "Annex III/88"),
    ("pinene", "Pinene", "Annex III/109"),
    ("terpineol", "Terpineol", "Annex III/133"),
    ("beta-caryophyllene", "Beta-Caryophyllene", "Annex III/332"),
    ("linalyl-acetate", "Linalyl Acetate", "Annex III/337"),
    ("terpinolene", "Terpinolene", "Annex III/343"),
    ("alpha-terpinene", "Alpha-Terpinene", "Annex III/344"),
    ("citrus-aurantium-bergamia-peel-oil", "Citrus Aurantium Bergamia Peel Oil", "Annex III/352"),
]

def sanitize_csv_cell(value: str) -> str:
    """Excel / Google Sheets の数式インジェクションを無害化"""
    if value and value[0] in ("=", "+", "-", "@", "\t", "\r"):
        return "'" + value
    return value

def build_pif_annex_iii_csv(
    product_type: str,
    formula_weights_pct: Dict[str, str],
    supplier_sds_csv: str,
) -> str:
    threshold = Decimal("0.001") if product_type == "leave-on" else Decimal("0.01")
    totals: Dict[str, Decimal] = {row[0]: Decimal("0") for row in ANNEX_III_ROWS}

    reader = csv.DictReader(StringIO(supplier_sds_csv.strip()))
    for rec in reader:
        raw_id = rec["raw_material_id"].strip()
        allergen_id = rec["allergen_id"].strip()
        if raw_id not in formula_weights_pct or allergen_id not in totals:
            continue
        rm_pct = Decimal(formula_weights_pct[raw_id])
        in_raw_pct = Decimal(rec["pct_in_raw_material"].strip())
        totals[allergen_id] += (rm_pct * in_raw_pct) / D_HUNDRED

    out = StringIO()
    writer = csv.writer(out)
    writer.writerow([
        "Annex_III_Ref",
        "Official_INCI_Label",
        "Final_Pct_ww",
        "Final_PPM",
        "Threshold_PPM",
        "Declaration_Status",
    ])

    th_ppm = (threshold * D_PPM).quantize(Decimal("0.01"))
    for aid, label, ref in ANNEX_III_ROWS:
        final_pct = totals[aid].quantize(Decimal("0.000001"), rounding=ROUND_HALF_UP)
        final_ppm = (totals[aid] * D_PPM).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
        status = "DECLARABLE" if totals[aid] > threshold else "NOT_DECLARABLE_ZERO_OR_BELOW"
        writer.writerow([
            sanitize_csv_cell(ref),
            sanitize_csv_cell(label),
            f"{final_pct:.6f}",
            f"{final_ppm:.2f}",
            f"{th_ppm:.2f}",
            status,
        ])
    return out.getvalue()

if __name__ == "__main__":
    sample_sds = """
raw_material_id,allergen_id,pct_in_raw_material
yuzu_oil,limonene,70.0
yuzu_oil,pinene,2.8
yuzu_oil,linalool,2.0
yuzu_oil,alpha-terpinene,0.9
yuzu_oil,terpinolene,0.5
yuzu_oil,beta-caryophyllene,0.35
yuzu_oil,citral,0.2
bergamot_fcf,citrus-aurantium-bergamia-peel-oil,100.0
bergamot_fcf,limonene,38.0
bergamot_fcf,linalyl-acetate,28.0
bergamot_fcf,linalool,11.0
bergamot_fcf,pinene,6.5
bergamot_fcf,citral,0.7
bergamot_fcf,terpineol,0.4
bergamot_fcf,geraniol,0.15
"""
    csv_text = build_pif_annex_iii_csv(
        product_type="leave-on",
        formula_weights_pct={"yuzu_oil": "0.30", "bergamot_fcf": "0.15"},
        supplier_sds_csv=sample_sds,
    )
    print(csv_text)
```

`Decimal` を使うことで `10.00 ppm` 境界における浮動小数点ノイズを根本から排除し、全行に陰性証明ステータスを付与した監査対応 CSV をそのまま生成できます。

---

## 5. OEM 機密処方を外部送信しないブラウザRAM設計と MCP 連携

### 5.1 なぜ「ゼロアップロード（クライアントRAM完結）」が必須なのか

化粧品 OEM/ODM メーカーにとって、100% 定量処方表（`% w/w`）はブランドオーナーとの秘密保持契約（NDA）の対象となる最重要営業秘密です。海外のクラウド型 PLM や SaaS 計算機へ処方データをアップロードする運用は、社内セキュリティ審査を通過できないケースが少なくありません。

本記事で紹介したような純粋 TypeScript 計算エンジンであれば、ブラウザ内のローカル RAM 上だけで **30種精油の自動展開・82種合算・1%ライン INCI 整形・82行 PIF 陰性証明表出力** まで完全に完結でき、サーバーへの処方送信を **0バイト** に保てます。ブラウザ上ですぐ検証したい場合は以下の2ツールが実務ベースで使えます。

- **1%ライン整形とアレルゲン自動展開**：[EU INCI 全成分表示 1%ライン自動ソート＆アレルゲン展開ツール](https://inci.novaerp.vn/eu-inci-ingredient-list-sorter-calculator/)
- **CPSR / PIF 向け82行定量表の出力**：[EU 2023/1545 PIF Annex III アレルゲン宣言表ジェネレーター](https://inci.novaerp.vn/pif-allergen-declaration-generator/)

### 5.2 AI エージェント向けリモート MCP（Streamable-HTTP）連携

社内品質保証（QA）ツールや AI コーディング環境（Claude Code / Cursor 等）から、CAS 番号の公式グルーピング名照合やリーヴオン／リンスオフの閾値試算を呼び出したい場合は、以下の Streamable-HTTP MCP エンドポイントを接続できます。

```json:mcp-config.json
{
  "mcpServers": {
    "incishield": {
      "type": "streamable-http",
      "url": "https://api.novaerp.vn/mcp/incishield"
    }
  }
}
```

提供されている決定論ツールは次の2種類です。

- `check_cosmetic_allergen_thresholds`：構造化処方配列またはインライン文字列からリーヴオン（`10 ppm`）／リンスオフ（`100 ppm`）閾値判定、精油プリセット展開、Annex II `HICC` 禁止ガード、EU Art. 19(1)(g) INCI ラベル文字列を一括返却
- `lookup_eu_allergen_2023_1545`：INCI 名・CAS 番号・別名（例：`Iso E Super`、`54464-57-2`、`Rose Ketones`、`Bergamot`）から公式 Annex III グルーピング名と法的リファレンスを照合

:::message
機密処方（クライアントの本番 `% w/w` 定量レシピ）を扱う際は、リモート MCP ではなくブラウザ RAM 完結ツールまたは手元で実行するローカルスクリプトを使用し、リモート MCP は CAS 番号照合や公開サンプル処方の検証用途に限定する運用を推奨します。
:::

---

## まとめ：EU 規則 2023/1545 対応システムの実装チェックリスト

- [ ] 厳密超過（`>`）かつ浮動小数点誤差耐性（`+ 1e-9` または `Decimal`）でリーヴオン `0.001%`／リンスオフ `0.01%` を判定している
- [ ] 異性体・複数 CAS 番号（`Limonene`, `Citral`, `Pinene`, `Terpineol` 等）と全体精油29種を原料横断で合算している
- [ ] `HICC (Lyral)`・`Lilial (BMHCA)` など Annex II 禁止成分をエラー検知するガードを入れている
- [ ] EU Art. 19(1)(g) の 1% ライン降順ソート前に、同一 INCI 成分の重複配合率を合算している
- [ ] ロット間の GC-MS 揺らぎ対策として、閾値 80%〜100% 帯のニア閾値警告と過酸化物価 `< 10 mmol/L` フラグを出している
- [ ] PIF / CPSR 提出用に、非検出項目（`0.00 ppm`）も含めた全82行の陰性証明 CSV を出力できる
