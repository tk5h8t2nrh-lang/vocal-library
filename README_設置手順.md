# Vocal Library Web App（ホーム画面追加用）

このフォルダは、現在のVocal Library V6をホーム画面から起動できるWebアプリ形式にしたものです。

## GitHub Pagesで公開する手順（無料）

1. GitHubにサインインし、新しい **Public repository** を作成します。
   例：`vocal-library`（README追加などは任意）
2. このフォルダ内のファイル・フォルダをすべてリポジトリの一番上にアップロードします。
   `index.html` がリポジトリ直下にある状態にしてください。
3. リポジトリの **Settings → Pages** を開きます。
4. **Build and deployment** の **Deploy from a branch** を選びます。
5. Branchを `main`、Folderを `/(root)` にして **Save**。
6. 数分待つと `https://ユーザー名.github.io/vocal-library/` のようなURLで開けます。

## iPadのホーム画面に追加

1. iPadのSafariで上記URLを開く（Chrome等ではなくSafariを使用）。
2. 共有ボタンをタップ。
3. **ホーム画面に追加** を選択。
4. 追加画面で **Webアプリとして開く** が表示されたらオンにして追加。

## 大事な注意

- 曲データはブラウザのlocalStorageに保存されます。GitHubには曲データはアップロードされません。
- 同じURL・同じブラウザの保存領域で使い続けてください。URLを変えたりSafariのWebサイトデータを消すと、登録データを引き継げない場合があります。
- この版はオフライン起動用のキャッシュを含みますが、初回アクセスと初回起動時はインターネット接続が必要です。
- 現状、曲データのエクスポート／インポートやiCloud同期はありません。大切な曲データを入れる前に、まず少数のテスト登録で動作確認してください。
- GitHub PagesはURLを知っている人がページを開ける公開ホスティングです。アプリのHTMLには個人情報を入れないでください。曲データ自体はGitHub Pagesには送信されません。
