# Começando: Instalação e Execução

**Objetivo:** colocar o backend para rodar localmente, com ou sem Docker.

## Pré-requisitos

| Item | Versão | Origem |
|------|--------|--------|
| Node.js | `24.13.1` (>= 24.13.1) | `.nvmrc`, `package.json` (`engines`) |
| npm | o que acompanha o Node | `package-lock.json` |
| Compilador C/C++ e Python | só se o `sqlite3`/`bcrypt` precisarem compilar | `Dockerfile` instala `python3 make g++` |
| Docker (opcional) | qualquer recente | `Dockerfile`, `docker-compose.yaml` |

## Instalação local

```bash
nvm use            # lê o .nvmrc
npm ci
cp .env.example .env
```

Edite o `.env` (veja [Referencia-Variaveis-de-Ambiente](Referencia-Variaveis-de-Ambiente)). O único valor **obrigatório** para subir é `JWT_SECRET`: `src/utils/jwt.util.ts` lança erro na importação se estiver vazio.

```bash
npm run dev        # tsx watch src/server.ts
```

Na inicialização, `migrateDatabase()` (`src/infra/config/migration-manager.ts`) conecta ao SQLite (`database.sqlite` por padrão), executa as migrations e depois **todos os seeds**. A aplicação só começa a escutar depois disso.

> **Atenção:** os seeds incluem o usuário `admin@terrano.com` e dados de demonstração. A senha vem do seed (`src/infra/seeds/admin.seed.ts`); troque-a em qualquer ambiente compartilhado. Veja [PROBLEMAS](PROBLEMAS) (P-04).

Ao subir:

- API: `http://localhost:3000` (porta de `PORT`)
- Swagger UI: `http://localhost:3000/api-docs`
- Spec JSON: `http://localhost:3000/api-docs.json`

## Primeiro acesso

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@terrano.com","password":"<senha do seed>"}'
```

A resposta traz `token`; use-o como `Authorization: Bearer <token>`. Detalhes em [API-Autenticacao](API-Autenticacao).

## Docker

```bash
docker compose up --build
```

O `docker-compose.yaml` sobe `terrano-api` (porta 3000, volume `terrano-data` em `/app/data`) e `mailhog` (SMTP 1025, UI em `http://localhost:8025`). O banco fica em `DB_PATH=/app/data/database.sqlite` e os uploads em `UPLOAD_DIR=/app/data/uploads`.

> **Atenção:** o compose versionado contém valores literais de segredo. Use as suas próprias variáveis e não reaproveite esses valores (ver [PROBLEMAS](PROBLEMAS), P-01).

## Testes

```bash
npm test
```

Veja [Guia-Testes](Guia-Testes) para as pendências de configuração.

## Veja também
- [Referencia-Scripts](Referencia-Scripts)
- [Build-e-Deploy](Build-e-Deploy)
- [Solucao-de-Problemas](Solucao-de-Problemas)
