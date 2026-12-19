# NISA・iDeCoお得配分アプリ

「給与・住民税・節税シミュレーター」から出力したJSONを読み込み、2026年12月施行のiDeCo拠出限度額改正・新NISA・退職金（手動／会社規程／公務員退職手当条例）・2026年1月施行の10年ルールを踏まえて最適な配分と出口戦略を試算できるブラウザ完結型Webアプリです。

## 同梱ファイル
- `index.html` — アプリ本体（単一HTML）
- `manifest.json` — PWA設定ファイル
- `icon-180.png` — iPhone Safari ホーム画面用アイコン
- `icon-192.png` / `icon-512.png` — Android / Chrome用アイコン
- `nisa_ideco_optimizer_spec.md` — 仕様書

## GitHub Pages 公開手順
1. GitHubで新しいリポジトリを作成し、このZIP内のファイルをルート直下にアップロードしてコミットします。
2. リポジトリの `Settings` → `Pages` から、`Branch` を `main`（`/ (root)`）に設定して保存します。
3. 1〜2分後に発行されたURLへアクセスすると利用できます（スマホの「ホーム画面に追加」にも対応）。
