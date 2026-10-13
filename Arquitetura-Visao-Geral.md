# Arquitetura: Visão Geral

**Objetivo:** explicar como a aplicação é organizada, como uma requisição percorre as camadas e como o servidor inicializa.

## Paradigma híbrido

Definido no `AGENTS.md` do repositório:

- **Controllers, Services e Repositories:** funções assíncronas exportadas (Module Pattern), sem classes.
- **Entidades, Loggers e infraestrutura:** classes (TypeORM, decorators).
- **DTOs:** schemas Zod com tipos inferidos (`z.infer`).

```mermaid
flowchart LR
    Client[Cliente / Front-end] --> Routes
    subgraph Express
        Routes["routes/ (createRoute)"] --> MW["auth + permissão + validação Zod"]
        MW --> Controller["controllers/"]
        Controller --> Service["services/"]
        Service --> Repository["repositories/"]
        Repository --> Entity["infra/entities (TypeORM)"]
    end
    Entity --> DB[(SQLite)]
    Service --> SMTP[[SMTP / MailHog]]
    Routes -. registra .-> OpenAPI["OpenAPI /api-docs"]
```

Regra: nenhuma camada pula a seguinte (controller não chama repository). Na prática há exceções: services que acessam `AppDataSource`/`manager` diretamente em transações (`movement.service.ts`, `purchase.service.ts`) e services que chamam outros services (ver [PROBLEMAS](PROBLEMAS)).

## `createRoute`: rota + OpenAPI + middlewares

Toda rota é definida por `createRoute` (`src/utils/route-builder.ts`), que ao mesmo tempo registra a rota no Express e o caminho no OpenAPI (`registry.registerPath`). Ordem dos handlers montados:

1. `middlewares` da rota (ex.: `authMiddleware`, `uploadAvatar.single("avatar")`)
2. `requirePermission(resource, action)` se `permissions` estiver definido
3. `validateRequest(z.object({ params, query, body }))` se `request` estiver definido
4. o controller, envolvido em `asyncHandler`

```ts
// src/utils/route-builder.ts (reduzido)
if (middlewares.length > 0) handlers.push(...middlewares);
if (config.permissions) handlers.push(requirePermission(config.permissions.resource, config.permissions.action));
if (Object.keys(schemaParts).length > 0) handlers.push(validateRequest(z.object(schemaParts)));
handlers.push(asyncHandler(handler));
router[method](path, ...handlers);
```

> **Atenção:** as permissões são checadas **antes** da validação do payload: um usuário sem permissão recebe `403` mesmo com body inválido.

## Fluxo de uma requisição

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as server.ts
    participant A as authMiddleware
    participant P as requirePermission
    participant V as validateRequest
    participant K as Controller
    participant SV as Service
    participant R as Repository
    participant E as globalErrorMiddleware
    C->>S: GET /api/products (Bearer JWT)
    S->>A: valida JWT
    A->>P: req.user = {id}
    P->>R: getUserWithPermissions(id)
    P->>V: tem PRODUCT:READ
    V->>K: query validada (Zod)
    K->>SV: getAllProducts(query)
    SV->>R: consulta
    R-->>SV: entidades + total
    SV-->>K: DTOs
    K-->>C: 200 + X-Total-Count
    Note over A,E: Qualquer erro lançado vai para globalErrorMiddleware
```

## Inicialização (`src/server.ts`)

Ordem real:

1. `reflect-metadata` e `dotenv/config`
2. `cors({ origin: FRONTEND_URL, credentials: true, exposedHeaders: [...] })`
3. `express.json()`
4. `express.static` em `/uploads` (público)
5. `setupSwagger(app)` → `/api-docs` e `/api-docs.json` (públicos)
6. `requestContextMiddleware` (cria o `AsyncLocalStorage`)
7. `/api/auth` (login, forgot/reset públicos; `me` e `define-password` com `authMiddleware` na rota)
8. `app.use(authMiddleware)` — **tudo abaixo exige Bearer token**
9. Demais routers de `/api/*`
10. `globalErrorMiddleware`
11. `migrateDatabase()` e só então `app.listen(PORT)`; em falha, `process.exit(1)`

> **Atenção:** `requestContextMiddleware` roda **antes** de `authMiddleware`, então `req.user` ainda não existe quando o contexto é criado. O `userId` lido pelo `AuditSubscriber` fica `undefined` (ver [PROBLEMAS](PROBLEMAS), P-24 e [Arquitetura-Auditoria-e-Logs](Arquitetura-Auditoria-e-Logs)).

## Veja também
- [Arquitetura-Estrutura-de-Pastas](Arquitetura-Estrutura-de-Pastas)
- [Arquitetura-Middlewares-e-Tratamento-de-Erros](Arquitetura-Middlewares-e-Tratamento-de-Erros)
- [Guia-Como-Criar-Novo-Endpoint](Guia-Como-Criar-Novo-Endpoint)
