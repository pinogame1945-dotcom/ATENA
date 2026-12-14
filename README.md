# ATENA

公開一次資料の収集基盤。GitHubはコードと一時成果物、Google Driveは原典保管庫。

## 初回疎通

1. rcloneをブラウザーが使える端末に導入し、`rclone config`を実行。
2. 新規remote名は `atena`、種類は Google Drive、OAuth scope は `drive.file`（アプリが作成・許可されたファイルへのアクセス）。サービスアカウントは使わず、ブラウザーで本人認証する。
3. `rclone config show atena`で表示する設定を、GitHub ActionsのリポジトリSecret `RCLONE_CONFIG` に直接登録する。認証情報をチャット・コミット・ログに掲載しない。
4. Actions > NIST archive - smoke test > Run workflow > upload_to_drive を有効にして実行する。
5. rcloneが Google Drive の `ATENA-ARCHIVE/NIST` を作成し、CSF 2.0 PDFとSHA-256ファイルをコピー・照合する。先に異なるOAuthアプリで同名フォルダを作るとdrive.fileから見えないことがある。
6. DriveのフォルダをATENAプロジェクトのソースとして登録する（手動）。

## 初期安全設計

- 公開資料のみ。私有・有償資料、認証情報、DriveフォルダIDはコミットしない。
- 手動実行かつmainの場合のみDriveへの書き込みを許可。
- copy + immutable。削除、同期、既存原典の上書きは行わない。
- 初回は1件で疎通。43件の一括収集、版管理、定期実行は疎通後に追加する。
- GitHub Actionsは公開リポジトリなので、私有資料は一時成果物にも含めない。

公式手順: https://rclone.org/drive/ / https://rclone.org/remote_setup/
