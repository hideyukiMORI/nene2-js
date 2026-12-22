# createNene2Client API

`createNene2Client(config)` → `Nene2Client`。

## システム

`frameworkSmoke`, `health({ allowDegraded?, strictService? })`, `machineHealth`, `ping`, `smoke`

## 例: notes / tags

`listNotes`, `getNote`, `createNote`, `updateNote`, `deleteNote` — tags のメソッドも `/examples/tags` 配下で同じ形式です。

## 保護ルート

`getProtected()` — Bearer JWT 必須。

すべてのメソッドはエクスポートされた型ガードで JSON レスポンスボディを検証し、失敗時は `Nene2ClientError` を throw します。
