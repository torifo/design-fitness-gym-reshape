---
name: design-fitness-gym-reshape
description: "fitness gym / studio landing-page design study — 'reshape' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'reshape'-style fitness gym / studio site aesthetic. 静かに、確実に、鍛え直す. fitness gym / studioの「reshape」テーマLPのデザイン参照スキル。"
---

# design-fitness-gym-reshape

A landing-page **design study** for a fictional **reshape**-theme fitness gym / studio (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「reshape」テーマのfitness gym / studio LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'reshape'-style fitness gym / studio site — match its palette, typography and layout discipline.
- **JP:** 「reshape」系のfitness gym / studioサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (`:root` in the `<style>` block), layout, markup, and vanilla JS at the end / 1 枚で完結。CSS の変数は `<style>` の `:root`、JS は末尾
- `spec.md` — requirements, design decisions, button & layout rules / 仕様・設計判断・ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — what to carry into the next build / 次に作るときに効くこと
- `README.md` — brand context and install guide / 店の背景と導入のしかた

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### ブランドコンセプト
> **静かに、確実に、鍛え直す。**

RIZAP 的な「赤×黒×顔出しビフォーアフター」の煽り訴求の反面教師として、
体組成 metric（体脂肪率・除脂肪量・周径囲・VO₂ Max）の透明な開示によって
3〜6 ヶ月の transformation を証明する premium personal training boutique を演出している。

- **配色** — Carbon Black `#0e0e10` × Bone White `#f4f1ec` × Ember Orange。橙は 3 段で、塗りと生成りの上の文字は `#c2410c`、黒の上の文字と線は `#ea580c`、触れたときの塗りは `#9a3412`
- **書体** — Inter Tight（欧文 sans）/ Fraunces（欧文 serif）/ Shippori Mincho B1（和文 serif）/ Noto Sans JP（和文 sans）/ JetBrains Mono（数値）
- **写真** — グレースケール統一。最初の写真は器具（ロープ）のマクロ、トレーナーの欄は顔ではなく付き添う後ろ姿・作り置き・肩を確かめる手元（Unsplash）
- **CTA** — Ember Orange に唯一の彩度を集約し、「無料カウンセリング予約」に集約。塗りのボタンは 1 画面に 1 つで、頭の帯は枠線のボタン

### 反面教師として避けたこと
- 赤色のアクセント（純赤 = 煽り）→ Ember Orange（熱を持った金属色）に置換
- 顔出しビフォーアフター → 体組成 metric のモニタ風 SVG に置換
- 「○○ kg 痩せた！」訴求 → 平均値 + N 数 + 期間の透明開示に置換
- 月額サブスク mass-market 訴求 → 12週 / 16週 / 24週の有限期間 transformation

### Buttons & layout / ボタンと配置
| 軸 | 採用 |
|---|---|
| ボタン | 標準は文字 16px・高さ 52px、小は文字 14px・高さ 46px。太さ 600・角丸 2px |
| 押す場所 | 文の外のリンクは高さ 44px 以上、開いたメニューの行は 52px |
| 頭の帯 | 1024px 以上は 80px で横並び。それ未満は 64px で、店名・「メニュー」・予約の 1 行 |
| メニュー | 体組成モニタと同じ黒地に破線の行。節の番号・英字・日本語の名前を 1 行に並べる |
| 節の間隔 | 上下 88px、768px 以下は 56px。左右の余白は帯・節・足元とも `--edge` の 1 つ |
| 文字の大きさ | 本文 15〜16px、英字の札は JetBrains Mono 12px（これより小さくしない） |
| この店の動き | グラフの目盛り W1・W4・W8・W12 が左から順に満ち、同じ週まで線が伸びる。押すとその週まで戻る |

## 流用するときの決まり / Rules when reusing
- **橙は地の色で使い分ける / Pick the orange by its ground:** 生成りの上は `--accent`、黒の上は `--accent-hi`。`--line`・`--line-dark` は線だけに使い、文字にしない。 / Use `--accent` on bone and `--accent-hi` on black; never set text in the line colours.
- **順に満ちる動きは、期間を示すグラフの 1 か所だけ / One meter, only on the timeline:** 満ちた数 `--lv` を替えると、区切りの色と線の長さが一緒に変わる。点は 4 等分した各列の真ん中に置く。見えるまで隠すのは線だけで、文字と数値は隠さない。 / Drive everything from `--lv`, keep each data point centred in its column, and never hide the text.
- **数値のそばに、必ず条件を書く / Numbers always carry their conditions:** 平均・人数・期間・個人差をグラフの近くに置く。ここを削ると、煽らない店の説得力が無くなる。 / Keep the sample size, period and disclaimer next to the chart.
- **写真は中身を目で見て選ぶ / Look at every photo:** 顔や鍛えた体を主役にせず、器具・手元・仕事を白黒で見せる。番号や数値の札は足元に置き、顔にかけない。 / Show tools and hands in greyscale, not faces or physiques; keep captions at the foot of the photo.
- **和文は切れ目を自分で決める / Place the Japanese line breaks yourself:** 本文は `keep-all` と `<wbr>`、見出しは `.ph`、「3〜6ヶ月」のような数は `.nb`。文を差し替えたら置き直す。 / Re-place `<wbr>`, `.ph` and `.nb` whenever the copy changes.
- **やらないこと / Avoid:** 赤、顔出しの前後比較、`opacity: 0` から始まる現れ方、点滅し続ける印、塗りのボタンを 1 画面に 2 つ置くこと。 / No red, no before/after faces, no fade-from-zero reveals, no endless blinking, no two filled buttons on one screen.

## Tech / 技術
- Pure HTML + CSS + Vanilla JS（ビルドステップなし）
- シングルファイル `index.html`
- Google Fonts（使う太さだけを読み、届く前から描き始める）
- 節の現れ方は CSS の `view()` で 24px 持ち上がるだけ（文字は隠さない）、`prefers-reduced-motion` 完全対応
- 768px 以下で 1 カラム化（ヒーローは 639px 以下）、1024px 未満はメニューを `popover` で開く（FR-10）

## How to apply / 適用方法
1. Reuse the custom properties in `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, content and photos.
3. Keep the palette, font pairing and layout discipline described above, and follow the rules when reusing.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
