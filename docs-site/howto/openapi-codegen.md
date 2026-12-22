# OpenAPI sync & codegen

Contributors pin the NENE2 OpenAPI document in this repo and regenerate TypeScript types and schema guards.

## Sibling layout

```text
../NENE2/docs/openapi/openapi.yaml   # contract source
../nene2-js/contracts/openapi.yaml   # pinned copy for CI
```

## Commands

```bash
npm run contracts:sync   # refresh pin + contracts/openapi.yaml
npm run codegen          # src/generated/openapi.ts (types)
npm run codegen:check    # types drift gate (in npm run check)
npm run codegen:guards   # src/generated/guards.ts (validators)
npm run codegen:guards:check
```

## Workflow on NENE2 bump

1. NENE2 merges an OpenAPI change and tags a release.
2. Open an Issue in **nene2-js** to track the sync.
3. Run `contracts:sync` → `codegen` → `codegen:guards` → `npm run check`.
4. In the PR, update the guards and types if the public client surface changed.

Codegen produces **types** (`codegen`, ADR 0006) and **guards** (`codegen:guards`, ADR 0007). `createNene2Client` and `src/problem/guards.ts` stay hand-maintained.

## Pin file

`contracts/nene2-openapi-pin.json` records the git ref, the OpenAPI info version, and the SHA-256 hash of the YAML file. `syncedFrom` must stay a relative path to the sibling repository, not an absolute path on your machine.
