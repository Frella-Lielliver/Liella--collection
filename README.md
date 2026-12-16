# Liella! CD Collection

Love Live! Superstar!! の Liella! の CD を一覧にして、持っているものにチェックをつけるためのページです。

- 公開先（予定）：https://frella-lielliver.github.io/Liella--collection/
- 個人サイト：https://frella-lielliver.github.io/ （準備中）の「つくったもの」から紹介しています

## できること

- 発売済みタイトル数、所持数、未所持数と、コレクションの進み具合を表示する
- タイトルで検索する
- 「全て／未所持／所持済み」と、カテゴリ（アルバム、シングル、挿入歌など）で絞り込む
- 各 CD から公式の商品ページを開く
- オーナーとしてログインしているときだけ、チェックをつけ外しできる
- 所持している CD の番号を、CSV / JSON / テキストからまとめて取り込める

## 構成

```
Liella--collection/
  index.html   ページ本体（HTML・CSS・JavaScript をすべてこの1ファイルに書いている）
  README.md    このファイル
```

ビルドの手順はありません。`index.html` をそのまま公開します。

### index.html の中身

| 部分 | 内容 |
|---|---|
| `<script type="module">` | Firebase の設定、ログイン、所持データの読み書き、CD の一覧データ（`CDS`）、表示の処理 |
| `<style>` | 見た目。色は `:root` の変数で管理し、ダークモードにも対応 |
| `<body>` | ヘッダー、集計、検索と絞り込み、一覧、インポート画面 |

### データの持ち方

- **CD の一覧**：`index.html` の中の `CDS` に、1枚ずつ書いています。
  - `id`：番号（所持データと結びつける値。変えない）
  - `t`：タイトル
  - `v`：盤の種類
  - `d`：発売日
  - `c`：カテゴリ
  - `n`：補足
  - `u`：公式の商品ページ
- **所持状況**：Firebase の Firestore（`collection/owned` の `ids`）に保存しています。どの端末から開いても同じ状態になります。

### 使っているサービス

- Firebase Authentication（Google ログイン）
- Cloud Firestore（所持状況の保存）
- Google Fonts（Noto Sans JP）

## 新しい CD を追加するとき

1. `index.html` の `CDS` の最後に1行足す（`id` は今ある最大の番号の次にする）
2. ブラウザで開いて、一覧に出ることを確認する
3. コミットして Push する

## 公開のしかた

GitHub の Settings → Pages で、公開元を `main` ブランチの `/(root)` にします。

Google ログインを使うには、Firebase コンソールの Authentication → 設定 → 承認済みドメインに、公開先のドメイン（`frella-lielliver.github.io`）を追加しておく必要があります。

## 注意

本ページは個人が作った非公式のコレクション管理ページです。各商品の詳細は公式の商品ページを確認してください。
