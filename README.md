# ATENA

公開一次資料の収集基盤。GitHubはコードと一時成果物、Google Driveは原典保管庫。

## 運用

1. Actions > NIST bulk archive > Run workflow を実行（ワークフロー変更時にも実行）。
2. NIST公式のPDFを取得し、取得元URL・サイズ・SHA-256・取得結果を download-report.json に記録する。全件成功しなくても取得済み資料と報告をartifactに保存する。
3. ChatGPTの既存GitHub連携でartifactを取得・展開し、Google Drive連携で ATENA-ARCHIVE/NIST に個別PDFを保存する。rclone認証は不要。
4. 保存済み資料のハッシュを照合し、重複・異版は上書きしない。研究用旧版は区別する。
5. DriveフォルダをATENAプロジェクトのソースに登録する（ユーザー操作）。

## 初期安全設計

- 公開資料のみ。私有・有償資料、認証情報、DriveフォルダIDはコミットしない。
- 取得する版は固定指定。最新版の個別確認は別途行う。
- 収集からDrive転送までの定期自動化は未実装。
- rcloneを利用した初期疎通ワークフローはオプションとして残すが、新規OAuth設定は通常不要。
- GitHub Actionsは公開リポジトリなので、私有資料は一時成果物にも含めない。
