# まちづくり（公開用ファイル一式）

このフォルダの中身をそのまま静的ホスティングに置けば、誰でもURLから遊べます。
サーバー側の処理は不要です（HTMLとJavaScriptだけで動きます）。

## 入っているもの
- index.html … ゲーム本体
- three-bundle.js … 3D描画ライブラリ（Three.js）
- sw.js … オフラインで遊ぶためのキャッシュ（更新時は中の `machi-vXX` の数字を上げる）
- manifest.webmanifest / icon-*.png / apple-touch-icon.png … ホーム画面に追加したときのアプリ情報とアイコン
- og-image.jpg … SNSでURLを貼ったときに出る画像
- .nojekyll … GitHub Pages用（そのまま置いておく）

## GitHub Pages で公開する（無料・URLがずっと同じ）
1. GitHubで新しいリポジトリを作る（例：machi、公開＝Public）
2. 「Add file → Upload files」でこのフォルダの中身を全部アップロードして「Commit」
3. リポジトリの「Settings → Pages」で、Branch を main / (root) にして保存
4. 数分後、`https://ユーザー名.github.io/machi/` で遊べるようになる

### アップデートするとき
新しい index.html などを同じ場所にアップロードし直すだけ。
遊んでいる人は、次にアプリを開いたときに自動で新しい版になります。
（セーブデータは各自の端末に残るので、更新しても消えません）

## 注意
- セーブデータはプレイヤーの端末（ブラウザ）の中だけに保存され、外部には送信しません。
- フォント（M PLUS Rounded 1c）は Google Fonts から読み込んでいます。
