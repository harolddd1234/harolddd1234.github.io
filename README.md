# harolddd1234.github.io

harolddd1234 のポートフォリオサイトです。

**サイト: https://harolddd1234.github.io/**

- 素の HTML と CSS だけで作っています（JavaScript・ビルドなし）。GitHub Pages で main ブランチをそのまま公開しています。
- 掲載している作品: [journaling-app](https://github.com/harolddd1234/journaling-app)、[daytrip-darts](https://github.com/harolddd1234/daytrip-darts)

## ファイル

```
index.html                    トップ（自己紹介・作品・スキル）
projects/journaling-app.html  journaling-app の設計の詳細
css/style.css
images/                       スクショ（幅720pxの WebP）と OGP 画像（1200×630 の PNG）
```

## 数字や日付を更新するときに直す箇所

反映済み: journaling-app `197ff7f`（2026-12-22）

| 内容 | 箇所 | 出どころ（journaling-app） |
|---|---|---|
| テストの件数・ファイル数と日付 | index.html の「技術的な見どころ」、projects/journaling-app.html の「テストと品質」 | GitHub Actions の CI（ci.yml）のログの「Test Files」「Tests」 |
| スキーマの版数（v13・13回・データを書き換える移行5回） | index.html の「技術的な見どころ」と作品カード、projects/journaling-app.html の「見てほしい3点」と「データ移行」 | src/db/schema.ts の `this.version(N)` の最大値と、行頭の `.upgrade(` の数 |
| 今後の課題 | projects/journaling-app.html の「今後の課題」 | docs/app_specification.md の更新履歴 |
| 最終更新日 | 直したページのフッター（直すたびにその日の日付） | － |
| 行番号付きのリンク（コミットSHAで固定） | projects/journaling-app.html の「→ 該当コード」。元のファイルが変わったら、SHA と行番号を一緒に直す | リンク先のファイル |
| ファイルへのリンク（master） | projects/journaling-app.html の「→ 該当コード」など | ファイルの名前変更・削除で切れる |

画像を差し替えるときは、ブラウザや GitHub Pages のキャッシュ（約10分）で古い画像が残らないよう、ファイル名を変えます。

## ライセンス

ポートフォリオとして公開しています。ライセンスは設定していないため、転用・再配布はご遠慮ください。
