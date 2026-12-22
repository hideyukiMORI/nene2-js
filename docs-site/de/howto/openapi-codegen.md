# OpenAPI-Sync & Codegen

Mitwirkende pinnen das NENE2-OpenAPI-Dokument in diesem Repo und regenerieren TypeScript-**Typen** sowie **Schema-Guards**.

## Verzeichnislayout

```text
../NENE2/docs/openapi/openapi.yaml   # Vertragsquelle
../nene2-js/contracts/openapi.yaml   # gepinnte Kopie für CI
```

## Befehle

```bash
npm run contracts:sync      # Pin + contracts/openapi.yaml
npm run codegen             # src/generated/openapi.ts (Typen)
npm run codegen:check       # Typ-Drift-Gate (in npm run check)
npm run codegen:guards      # src/generated/guards.ts (Validators)
npm run codegen:guards:check
```

## Ablauf bei einem NENE2-Update

1. NENE2 mergt eine OpenAPI-Änderung und taggt ein Release
2. Ein Issue in **nene2-js** eröffnen, um die Synchronisierung nachzuverfolgen
3. `contracts:sync` → `codegen` → `codegen:guards` → `npm run check` ausführen
4. Im PR Typen und Guards aktualisieren, falls sich die öffentliche Client-Schnittstelle geändert hat

Codegen erzeugt **Typen** (`codegen`, ADR 0006) und **Guards** (`codegen:guards`, ADR 0007). `createNene2Client` und `src/problem/guards.ts` werden weiterhin von Hand gepflegt.

## Pin-Datei

`contracts/nene2-openapi-pin.json` speichert die Git-Ref, die OpenAPI-Info-Version und den SHA-256-Hash der YAML-Datei. `syncedFrom` muss ein relativer Pfad zum benachbarten Repository bleiben, kein absoluter Pfad auf Ihrem Rechner.
