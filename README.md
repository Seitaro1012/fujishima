# 有限会社 藤島建設 コーポレートサイト

東京都町田市の住宅建築会社「有限会社 藤島建設」の公式コーポレートサイト（静的サイト）です。

公開URL: https://fujishimakensetsu.jp/

## ページ構成

| ページ | パス |
| --- | --- |
| トップ | `/` (`index.html`) |
| 代表挨拶 | `/greeting/` |
| 施工例 | `/example/` |
| 会社概要 | `/company/` |

## ディレクトリ

```
.
├── index.html            # トップページ
├── greeting/ example/ company/  # 各下層ページ
├── src/sass/             # SCSS ソース（編集対象）
├── assets/
│   ├── css/              # gulp でコンパイルされた CSS（出力先・直接編集しない）
│   ├── js/               # main.js / layout.js / ライブラリ
│   ├── images/           # 画像
│   └── lib/              # Splide などの外部ライブラリ
├── sitemap.xml / robots.txt
└── gulpfile.js
```

共通ヘッダー・フッターは `assets/js/layout.js` にテンプレートとして定義し、
各ページの `#fk-header-js` / `#fk-footer-js` へ `assets/js/main.js` が挿入します。

## 開発（CSS ビルド）

SCSS を編集したら gulp でコンパイルします。

```bash
npm install        # 初回のみ
npx gulp sass      # 一度だけコンパイル
npx gulp watch     # 変更を監視して自動コンパイル
```

`src/sass/**/*.scss` を編集し、出力される `assets/css/` は直接編集しないでください。

## 使用ライブラリ

- [Splide](https://splidejs.com/) … トップのメインビジュアルスライダー
- jQuery 3.7.1 … スクロール連動アニメーション
- body-scroll-lock … 施工例ページのモーダル表示時のスクロール制御
