# Build e Deploy

**Objetivo:** descrever build, container e o que se sabe sobre deploy. Não há pipeline de CI/CD no repositório.

## Build

```bash
npm run build     # tsc -> dist/ (rootDir ".", entrada dist/src/server.js)
npm start         # node dist/src/server.js
```

O `tsconfig.json` compila `src/**` e `tests/**`.

## Docker

`Dockerfile` em dois estágios (`node:24.13.1-alpine3.22`):

1. **build:** instala `python3 make g++`, `npm ci`, `npm run build`, `npm prune --omit=dev`.
2. **production:** copia `node_modules`, `dist` e `package*.json`; define `NODE_ENV=production` e `NODE_OPTIONS="--max-old-space-size=256 --no-warnings"`; cria `/app/data`; executa como usuário `node`; expõe `3000`; `CMD ["node", "dist/src/server.js"]`.

`docker-compose.yaml`: serviço `terrano-api` (porta 3000, volume nomeado `terrano-data` → `/app/data`, `restart: unless-stopped`) e `mailhog`; rede `terrano-network`.

> **Atenção:** o compose versionado contém segredos em texto (P-01). O banco SQLite e os uploads vivem no volume; **não há rotina de backup** no repositório.

## Migrations no deploy

Rodam automaticamente a cada start (`migrateDatabase()`), seguidas dos seeds (P-04). Não há passo separado nem estratégia de rollback; para reverter, use `npm run migration:revert` com acesso ao banco.

## Ambientes e processo de release

Não há definição de ambientes (dev/homologação/produção), pipeline, versionamento de release ou tags no repositório. A versão no `package.json` é `1.0.0`. Ver [PENDENCIAS](PENDENCIAS).

## Execução

Processo único Node (sem PM2/cluster). SQLite permite uma instância de escrita; **não escale horizontalmente** sem trocar o banco.

## Veja também
- [Comecando-Instalacao-e-Execucao](Comecando-Instalacao-e-Execucao)
- [Referencia-Variaveis-de-Ambiente](Referencia-Variaveis-de-Ambiente)
