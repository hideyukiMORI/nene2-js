# Synchronisation OpenAPI et codegen

Les contributeurs épinglent le document OpenAPI de NENE2 dans ce dépôt, puis régénèrent les **types** TypeScript et les **guards** de schéma.

## Arborescence

```text
../NENE2/docs/openapi/openapi.yaml   # source du contrat
../nene2-js/contracts/openapi.yaml   # copie épinglée pour la CI
```

## Commandes

```bash
npm run contracts:sync      # pin + contracts/openapi.yaml
npm run codegen             # src/generated/openapi.ts (types)
npm run codegen:check       # gate drift types (dans npm run check)
npm run codegen:guards      # src/generated/guards.ts (validateurs)
npm run codegen:guards:check
```

## Procédure lors d'une montée de version de NENE2

1. NENE2 fusionne une modification OpenAPI et tague une release
2. Ouvrir une Issue dans **nene2-js** pour suivre la synchronisation
3. Exécuter `contracts:sync` → `codegen` → `codegen:guards` → `npm run check`
4. Dans la PR, mettre à jour les types et les guards si l'interface publique du client a changé

Le codegen produit les **types** (`codegen`, ADR 0006) et les **guards** (`codegen:guards`, ADR 0007). `createNene2Client` et `src/problem/guards.ts` restent maintenus à la main.

## Fichier d'épinglage

`contracts/nene2-openapi-pin.json` enregistre la référence git, la version déclarée dans la section info d'OpenAPI et le SHA-256 du YAML. `syncedFrom` doit rester un chemin relatif vers le dépôt voisin, et non un chemin absolu propre à votre machine.
