# API: Perfis (Roles) e Políticas

**Objetivo:** referência de `/api/roles` e `/api/policies`. Fonte: `role.routes.ts`, `policy.routes.ts`, `role.dto.ts`. Todas as rotas usam o recurso `USER` como permissão.

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| POST | `/api/roles` | `USER:CREATE` | Cria role (`201`) |
| GET | `/api/roles` | `USER:READ` | Lista |
| GET | `/api/roles/:id` | `USER:READ` | Detalhe com policies |
| PUT | `/api/roles/:id` | `USER:UPDATE` | Atualiza nome e descrição |
| DELETE | `/api/roles/:id` | `USER:DELETE` | Soft delete (`204`) |
| PATCH | `/api/roles/:id/restore` | `USER:UPDATE` | Restaura (`400 Role is not deleted.`) |
| PUT | `/api/roles/:id/policies` | `USER:UPDATE` | Substitui as policies da role |
| GET | `/api/policies` | `USER:READ` | Lista as policies existentes |

## POST /api/roles

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `name` | string | sim | não vazio, único (`409 Role name already exists.`) |
| `description` | string | não | |
| `policyIds` | int[] | não | mínimo 1 se informado; `404 One or more policies not found.` |

```json
{ "name": "AUDITOR", "description": "Somente leitura", "policyIds": [2, 6, 10] }
```

## PUT /api/roles/:id/policies

Corpo `{ "policyIds": [1, 2, 3] }` (mínimo 1). **Substitui** todas as policies da role. Respostas: `200` role atualizada; `404` role ou policy inexistente.

## Veja também
- [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes)
- [API-Usuarios](API-Usuarios)
