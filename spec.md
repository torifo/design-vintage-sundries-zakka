# 日々雑貨 — vintage-sundries/zakka Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-23
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
手しごとや古道具に関心を持つ20代女性は、ナチュラル系雑貨ECが「定番デザインの繰り返し」になりがちで、新規参入店の個性が伝わらないと感じている。雑誌「天然生活」のような誌面体験を、Web上で再現する事例が不足している。

### Goal
中目黒の小さな雑貨店という設定で、こけし・古布・ガラス瓶・紙ものを扱う日々の古道具店「日々雑貨（hibi-zakka）」を、Klee One+ BIZ UDPMincho+ Yuji Syuku の3書体構成、生成り×麻色×抹茶×朱の配色、マスキングテープ・ポラロイド・はんこ・ノート罫線で構築する。

### Non-Goals
- 在庫検索、カート、決済
- 動画コンテンツ
- 海外フォントの併用

### Background
- 日々雑貨（hibi-zakka）は本デザイン研究のための架空店舗
- 同シリーズ4作の中で「親しみ ・ 手書き感」が最も強いサイト

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 手しごと好きアパレル店員（三浦 結衣想定） | ページを開いた瞬間「友人に教わるおすすめ店」のような親しみを感じたい | 構えずに商品を覗ける |
| US-02 | 同上 | 店主の手帖（読みもの）を読みたい | 商品の選び方や手入れ方法を学べる |
| US-03 | 同上 | 催し（イベント）情報を知りたい | 蚤の市やワークショップに参加できる |
| US-04 | 同上 | スマホでも読みやすい配置がほしい | 通勤中にも気軽に覗ける |

### Acceptance Criteria

**US-01:**
- WHEN ページが読み込まれた THEN ポラロイド3枚＋手紙風の挨拶＋蛍光ペン風マーカーが現れる
- WHEN 表示後 THEN クラフト紙のような暖色背景と手書き書体が「友人の手紙」感を出す

**US-02:**
- WHEN 「店主の手帖」セクションに到達した THEN ノート罫線背景＋蛍光ペンの強調＋店主印で、エッセイ風に読める

**US-03:**
- WHEN 「催し」セクションに到達した THEN 月・日・曜日のカード＋会場情報＋参加費が確認できる

**US-04:**
- WHEN 360px 幅で閲覧した THEN 頭の帯は 1 行に収まり、ポラロイドは重なったまま 3 枚の名前が読め、商品グリッドは1カラムになる
- WHEN 「写真をひろげる」かポラロイドを押した THEN 3 枚が扇に開き、もう一度押すと重なる

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | ヒーロー（手紙風＋ポラロイド3枚） | P0 | 微回転で「貼った」感。押すと扇に開く |
| FR-02 | お店の品グリッド（6商品） | P0 | マスキングテープ装飾 |
| FR-03 | お便り（読みもの3本） | P0 | レターパッド風 |
| FR-04 | 催しセクション（4件） | P0 | 月・日カード |
| FR-05 | 店主の手帖（ノート罫線背景） | P0 | 蛍光ペンの強調 |
| FR-06 | 店の案内＋SNS リンク | P0 | 抹茶色のカードで強調 |
| FR-07 | スクロールリビール（float-in） | P1 | 15px、1s |
| FR-08 | ヘッダー（はんこ風シール） | P0 | 朱の丸シール。700px 未満はリンクをメニューの紙に入れる |
| FR-09 | モバイル対応（360px） | P0 | 頭の帯 1 行、ポラロイド・グリッド再構成 |

---

## 4. Architecture

```
zakka/index.html
├── <header>                       # 「日」のはんこ＋ロゴ＋メニュー
├── <section class="hero">         # 手紙風挨拶＋ポラロイド3枚
├── <section id="shop">            # お店の品 6商品
├── <section id="otayori">         # お便り 3本
├── <section id="moyooshi">        # 催し 4件
├── <section id="techo">           # 店主の手帖（ノート罫線）
├── <section class="annai">        # 店の案内＋SNS
└── <footer>                       # 頁内リンク＋ほかの三店
```

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| テーマ | ライト（明） | クラフト紙の親しみ | ダーク・暖（民藝と被る） |
| 主書体 | Klee One | 教科書体の手書き感 | Hina Mincho（強すぎる） |
| 装飾 | テープ・ポラロイド・はんこ | 手紙の語彙 | 印章・レコード |
| アニメ | float-in 軽快＋写真の札が扇に開く弾み | 紙が舞い、札を手で広げる感じ | 強いスライド |
| 補色 | 朱＋抹茶＋薄紅 | 和雑貨配色 | くすみカラー |
| 文字の色 | 飾りと同じ色相の濃いほう（`-moji`） | 4.5:1 以上で読める | 飾りの色のまま |

---

## 5. Design System

