# Arquitetura: Estrutura de Pastas

**Objetivo:** descrever a organização do repositório e as convenções de nomenclatura.

## Árvore

```text
terrano-backend/
├── AGENTS.md                  # Regras de desenvolvimento (e AGENTS.md por camada)
├── Dockerfile, docker-compose.yaml, mailhog.auth.txt, .dockerignore
├── .env.example, .nvmrc, tsconfig.json, package.json
├── scripts/generate-migration.js
├── uploads/                   # Arquivos enviados (só .gitkeep versionado)
├── tests/                     # Jest + supertest (factories, helpers, integration)
└── src/
    ├── server.ts              # Ponto de entrada e ordem de middlewares
    ├── routes/                # *.routes.ts — createRoute + OpenAPI
    ├── controllers/           # Funções (req, res) -> chama service
    ├── services/              # Regras de negócio, transações, mapeamento p/ DTO
    ├── repositories/          # Acesso a dados (TypeORM)
    ├── dtos/                  # Schemas Zod + tipos + mappers toXxx
    │   └── common/pagination.dto.ts
    ├── errors/                # AppError e derivados, handler de erros de banco
    ├── middlewares/           # auth, permission, validate, upload, global-error
    ├── types/                 # Tipos de e-mail e extensão do Express
    ├── utils/                 # route-builder, jwt, password, cpf, request-context...
    │   └── constants/endpoints.ts   # Todos os caminhos (Endpoints)
    └── infra/
        ├── config/            # data-source, migration-manager, openapi, swagger
        ├── entities/          # *.entity.ts (TypeORM)
        ├── migrations/        # Migrations versionadas
        ├── seeds/             # Seeds executados no boot
        ├── subscribers/       # audit.subscriber.ts
        ├── logger/            # DatabaseLogger / ILogger
        └── DER/               # Diagrama DBML (desatualizado)
```

## Convenções (do `AGENTS.md`)

| Item | Regra |
|------|-------|
| Idioma | Código, comentários e logs em inglês |
| Arquivos | `kebab-case` com sufixo da camada: `product.service.ts`, `product.routes.ts` |
| Classes/interfaces | `PascalCase` |
| Variáveis/funções | `camelCase` |
| Tipagem | Sem `any` |
| Erros | Lançar `AppError` e derivados; sem `try/catch` com `res.status` |
| Controllers/Services/Repositories | Funções exportadas, sem classes |
| DTOs | `XxxSchema` (Zod), tipos `CreateXxxBody`, `UpdateXxxBody`, `XxxQuery`, `XxxResponse`; mappers `toXxxResponse` e `toXxxResponseList` |
| Rotas | `createRoute`; `POST` 201, `GET/PUT/PATCH` 200, `DELETE` 204; restore é `PATCH` |
| Entidades | Estendem `TerranoBaseEntity`; `@JoinColumn({ name: "x_id" })` em snake_case |

> **Atenção:** nem todo código segue essas regras (ver [PROBLEMAS](PROBLEMAS), P-14 e P-16).

## Veja também
- [Arquitetura-Visao-Geral](Arquitetura-Visao-Geral)
- [Guia-Como-Criar-Novo-Modulo](Guia-Como-Criar-Novo-Modulo)
