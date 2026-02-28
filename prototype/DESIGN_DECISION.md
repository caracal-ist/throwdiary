# デザイン決定

## 選択パターン

**ミックス: 03 ミニマリズム × 15 リキッドグラス**

## コンセプト

「静かなガラス」— ミニマリズムの余白・タイポグラフィ・ライトカラースキームをベースに、
入力エリア・カード・ボトムナビなどのコンポーネントにはリキッドグラス（フロストガラス）を適用する。

背景には極めて淡いぼかしブロブ（amber × slate）を置き、
ガラスコンポーネントがその上でわずかに透けることで奥行きを演出する。
派手さを排しつつ、触れたくなる素材感を持つUIを目指す。

## カラースキーム

| 用途 | カラー | 備考 |
|------|--------|------|
| 背景ベース | `#F8FAFC` | スレートホワイト |
| 背景ブロブ1 | `rgba(245,158,11,0.12)` | アンバー（薄） |
| 背景ブロブ2 | `rgba(148,163,184,0.10)` | スレートブルー（薄） |
| ガラスカード背景 | `rgba(255,255,255,0.65)` | フロストガラス |
| ガラスカード枠線 | `rgba(255,255,255,0.90)` | ハイライトエッジ |
| ガラスカード影 | `0 4px 24px rgba(15,23,42,0.07)` | |
| メインテキスト | `#0F172A` | ダークネイビー |
| サブテキスト | `#64748B` | スレートグレー |
| プレースホルダー | `#94A3B8` | |
| アクセント（アンバー） | `#F59E0B` | ストリーク・投稿ボタン・今日ハイライト |
| アクセント薄 | `rgba(245,158,11,0.15)` | ストリークバー背景 |
| 危険色 | `#EF4444` | 削除 |
| 成功色 | `#22C55E` | トースト |

## タイポグラフィ

- 見出し・アクセント文字: **Cormorant Garamond** weight 300–400（Google Fonts）
- 本文・UI全般: **Noto Sans JP** weight 300–400（Google Fonts）
- セクションラベル: Cormorant Garamond / font-size: 10px / letter-spacing: 4px / uppercase

```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400&family=Noto+Sans+JP:wght@300;400&display=swap" rel="stylesheet">
```

## グラスコンポーネント CSS

すべてのカード・入力エリア・ボトムナビに共通適用する：

```css
.glass {
  background: rgba(255, 255, 255, 0.65);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.90);
  box-shadow: 0 4px 24px rgba(15, 23, 42, 0.07);
}
```

ホバー時：

```css
.glass:hover {
  background: rgba(255, 255, 255, 0.80);
  box-shadow: 0 8px 32px rgba(15, 23, 42, 0.10);
}
```

## 背景ブロブ（アンビエント）

```css
/* 固定・非インタラクティブ */
.ambient-blob {
  position: fixed;
  border-radius: 50%;
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
  animation: floatBlob 12s ease-in-out infinite;
}
/* blob-1: アンバー / 左上 */
/* blob-2: スレート / 右下 */

@keyframes floatBlob {
  0%, 100% { transform: translate(0, 0); }
  50%       { transform: translate(20px, -20px); }
}
```

## レイアウト方針（ミニマリズム由来）

- コンテナ padding: `24px 20px 120px`（ボトムナビ分の余白を確保）
- セクション間余白: `32px`
- セクションラベル: letter-spacing 4px、uppercase、font-size 10px
- 区切り線: `1px solid rgba(15,23,42,0.06)`（ミニマリズムのセパレーター）
- 全体のz-index構造: blob(0) → コンテンツ(1) → ボトムナビ(10) → トースト(20) → モーダル(30)

## コンポーネント別ガラス適用

| コンポーネント | ガラス適用 | radius |
|--------------|-----------|--------|
| ストリークバー | `.glass` | `14px` |
| On This Day バナー | `.glass` | `16px` |
| 今日の計画エリア | `.glass` | `16px` |
| 投げ込みエリア | `.glass`（やや厚め: blur 24px） | `20px` |
| エントリー各行 | `.glass`（薄め: rgba 0.45） | `12px` |
| 実績エリア | `.glass` | `16px` |
| ボトムナビ | `.glass`（固定・全幅） | `20px 20px 0 0` |
| トースト | `.glass` | `10px` |
| 削除確認モーダル | `.glass`（やや濃い: rgba 0.80） | `20px` |

## キーアニメーション

- **フェードイン**: 画面初期表示時に各セクションが 0.3s ずつずれて `opacity 0→1 + translateY 8px→0` でフェードアップ
- **ブロブ浮遊**: 背景の2つのブロブが 12s でゆっくり上下に漂う（`floatBlob`）
- **投稿フロー**: 投稿後のエントリー追加時に `.glass` カードが `scaleY 0.96→1 + opacity 0→1` でポップイン（0.2s）
- アニメーションはすべてシンプルに留める（複雑なチェーン禁止）

## アイコンライブラリ

- ライブラリ: **Phosphor Icons (thin)**（ミニマリズムの細線スタイルを継承）
- CDN: `https://cdn.jsdelivr.net/npm/@phosphor-icons/web@2.1.2/src/thin/style.css`
- 使い方: `<i class="ph-thin ph-fire"></i>`

## 実装ガイドライン

1. **背景**: `body` に `background: #F8FAFC` + `position: fixed` の `.ambient-blob` × 2 を配置。z-index=0
2. **コンテンツ**: `z-index: 1` で blob の上に乗せる
3. **ガラス効果**: iOS Safari で `backdrop-filter` が有効なため問題なし。`-webkit-backdrop-filter` も必ず付ける
4. **display:none 原則**: 投稿ボタン・保存ボタン・インライン編集 textarea はすべて `display:none` / `display:block` で管理。`opacity` + `pointer-events` は使わない
5. **ボトムナビ**: `position: fixed; bottom: 0` の `.glass` カード。背景ブロブがナビ越しに透けて見える
6. **フォントサイズ**: 最小 11px、本文 14px、見出し 22–28px
7. **外部依存**: Google Fonts（Cormorant Garamond + Noto Sans JP）+ Phosphor Icons CDN のみ

## 参照プレビュー

- `preview_03_minimalism.html` — レイアウト・タイポグラフィ・カラー
- `preview_15_liquidglass.html` — グラスカード CSS・ブロブ背景・アニメーション

## 参照パターン

- prototype/reference/ （なし）
