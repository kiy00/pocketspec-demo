# 認証について

PocketSpec は GitHub App による OAuth Device Flow を採用しています。取得したアクセストークンは端末の Keychain にのみ保存され、外部サーバーへ送信されません。

開発・フォールバック用途として、Fine-grained Personal Access Token での利用にも対応しています（権限は Contents / Metadata の Read-only に限定してください）。
