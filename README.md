# 空き缶キック（Vercel公開用）

シュールな障害物コースを空き缶を蹴って進み、ゴミ箱に入れる3Dブラウザゲーム。
MuseのSpace「空き缶キック」から書き出した公開用ファイル一式。

## 構成
- `index.html` — ゲーム本体（自己完結）
- `assets/three.min.js` — Three.js ライブラリ
- `icon.webp` — アイコン

## Vercelへのデプロイ
このフォルダをGitHubリポジトリにpushし、Vercelで Import するだけで公開できます（ビルド設定不要、Output Directory はルートのまま）。

## 広告について
`index.html` 内の `var AD={client:"",bannerSlot:"",interstitialSlot:"",seconds:3};` に
AdSenseのクライアントIDとスロットIDを入れると、バナー枠とインタースティシャル枠が
実広告に切り替わります。未設定の間はダミー枠が表示されます。
