# ソフトテニス2級審判模擬テスト（PWA）

2級審判講習会の内容をもとにした○×・4択の模擬テストです。GitHub Pagesで公開でき、ホーム画面に追加するとオフラインでも使えます。

## 公開手順
1. GitHubで新しいリポジトリを作る（例：`softtennis-2kyu-test`）
2. このフォルダの中身をリポジトリのルートに置く（`index.html` が一番上の階層に来るように）
3. Settings → Pages → Build and deployment で Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save
4. 1〜2分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開ける

## 更新するとき
`questions.json` を変えたら `sw.js` の `VERSION`（`st2exam-v1` → `st2exam-v2`）も上げてください。利用者の端末のキャッシュが更新されます。

## 注意
- 結果と間違えた問題の記録は、利用者のブラウザ内にだけ保存されます。
- 問題と解説はAIが資料をもとに作成したものです。公開前に内容を確認してください。
- 講習資料やルールブックの権利関係は、公開範囲を含めてご自身で確認してください。
