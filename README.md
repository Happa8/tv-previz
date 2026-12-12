# TV配置シミュレーター (WebXR)

インチ数と脚の高さを指定して、スマホのARで部屋にテレビを置いてみる1ファイルのWebアプリ。

- Android Chrome（ARCore対応端末）: WebXR `immersive-ar` + hit-test で床/テレビ台を検出 → タップで配置。
  AR中にサイズ（一般的なインチ刻み）・脚の高さ・向きを変更できる。
- iPhone Safari: WebXR非対応のため、その場でUSDZを生成して AR Quick Look で表示。
- PC: 3Dプレビューのみ。

## 動かし方

WebXRは **HTTPS** が必須（localhostは例外）。

- 手軽: GitHub Pages / Netlify などに `index.html` を置いてスマホで開く。
- ローカル開発: `npx http-server -p 8123` → AndroidをUSB接続し、PCのChromeで
  `chrome://inspect` → Port forwarding で `8123 → localhost:8123` を設定 → スマホで `http://localhost:8123`。