### Color Palette
```css
--kinari:#f7f1e8;
--kami:#fffdf6;
--asa:#d4c3a5;
--asa-koi:#a8946d;     /* 罫と飾り */
--asa-moji:#766646;    /* 文字 */
--matcha:#697764;      /* 罫と飾り */
--matcha-moji:#5f6b5a; /* 文字と、文字を載せる地 */
--matcha-koi:#4a5c3a;
--shu:#c4513a;         /* はんこ・テープ・24px 以上の字 */
--shu-moji:#ac4733;    /* 小さな字 */
--benibara:#d9a89d;
--kraft:#c8b48e;
--sumi:#2a2520;
```

### Typography
```css
--font-tegaki:'Klee One',serif;
--font-mei:'BIZ UDPMincho',serif;
--font-yu:'Yuji Syuku',serif;
```

### Decoration
- マスキングテープ: `repeating-linear-gradient` で縞模様、`mix-blend-mode: multiply`
- ポラロイド: 白背景＋下にキャプション、`box-shadow` で軽い影
- ノート罫線: 1px の線を `--kei`（2.25rem）ごとに敷く。本文の行の高さも同じ `--kei` にして、字を罫線に乗せる
- はんこ印: 円形＋朱、店主のサイン代わり

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタン | 標準 16px（写真をひろげる）・小 14px（メニュー）の 2 つ。高さはどちらも 46px、太さ 600、角丸 2px。白い紙（`--kami`）に墨の細い線。塗りのボタンは置かない |
| 押せる文字 | `.link`。高さ 46px（メニューの紙の中は 52px）。触ると蛍光ペンの帯が左から伸びる。お便りから品・催しへのリンクだけ朱の下線を付ける |
| 頭の帯 | 700px 未満は高さ 72px で、店名と「メニュー」の 1 行。リンクは `popover` の紙 1 枚に入れる。700px からは同じリストを横に並べる |
| 節の間隔 | `--ma`：狭い画面 3.5rem・780px から 5.5rem。左右の余白は `--gut` の 1 つ（中身は最大 1240px） |
| 商品の並び | 1 列 → 600px から 2 列 → 980px から 3 列（6 点でいつも穴が空かない） |
| 文字の色 | `--asa-moji`・`--matcha-moji`・`--shu-moji`。`-moji` の付かない麻・抹茶・朱は、罫・テープ・はんこ・24px 以上の字だけ |
| その店らしい動き | 写真の札 `.fuda`。1 枚 0.35 秒、45ms ずつずらして扇に開き、重ねるときは逆の順に 30ms ずつ戻る（`cubic-bezier(.3,1.45,.5,1)`）。手本は UI Moments の Radial Menu |
| 札の開き方 | ボタンか札を押すと、開いたまま留まる（`aria-expanded`）。マウスは載せているあいだだけ開く。重なったままでも 3 枚の名前が読める |

---

## 9. Testing Strategy

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | ポラロイド3枚の位置、グリッド6商品、ノート罫線連続 |
| Mobile (360px) | 頭の帯が 1 行、メニューの紙、写真の札の重なりと広がり（名前が隠れない・横にはみ出さない）、グリッド1カラム化、催しカード再配置 |
| アニメ | float-in × IntersectionObserver なしの単純表示 |
| ホバー | 商品カード hover で transform translate＋shadow 強化 |
| フォント | Klee One・BIZ UDPMincho・Yuji Syuku 正常表示 |

---

## 10. Implementation Notes

- **ポラロイド回転**: 重なりは -4.5deg / +7deg / -3deg で、自然な「貼った」位置感を表現。広がりは手前の 1 枚を中央の上、残りを左右へ ±7deg で置く
- **テープ装飾**: `:nth-child(3n+1/2/n)` で3色のテープを順に配色（朱／抹茶／薄紅）
- **蛍光ペン**: `background: linear-gradient(transparent 60%, var(--benibara) 60%, ... 90%, transparent 90%)`
- **ノート罫線**: section の地に罫線を敷き、本文のすぐ左に1本の朱線で「左閉じノート」を再現。罫線の始まりは本文の 1 行目に合わせる
- **店主印**: 署名の後ろに、朱の円＋「印」文字を `::after` で置く
- **入りの動き**: `translate` と `animation-fill-mode:backwards` で書く。`transform` と `both` にすると、終わったあとも傾きと hover を上書きする

---

## 11. Open Questions

| # | Question | Status |
|---|----------|--------|
| 1 | お便り（読みもの）を個別ページとして展開するか | Open |
| 2 | 催しは Google Calendar 連携するか | Open |
| 3 | SNS リンクを実装する場合の対象 SNS は | Confirmed: Instagram, Twitter, note |

---

## References

- [navigator README](../README.md)
- Font: [Klee One](https://fonts.google.com/specimen/Klee+One), [BIZ UDPMincho](https://fonts.google.com/specimen/BIZ+UDPMincho), [Yuji Syuku](https://fonts.google.com/specimen/Yuji+Syuku)
- Inspiration: 雑誌「天然生活」、雑誌「クウネル」、倉敷意匠の店構え、D&DEPARTMENT 和モダン側
