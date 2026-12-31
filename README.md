# わくわく分数ラボ｜GitHub Pages 初回公開版

公開版の基準：2026年12月31日時点の STEP 12-08 Rev.07（箱庭型への再設計前の動作版）。
今回はGitHubへの初回公開用に、HTMLに埋め込まれていた133枚の画像を同一バイト列のまま外部ファイルに分離した版です。学習・結晶・生き物・アイテム・セーブ・サウンドのプログラムと画面の仕様、画面に表示するバージョン、保存キーは変更していません。

B-01の箱庭背景とB-02の新アイテム60点はまだアプリ本体への組み込み前であり、この初回公開版には含まれません。公開後に箱庭版へ更新できます。

## GitHub Pagesで初回公開する方法

1. ZIPを解凍します。
2. GitHubで新規リポジトリを作成します（例：wakuwaku-bunsu-lab）。GitHub Freeの場合はPublicを選びます。READMEを自動作成する必要はありません。
3. リポジトリのUpload files画面を開きます。Windowsのエクスプローラーなどから、次の2回に分けてファイルとフォルダーをドラッグ＆ドロップします。ZIP自体やZIPの外側のフォルダーではなく、中身をリポジトリのルート（最上位）にアップロードしてください。
   - 1回目：index.html、README.md、.nojekyll（表示できる場合）、assets-crystal、assets-creature、assets-room
   - 2回目：assets-item
   - GitHubのブラウザアップロードは1回100ファイルまで。各回Commit changesします。
4. リポジトリでSettings → Pagesを開きます。SourceはDeploy from a branch、Branchはmain、フォルダーは/(root)を選択し保存します。
5. デプロイが完了したら、Settings → Pagesに表示される公開URLを開きます。公開URLの例：https://<GitHubユーザー名>.github.io/wakuwaku-bunsu-lab/
6. タイトル、学習、結晶保管庫、研究所、図鑑、交換所を確認してください。

GitHub Pages公式手順：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
アップロード公式手順：https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository

## 公開・学習記録について
- GitHub Pagesは静的な公開サイトです。児童の氏名・個別記録などの個人情報はリポジトリへアップロードしないでください。
- 学習記録・結晶・生き物・設定は従来どおりブラウザのlocalStorage内に保存されます。別端末・別ブラウザへの自動同期はありません。従来のローカルHTMLと新しい公開URLでは保存領域が分かれるため、既存の学習記録は自動移行されません。
- 画面の丸文字フォントは従来どおりGoogle Fontsから読み込み、オフライン時などは端末標準の代替フォントになります。
- iPhone/iPadで使う際はSafariから公開URLへアクセスします。ホーム画面に追加する場合はSafariの共有メニューから操作できます（専用アイコンなどは本版で新規実装していません）。
- 次回以降は今回の公開ファイルを基準に差分のみ更新可能です。
