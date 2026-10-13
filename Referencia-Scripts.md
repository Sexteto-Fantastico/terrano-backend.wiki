# Referência: Scripts

**Objetivo:** documentar os scripts do `package.json` e do diretório `scripts/`.

| Script | Comando | Descrição |
|--------|---------|-----------|
| `dev` | `tsx watch src/server.ts` | Servidor com reload |
| `build` | `tsc` | Compila para `dist/` (entrada: `dist/src/server.js`) |
| `start` | `node dist/src/server.js` | Executa a build |
| `typeorm` | `typeorm-ts-node-commonjs` | CLI do TypeORM |
| `migration:generate` | `node scripts/generate-migration.js` | Gera migration a partir das entidades. Uso: `npm run migration:generate -- NomeDaMigration` |
| `migration:run` | `typeorm migration:run -d src/infra/config/data-source.ts` | Executa migrations pendentes |
| `migration:revert` | `typeorm migration:revert -d ...` | Reverte a última migration |
| `schema:sync` | `typeorm schema:sync -d ...` | Sincroniza o schema direto das entidades |
| `migration:manager` | `tsx src/infra/config/migration-manager.ts` | Importa o módulo de migrations/seeds (a função `migrateDatabase()` só é chamada por `server.ts`) |
| `db:create` | `tsx src/infra/config/ensure-database.ts` | **Quebrado:** o arquivo não existe |
| `test` / `test:watch` / `test:cov` | `jest ...` | Testes (ver [Guia-Testes](Guia-Testes)) |

> **Atenção:** `schema:sync` altera o schema sem migration. Evite fora de ambiente descartável. Com `synchronize: false` no `data-source.ts`, a fonte de verdade são as migrations.

`scripts/generate-migration.js` executa:

```js
// scripts/generate-migration.js
execSync(
  `npx typeorm-ts-node-commonjs migration:generate -d src/infra/config/data-source.ts src/infra/migrations/${name}`,
  { stdio: 'inherit' }
);
```

## Veja também
- [Banco-de-Dados-Migrations-e-Seeds](Banco-de-Dados-Migrations-e-Seeds)
- [PROBLEMAS](PROBLEMAS)
