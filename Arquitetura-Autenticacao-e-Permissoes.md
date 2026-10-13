# Arquitetura: Autenticação e Permissões

**Objetivo:** explicar login, JWT, redefinição de senha e o modelo de permissões.

## Visão geral

- Autenticação por **JWT** (`jsonwebtoken`), enviado em `Authorization: Bearer <token>`.
- Payload: `{ sub: <userId> }`, expiração fixa `1d` (`src/utils/jwt.util.ts`). Não há refresh token nem logout no servidor.
- Senhas com **bcrypt** (10 rounds, síncrono) — `src/utils/password.util.ts`.
- Autorização por **policies** `resource:action` ligadas à **role** do usuário.
- O JWT não carrega role nem permissões: `requirePermission` consulta o banco a cada requisição.

## Login

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as POST /api/auth/login
    participant DB as SQLite
    C->>API: { email, password }
    API->>DB: getUserByEmail (inclui excluídos)
    alt usuário inexistente ou excluído
        API-->>C: 401 Invalid credentials.
    else senha incorreta (bcrypt)
        API-->>C: 401 Invalid credentials.
    else ok
        API-->>C: 200 { token, expiresAt, mustResetPassword }
    end
```

`mustResetPassword` vem de `requires_password_reset` do usuário; o front-end deve levar o usuário a `POST /api/auth/define-password`.

## Redefinição de senha

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as API
    participant DB as SQLite
    participant M as SMTP
    C->>API: POST /api/auth/forgot-password { email }
    API->>DB: gera token (32 bytes hex) + validade de 1h
    API->>M: e-mail com link FRONTEND_URL/defina-sua-senha?token=...
    API-->>C: 200 (sempre, mesmo se o e-mail não existir)
    C->>API: POST /api/auth/reset-password { token, password }
    API->>DB: busca por token e valida expiração
    API->>DB: grava hash, zera token e requires_password_reset
    API-->>C: 200
```

O token de reset é guardado em texto na coluna `password_reset_token`.

## Modelo de permissões

```mermaid
erDiagram
    USER }o--|| ROLE : "role_id"
    ROLE }o--o{ POLICY : "role_policies"
```

Uma `Policy` tem `name` único (ex.: `PRODUCT_READ`), `resource`, `action` (`CREATE`, `READ`, `UPDATE`, `DELETE`) e `module`. A rota declara `permissions: { resource, action }` e `requirePermission` compara com as policies da role.

Módulos e recursos semeados (`src/infra/seeds/policy.seed.ts`):

| Módulo | Recursos |
|--------|----------|
| `REGISTERS` | `PRODUCT`, `PRODUCT_BRAND`, `PRODUCT_CATEGORY`, `STOCK_LOCATION`, `SUPPLIER`, `DEPARTMENT`, `MEASUREMENT_UNIT` |
| `REQUESTS` | `MATERIAL_REQUESTER`, `MATERIAL_REQUESTS_MANAGEMENT` |
| `TRANSACTIONS` | `PURCHASE`, `MOVEMENT_ENTRY`, `MOVEMENT_EXIT` |
| `REPORTS` | `DASHBOARD`, `STOCK_POSITION`, `PRODUCT_TRACE` |
| `ACCESS_CONTROL` | `USER` (também usada para roles e policies) |
| `NOTIFICATIONS` | `ALERT` |
| `LOGS` | `TABLE_LOGS` |

Todas as ações de cada recurso existem (`CREATE/READ/UPDATE/DELETE`), exceto os recursos de `REPORTS` e `LOGS`, que só têm `READ`. `restore` usa a ação `UPDATE`; `/:id/logs` usa `READ` do próprio recurso (não `TABLE_LOGS_READ`).

### Roles iniciais

O seed de roles (`role.seed.ts`) cria `ADMIN`, `MANAGER`, `WAREHOUSE`, `PURCHASING` e `EMPLOYEE` (só `ADMIN` recebe policies automaticamente) e `role-policy.seed.ts` atribui **todas** as policies à role `ADMIN`. As demais roles são gerenciadas por `/api/roles` e `PUT /api/roles/:id/policies`.

### Rotas sem checagem de permissão

Somente autenticação: `GET /api/auth/me`, `POST /api/auth/define-password`, `GET /api/users/me/permissions`, `POST /api/movements/entry`, `POST /api/movements/exit`, `GET /api/product-tracking` (ver [PROBLEMAS](PROBLEMAS), P-02 e P-07). Públicas: `login`, `forgot-password`, `reset-password`, `/api-docs*`, `/uploads/*`.

## Veja também
- [API-Autenticacao](API-Autenticacao)
- [API-Perfis-e-Politicas](API-Perfis-e-Politicas)
- [Seguranca](Seguranca)
