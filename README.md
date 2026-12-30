[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# hibi-zakka — design-vintage-sundries-zakka

> **"Tiny flutters in everyday life, through old little things."**

A design study exploring a fictional small zakka (sundries) shop in Nakameguro that mixes vintage finds with handcraft — targeting **a 26-year-old apparel-shop worker who collects kokeshi, old textiles, and writing tools**.

hibi-zakka is a fictional shop created for this design study.

## Overview

| | |
|---|---|
| **Brand** | hibi-zakka (日々雑貨) |
| **Persona** | zakka (Sundries / handcraft) |
| **Live Site** | [design.vintage-sundries-zakka.riumu.net](https://design.vintage-sundries-zakka.riumu.net/) |

## Design Concept

- **Color**: Unbleached linen `#f7f1e8` × hemp `#d4c3a5` × matcha `#697764` × vermilion `#c4513a` × peach-blossom `#d9a89d` for paper, tape, stamps and rules; the deeper `#766646` / `#5f6b5a` / `#ac4733` for text and for the labels it sits on
- **Typography**: Klee One (display/body) × BIZ UDPMincho (subhead) × Yuji Syuku (accents). Body 15–16px, nothing under 12px
- **Aesthetic**: Natural wa-modern × handcraft × kraft paper collage
- **UX**: Three polaroids with masking tape that fan out when pressed, ruled notepad with the text sitting on the lines, monthly events block, hanko seal after the owner's name
- **Menu**: Below 700px, a "メニュー" button (14px, 46px high, 2px corners) drops one sheet of paper held by masking tape, built on `popover`; from 700px the same list sits in the header
- **Signature motion**: The stacked photos spring open into a fan one by one, and stack back in reverse order (`.fuda`) — hero only
- **Texture**: Kraft paper, washi tape stripes, highlighter swipes. Illustrations are inline SVG drawn to match each item's name and count, no photos

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## Spec

See [spec.md](./spec.md) for the full design specification.

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-vintage-sundries-zakka
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-vintage-sundries-zakka
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-vintage-sundries-zakka`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

vintage-sundries persona series — 1 of 4. Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# 日々雑貨 — design-vintage-sundries-zakka（日本語）

> **「日々の小さなときめきを、古い雑貨で。」**

ヴィンテージ雑貨 ・ デザイン研究シリーズの雑貨総合ペルソナ。**26歳・手しごと好きのアパレル店員**——こけし・古布・古い手紙の道具を少しずつ集めて、毎日の暮らしに小さなときめきを加えたい層——に特化した、中目黒の架空店舗です。

日々雑貨は本デザイン研究のために作成した架空店舗です。

## 概要

| | |
|---|---|
| **ブランド** | 日々雑貨（hibi-zakka） |
| **ペルソナ** | zakka（雑貨総合・手しごと） |
| **公開URL** | [design.vintage-sundries-zakka.riumu.net](https://design.vintage-sundries-zakka.riumu.net/) |

## デザインコンセプト

- **カラー**: 生成り × 麻色 × 抹茶 × 朱 × 薄紅（紙・テープ・はんこ・罫）。文字と、文字を載せる札の地には、同じ色相の濃いほう `#766646`・`#5f6b5a`・`#ac4733`
- **フォント**: Klee One（教科書体）× BIZ UDPMincho（サブ見出し）× Yuji Syuku（アクセント）。本文 15〜16px、いちばん小さい字も 12px
- **世界観**: ナチュラル和モダン × 手しごと × クラフト紙コラージュ
- **UX**: ポラロイド3枚＋マスキングテープ（押すと扇に開く）、字が罫線に乗るノート背景、催し（月日カード）、署名の後ろの店主印
- **メニュー**: 700px 未満は「メニュー」（14px・高さ 46px・角丸 2px）で、テープで留めた紙が 1 枚下りる（`popover`）。700px からは同じリストを帯に並べる
- **その店らしい動き**: 重なった写真の札が 1 枚ずつ弾んで扇に開き、押すと逆の順に重なる（`.fuda`）。ヒーローの 1 か所だけ
- **テクスチャ**: クラフト紙、マスキングテープ、蛍光ペン強調。挿絵は SVG で、品名と数に合わせて描く。写真は使わない

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。デザイン判断の経緯は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

ヴィンテージ雑貨 ・ ペルソナシリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。
