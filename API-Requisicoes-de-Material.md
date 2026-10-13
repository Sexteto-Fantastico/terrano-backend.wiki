# API: Requisições de Material

**Objetivo:** referência de `/api/stock-requisitions`. Fonte: `stock-requisition.routes.ts`, `stock-requisition.controller.ts`, `stock-requisition.service.ts`, `stock-requisition.dto.ts`. Regras em [Negocio-Requisicoes-de-Material](Negocio-Requisicoes-de-Material).

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| POST | `/api/stock-requisitions` | `MATERIAL_REQUESTER:CREATE` | Cria (`201`, status `PENDING`) |
| GET | `/api/stock-requisitions` | `MATERIAL_REQUESTER:READ` | Lista (`X-Total-Count`) |
| GET | `/api/stock-requisitions/:id` | `MATERIAL_REQUESTER:READ` | Detalhe |
| PUT | `/api/stock-requisitions/:id` | `MATERIAL_REQUESTER:UPDATE` | Edita (só `PENDING`) |
| PATCH | `/api/stock-requisitions/:id/status` | `MATERIAL_REQUESTS_MANAGEMENT:UPDATE` | Altera status |
| DELETE | `/api/stock-requisitions/:id` | `MATERIAL_REQUESTER:DELETE` | Cancela (soft delete, `204`) |
| POST | `/api/stock-requisitions/:id/restore` | `MATERIAL_REQUESTER:UPDATE` | Restaura |

## POST /api/stock-requisitions

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `requesterJustification` | string | sim | não vazio |
| `departmentId` | int | não | |
| `items[]` | `{ productId, quantity }` | sim (≥ 1) | `quantity` int > 0; produto existente |

```json
{ "requesterJustification": "Reposição da oficina", "departmentId": 1, "items": [{ "productId": 3, "quantity": 5 }] }
```

Respostas: `201` requisição completa; `400` validação; `404 Product N not found`. Efeito: e-mail aos alertas `NEW_MATERIAL_REQUEST`.

## PUT /api/stock-requisitions/:id

Corpo opcional: `requesterJustification`, `items[]` (se enviado, substitui todos os itens). `400 Only pending requisitions can be updated` fora de `PENDING`; `404`.

## PATCH /api/stock-requisitions/:id/status

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| `status` | `PENDING` \| `APPROVED` \| `DENIED` \| `CANCELLED` \| `WAITING_PURCHASE` \| `WAITING_ARRIVAL` \| `FINISHED` | sim |
| `changeJustification` | string | não |

```json
{ "status": "APPROVED", "changeJustification": "Aprovado pela gerência" }
```

Respostas: `200` requisição atualizada; `404`. Sem validação de transição (P-06). Registra `stock_requisition_status_log`.

Filtros da listagem: ver `stockRequisitionQuerySchema` em `stock-requisition.dto.ts` e o Swagger.

## Veja também
- [API-Movimentacoes](API-Movimentacoes)
- [API-Alertas](API-Alertas)
