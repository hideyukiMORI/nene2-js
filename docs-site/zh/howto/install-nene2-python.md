# 先安装 nene2-python

nene2-python 是与 NENE2 功能对等的服务器，运行在端口 **8000** 上。克隆仓库：

```bash
git clone https://github.com/hideyukiMORI/nene2-python.git
```

文档：https://hideyukimori.github.io/nene2-python/

```ts
createNene2Client({ baseUrl: 'http://localhost:8000' });
// 使用 /examples/notes 路径（与 NENE2 PHP 版的 OpenAPI 契约一致）
await client.health({ strictService: true });
```

`NENE2_JS_PYTHON_BASE_URL` 的用法请参阅 [NENE2 真实服务器冒烟测试](live-smoke)。
