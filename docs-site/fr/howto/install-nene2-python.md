# Installer nene2-python en premier

nene2-python est le serveur de parité ; il écoute sur le port **8000**. Clonez-le :

```bash
git clone https://github.com/hideyukiMORI/nene2-python.git
```

Documentation : https://hideyukimori.github.io/nene2-python/

```ts
createNene2Client({ baseUrl: 'http://localhost:8000' });
// Utiliser les chemins /examples/notes (parité OpenAPI avec NENE2 PHP)
await client.health({ strictService: true });
```

Consultez [Smoke test sur un serveur NENE2 réel](live-smoke), qui explique comment utiliser `NENE2_JS_PYTHON_BASE_URL`.
