# createNene2Client API

`createNene2Client(config)` → `Nene2Client`。

系统：`frameworkSmoke`、`health({ allowDegraded?, strictService? })`、`machineHealth`、`ping`、`smoke`。

示例端点的方法：notes / tags 的 CRUD，以及需要 Bearer JWT 的 `getProtected`。调用失败时，所有方法都会抛出 `Nene2ClientError`。
