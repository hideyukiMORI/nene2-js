# Smoke test sur un serveur NENE2 réel

Ces tests d'intégration facultatifs interrogent l'URL de base d'un vrai serveur NENE2 (ou d'un serveur de parité). La CI utilise uniquement des fixtures.

## Environnement

```bash
cp .env.example .env
export NENE2_JS_API_BASE_URL=http://localhost:8080
# facultatif : clé machine + JWT pour les routes protégées :
# export NENE2_MACHINE_API_KEY=...
# export NENE2_LOCAL_JWT_SECRET=...
```

## Matrice multi-backend

Même client, origines différentes (ADR 0003) :

```bash
export NENE2_JS_API_BASE_URL=http://localhost:8080
export NENE2_JS_PYTHON_BASE_URL=http://localhost:8000
# export NENE2_JS_NODE_BASE_URL=http://localhost:3000

npm test -- tests/client/live-smoke-matrix.test.ts
```

Les backends dont l'URL n'est pas définie sont automatiquement ignorés.

## Ports d'évacuation des essais sur le terrain

La configuration Compose d'évacuation (« evac »), utilisée lorsque le port par défaut est occupé, écoute souvent sur le port **18080** :

```bash
export NENE2_JS_API_BASE_URL=http://localhost:18080
npm run test:ft-marathon   # inclut le sous-ensemble evac en direct si l'env est défini
```

## Dépannage

| Symptôme                                       | Cause probable                                                          |
| ---------------------------------------------- | ----------------------------------------------------------------------- |
| Le corps ne correspond pas à la forme attendue | Mauvais serveur à l'adresse `baseUrl`                                   |
| Indication HTML dans l'erreur                  | Reverse proxy ou SPA sur ce port                                        |
| 401 sur `getProtected`                         | Jeton Bearer manquant ou invalide, ou mauvais secret JWT sur le serveur |
