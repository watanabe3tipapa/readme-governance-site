# readme-governance-site

GitHub Pages で公開している `readme-governance`（README 品質ゲート基盤）のランディングページです。

https://watanabe3tipapa.github.io/readme-governance-site/

## 構成

- `index.html` … ランディングページ
- `.github/workflows/deploy-pages.yml` … GitHub Pages へのデプロイ

## デプロイ

`main` ブランチの `index.html` 変更を push すると、Actions が自動で Pages へデプロイします。

> 実装本体（検査 Action・管理コンソール等）は private リポジトリで運用しています。このリポジトリは公開ランディングページのみを保持します。