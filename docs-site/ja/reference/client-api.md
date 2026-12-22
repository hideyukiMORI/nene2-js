# createNene2Client API

`createNene2Client(config)` → `Nene2Client`。

## システム

`frameworkSmoke`, `health({ allowDegraded?, strictService? })`, `machineHealth`, `ping`, `smoke`

## 例: notes / tags

`listNotes`, `getNote`, `createNote`, `updateNote`, `deleteNote` — tags も同様。

## 保護ルート

`getProtected()` — Bearer JWT 必須。

すべてのメソッドはエクスポートされた型ガードで JSON ボディを検証し、失敗時は `Nene2ClientError` を throw します。
