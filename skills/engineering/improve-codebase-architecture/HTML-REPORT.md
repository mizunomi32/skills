# HTML レポートフォーマット

アーキテクチャレビューは、OS の一時ディレクトリに置く自己完結した単一 HTML ファイルとしてレンダリングされます。Tailwind と Mermaid はどちらも CDN から取得します。Mermaid はグラフ状の図を確実に扱い、手作りの div とインライン SVG はより編集的なビジュアル（質量図、断面図）を扱います。この2つを混ぜてください — すべてを Mermaid に頼ると、ありきたりな見た目になり始めます。

## スキャフォールド

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture review — {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* small custom layer for things Tailwind doesn't cover cleanly:
         dashed seam lines, hand-drawn-feeling arrow heads, etc. */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## ヘッダー

リポジトリ名、日付、そしてコンパクトな凡例: 実線のボックス = module、破線 = seam、赤い矢印 = leakage（漏れ）、太い濃色ボックス = deep module。導入の段落は無し — まっすぐ候補へ入ります。

## 候補カード

図が重みを担います。散文は乏しく、平易で、儀礼なしに用語集（[LANGUAGE.md](LANGUAGE.md)）の語を使います。

各候補は1つの `<article>` です:

- **Title** — 短く、深化に名前を付ける（例: "Collapse the Order intake pipeline"）。
- **Badge row** — 推奨の強さ（`Strong` = emerald、`Worth exploring` = amber、`Speculative` = slate）、加えて依存カテゴリのタグ（`in-process`、`local-substitutable`、`ports & adapters`、`mock`）。
- **Files** — 等幅のリスト、`font-mono text-sm`。
- **Before / After diagram** — 中心。2カラム、横並び。下のパターン参照。
- **Problem** — 1文。何が痛いか。
- **Solution** — 1文。何が変わるか。
- **Wins** — 箇条書き、各6語以下。例: "Tests hit one interface"、"Pricing logic stops leaking"、"Delete 4 shallow wrappers"。
- **ADR callout**（該当する場合）— amber 色付きボックス内に1行。

説明の段落は無しです。図を理解するのに段落が必要なら、図を描き直してください。

## 図のパターン

候補に合うパターンを選んでください。混ぜてください。すべての図を同じ見た目にしないでください — 多様性も肝心です。

### Mermaid グラフ（依存 / コールフローの主力）

「X が Y を呼び、Y が Z を呼ぶ、この混乱を見よ」が要点のときは Mermaid `flowchart` か `graph` を使います。Tailwind でスタイルしたカードで包み、唐突に見えないようにします。classDef で漏れのエッジを赤、deep module を濃色にスタイルします。シーケンス図は「before: 6 ラウンドトリップ、after: 1」に向きます。

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.leak.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### 手作りのボックスと矢印（Mermaid のレイアウトが手強いとき）

モジュールをボーダーとラベル付きの `<div>` として。矢印は relative なコンテナの上に絶対配置したインライン SVG の `<line>` か `<path>` 要素として。「after」の図を、内部がグレーアウトした1つの太枠の deep module として見せたいときに使います — Mermaid では適切な重みでレンダリングできません。

### 断面図（層状の浅さに良い）

水平の帯（`h-12 border-l-4`）を積み、呼び出しが通過する層を示します。Before: 何もしない 6 つの薄い層。After: 統合された責務をラベルした 1 つの太い帯。

### 質量図（「インターフェースが実装と同じ幅」に良い）

モジュールごとに2つの矩形 — 1つはインターフェースの表面積、1つは実装。Before: インターフェース矩形が実装矩形とほぼ同じ高さ（浅い）。After: インターフェース矩形が低く、実装矩形が高い（深い）。

### コールグラフの崩壊

Before: ネストしたボックスとしてレンダリングした関数呼び出しのツリー。After: 同じツリーを1つのボックスに崩し、内部化された呼び出しを中で薄く表示。

## スタイルガイダンス

- コーポレートのダッシュボードではなく、編集的に寄せます。余白をたっぷり。見出しはセリフも可（`font-serif` は stone/slate とよく合う）。
- 色は控えめに: アクセント1色（emerald か indigo）＋漏れには赤、警告には amber。
- 図は高さ約 320px に保ち、before/after がスクロールなしで横並びに収まるようにします。
- 図内のモジュールラベルには `text-xs uppercase tracking-wider` を使います — UI ではなく図式として読めるべきです。
- スクリプトは Tailwind CDN と Mermaid ESM import のみ。レポートはそれ以外は静的です — アプリコードなし、Mermaid 自身のレンダリング以上のインタラクティブ性なし。

## Top recommendation セクション

より大きなカード1つ。候補名、なぜかを1文、そのカードへのアンカーリンク。これだけです。

## トーン

平易な英語で簡潔に — ただしアーキテクチャの名詞と動詞は [LANGUAGE.md](LANGUAGE.md) から直接持ってきます。簡潔さは流れる言い訳になりません。

**正確にこれらを使う:** module、interface、implementation、depth、deep、shallow、seam、adapter、leverage、locality。

**決して置き換えない:** component、service、unit（module の代わり）・API、signature（interface の代わり）・boundary（seam の代わり）・layer、wrapper（module を意味するときの代わり）。

**このスタイルに合うフレーズ:**

- "Order intake module is shallow — interface nearly matches the implementation."
- "Pricing leaks across the seam."
- "Deepen: one interface, one place to test."
- "Two adapters justify the seam: HTTP in prod, in-memory in tests."

**Wins の箇条書き** は用語集の語で利得を名指します: *"locality: bugs concentrate in one module"*、*"leverage: one interface, N call sites"*、*"interface shrinks; implementation absorbs the wrappers"*。*"easier to maintain"* や *"cleaner code"* と書かないでください — それらの語は用語集に無く、場所を占める価値がありません。

ヘッジなし、咳払いなし、"it's worth noting that…" なし。1文が箇条書きにできるなら、箇条書きにしてください。箇条書きが削れるなら、削ってください。用語が [LANGUAGE.md](LANGUAGE.md) に無いなら、新語を発明する前にそこにある語を探してください。
