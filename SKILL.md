---
name: design-vintage-sundries-zakka
description: "vintage sundries / zakka shop landing-page design study — 'zakka' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'zakka'-style vintage sundries / zakka shop site aesthetic. Tiny flutters in everyday life, through old little things. vintage sundries / zakka shopの「zakka」テーマLPのデザイン参照スキル。"
---

# design-vintage-sundries-zakka

A landing-page **design study** for a fictional **zakka**-theme vintage sundries / zakka shop (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「zakka」テーマのvintage sundries / zakka shop LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'zakka'-style vintage sundries / zakka shop site — match its palette, typography and layout discipline.
- **JP:** 「zakka」系のvintage sundries / zakka shopサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, `<style>` (design tokens in `:root` + layout) and a short `<script>` / 1 枚で完結（CSS の変数も JS もこの中）
- `spec.md` — design decisions and measured values (buttons, header, spacing, text colors, motion) / 決めた値の表
- `DESIGN_LEARNINGS.md` — what to watch for when building the next one / 次に作るときに効くこと
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | hibi-zakka (日々雑貨) |
| **Persona** | zakka (Sundries / handcraft) |
| **Live Site** | `design.vintage-sundries-zakka.riumu.net` |

### Design Concept
- **Color**: Unbleached linen `#f7f1e8` × hemp `#d4c3a5` × matcha `#697764` × vermilion `#c4513a` × peach-blossom `#d9a89d` for paper, tape, stamps and rules; the deeper `#766646` / `#5f6b5a` / `#ac4733` for text and for the labels it sits on
- **Typography**: Klee One (display/body) × BIZ UDPMincho (subhead) × Yuji Syuku (accents). Body 15–16px, nothing under 12px
- **Aesthetic**: Natural wa-modern × handcraft × kraft paper collage
- **UX**: Three polaroids with masking tape that fan out when pressed, ruled notepad with the text sitting on the lines, monthly events block, hanko seal after the owner's name
- **Menu**: Below 700px, a "メニュー" button (14px, 46px high, 2px corners) drops one sheet of paper held by masking tape, built on `popover`; from 700px the same list sits in the header
- **Signature motion**: The stacked photos spring open into a fan one by one, and stack back in reverse order (`.fuda`) — hero only
- **Texture**: Kraft paper, washi tape stripes, highlighter swipes. Illustrations are inline SVG drawn to match each item's name and count, no photos

### 概要
| | |
|---|---|
| **ブランド** | 日々雑貨（hibi-zakka） |
| **ペルソナ** | zakka（雑貨総合・手しごと） |
| **公開URL** | `design.vintage-sundries-zakka.riumu.net` |

### デザインコンセプト
- **カラー**: 生成り × 麻色 × 抹茶 × 朱 × 薄紅（紙・テープ・はんこ・罫）。文字と、文字を載せる札の地には、同じ色相の濃いほう `#766646`・`#5f6b5a`・`#ac4733`
- **フォント**: Klee One（教科書体）× BIZ UDPMincho（サブ見出し）× Yuji Syuku（アクセント）。本文 15〜16px、いちばん小さい字も 12px
- **世界観**: ナチュラル和モダン × 手しごと × クラフト紙コラージュ
- **UX**: ポラロイド3枚＋マスキングテープ（押すと扇に開く）、字が罫線に乗るノート背景、催し（月日カード）、署名の後ろの店主印
- **メニュー**: 700px 未満は「メニュー」（14px・高さ 46px・角丸 2px）で、テープで留めた紙が 1 枚下りる（`popover`）。700px からは同じリストを帯に並べる
- **その店らしい動き**: 重なった写真の札が 1 枚ずつ弾んで扇に開き、押すと逆の順に重なる（`.fuda`）。ヒーローの 1 か所だけ
- **テクスチャ**: クラフト紙、マスキングテープ、蛍光ペン強調。挿絵は SVG で、品名と数に合わせて描く。写真は使わない

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` of `index.html` (color / type / tape / spacing) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **見出し / Headings:** 語のまとまりを `.ph` で包んでそこだけで折る。段落の最後のまとまりも包み、最後の行に 1〜3 文字だけ残さない。蛍光ペンの帯は左へ `.15em` はみ出させ、字の左端は次の行とそろえる。 / Wrap phrases in `.ph` so lines break only there, and wrap each paragraph's closing phrase so no 1–3 character last line is left; let the highlighter overshoot `.15em` to the left while the letters stay aligned.
- **色 / Color:** うすい麻・抹茶・朱は紙・テープ・はんこ・罫だけに使い、文字と、文字を載せる札の地は `-moji` の付く色にする。 / Pale hemp, matcha and vermilion are for paper, tape, stamps and rules; use the `-moji` tones for text and the labels under it (4.5:1 or more).
- **重ねる札 / Stacked cards:** 重なったままでも全部の名前が読める位置に置く。マウスは載せているあいだだけ開き、押すと開いたまま留まる。開く・重ねるは、必ず文字の付いたボタンでもできるようにする。 / Every caption stays readable while stacked; hover previews the fan, a press keeps it open, and a labelled button always does the same.
- **動き / Motion:** 弾むのは写真の札とメニューの紙だけ。ほかは蛍光ペンの帯と、押したときの縮みにとどめる。入りの動きは `translate` と `backwards` で書き、傾きと hover を消さない。 / Only the photo cards and the menu sheet spring; everything else is a highlighter stroke and a slight press. Write the entrance with `translate` and `backwards` so tilts and hovers survive.
- **罫線 / Ruled paper:** 罫線の間隔・本文の行の高さ・見出しの余白を 1 つの変数（`--kei`）にそろえ、字を罫線に乗せる。 / Tie the rule pitch, line height and heading margins to one variable so the text sits on the lines.
- **やらないこと / Avoid:** 左だけ太い帯のカード、塗りの主ボタン、漢数字を「─」でつなぐこと（「一」に見える）。 / No left-bar cards, no filled primary buttons, no dashes between kanji numerals (they read as 一).

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
