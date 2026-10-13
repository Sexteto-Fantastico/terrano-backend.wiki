# API: Usuários

**Objetivo:** referência de `/api/users`. Fonte: `src/routes/user.routes.ts`, `user.controller.ts`, `user.service.ts`, `user.dto.ts`. Regras em [Negocio-Usuarios-Perfis-e-Politicas](Negocio-Usuarios-Perfis-e-Politicas).

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| GET | `/api/users/me/permissions` | só autenticação | Permissões do usuário logado |
| POST | `/api/users` | `USER:CREATE` | Cria usuário (`201`) |
| GET | `/api/users` | `USER:READ` | Lista (filtros abaixo) |
| GET | `/api/users/:id` | `USER:READ` | Detalhe |
| GET | `/api/users/:id/logs` | `USER:READ` | Histórico de auditoria |
| PUT | `/api/users/:id` | `USER:UPDATE` | Atualiza dados (sem senha) |
| PUT | `/api/users/:id/password` | `USER:UPDATE` | Troca a senha |
| DELETE | `/api/users/:id` | `USER:DELETE` | Soft delete |
| PATCH | `/api/users/:id/restore` | `USER:UPDATE` | Restaura |
| PATCH | `/api/users/:id/avatar` | só autenticação | Upload da foto (`multipart`, campo `avatar`) |

> **Atenção:** `PATCH /:id/avatar` não declara `permissions` em `user.routes.ts`; qualquer usuário autenticado pode enviar a foto de qualquer `:id` (P-28).

Filtros de `GET /api/users`: `name`, `cpf`, `departmentId`, `roleId`, `activeOnly`, paginação e ordenação ([API-Convencoes](API-Convencoes)).

## POST /api/users

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `name` | string | sim | não vazio |
| `email` | string | sim | e-mail válido, único |
| `username` | string | sim | único |
| `password` | string | sim | mínimo 1 |
| `roleId` | int | sim | role existente |
| `departmentId` | int | sim | departamento existente |
| `phone`, `cpf` | string | não | CPF validado |
| `requiresPasswordReset` | bool | não | padrão `false` |
| `updatedBy` | int | não | |

```json
{ "name": "Fulano", "email": "fulano@exemplo.com", "username": "fulano", "password": "senha-ficticia", "roleId": 2, "departmentId": 1 }
```

Respostas: `201` usuário; `400` (CPF inválido/validação); `404` role ou departamento; `409` username/e-mail já existente.

## Resposta de usuário

```json
{ "id": 7, "name": "Fulano", "email": "fulano@exemplo.com", "username": "fulano",
  "role": { "id": 2, "name": "MANAGER" }, "department": { "id": 1, "name": "Compras" }, "isActive": true }
```

(`password` nunca é retornado; campos exatos em `UserResponseSchema`.)

## Outras regras

- `PUT /:id` aceita `name`, `phone`, `cpf` (nulo remove), `email`, `username`, `roleId`, `departmentId`, `updatedBy`.
- `PUT /:id/password`: define nova senha e limpa `requires_password_reset`.
- Avatar: salvo em `/uploads/profiles/<hash>.<ext>`; tipos `image/jpeg`, `image/pjpeg`, `image/png`, `image/webp`; máx. 5 MB. Tipo inválido gera erro genérico (não é `AppError`).

## Veja também
- [API-Perfis-e-Politicas](API-Perfis-e-Politicas)
- [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes)
