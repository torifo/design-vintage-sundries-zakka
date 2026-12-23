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

- **Color**: Unbleached linen `#f7f1e8` × hemp `#d4c3a5` × matcha `#697764` × vermilion `#c4513a` × peach-blossom `#d9a89d`
- **Typography**: Klee One (display/body) × BIZ UDPMincho (subhead) × Yuji Syuku (accents)
- **Aesthetic**: Natural wa-modern × handcraft × kraft paper collage
- **UX**: Polaroids with masking tape, notepad ruled background, monthly events block, hanko-stamped greetings
- **Texture**: Kraft paper, washi tape stripes, highlighter swipes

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
| **ペルソナ** | zakka（雑貨総合 ・ 手しごと） |
| **公開URL** | [design.vintage-sundries-zakka.riumu.net](https://design.vintage-sundries-zakka.riumu.net/) |

## デザインコンセプト

- **カラー**: 生成り × 麻色 × 抹茶 × 朱 × 薄紅
- **フォント**: Klee One（教科書体）× BIZ UDPMincho（サブ見出し）× Yuji Syuku（アクセント）
- **世界観**: ナチュラル和モダン × 手しごと × クラフト紙コラージュ
- **UX**: ポラロイド＋マスキングテープ、ノート罫線背景、催し（月日カード）、店主印
- **テクスチャ**: クラフト紙、マスキングテープ、蛍光ペン強調

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。デザイン判断の経緯は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

ヴィンテージ雑貨 ・ ペルソナシリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
