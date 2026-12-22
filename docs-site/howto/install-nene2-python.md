# Install nene2-python first

nene2-python is the parity server and runs on port **8000**. Clone it:

```bash
git clone https://github.com/hideyukiMORI/nene2-python.git
```

Docs: https://hideyukimori.github.io/nene2-python/

```ts
createNene2Client({ baseUrl: 'http://localhost:8000' });
// Use /examples/notes paths (OpenAPI parity with NENE2 PHP)
await client.health({ strictService: true });
```

See [Live smoke](live-smoke) for how to use `NENE2_JS_PYTHON_BASE_URL`.
