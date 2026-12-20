# nono-chasm-playground

CHASM: Subterranean Adventure のプロトタイプ（GitHub Pages 公開用）。

- `index.html` … ゲーム本体（約0.2MB）
- `assets/` … 画像素材（`index.html` から相対パスで読み込む）。`index.html` だけをコピーしても素材が出ません。公開時は `index.html` と `assets/` を一緒に上げること。
- `opening.mp4` … オープニングムービー

ローカルで動かすときは `file://` ではなく、フォルダで簡易サーバー（例: `python3 -m http.server`）を立てて開く。
