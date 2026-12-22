# NENE2 实时冒烟

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
```

可选的集成测试会访问真实的 NENE2（或功能对等的）服务器；CI 仅使用 fixture。未设置 URL 环境变量的后端会被自动跳过。
