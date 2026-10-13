# API: Movimentações

**Objetivo:** referência de `/api/movements`. Fonte: `movement.routes.ts`, `movement.controller.ts`, `movement.service.ts`, `movement.dto.ts`. Regras em [Negocio-Movimentacoes-de-Estoque](Negocio-Movimentacoes-de-Estoque).

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| POST | `/api/movements/exit` | **nenhuma** (só auth) | Registra saída (`201`) |
| GET | `/api/movements/exit` | `MOVEMENT_EXIT:READ` | Lista saídas |
| GET | `/api/movements/exit/:id` | `MOVEMENT_EXIT:READ` | Detalhe |
| DELETE | `/api/movements/exit/:id` | `MOVEMENT_EXIT:DELETE` | Inativa e devolve ao saldo (`204`) |
| POST | `/api/movements/entry` | **nenhuma** (só auth) | Registra entrada (`201`) |
| GET | `/api/movements/entry` | `MOVEMENT_ENTRY:READ` | Lista entradas |
| GET | `/api/movements/entry/:id` | `MOVEMENT_ENTRY:READ` | Detalhe |
| DELETE | `/api/movements/entry/:id` | `MOVEMENT_ENTRY:DELETE` | Inativa e subtrai do saldo (`204`) |

> **Atenção:** os `POST` não verificam permissão (ver [PROBLEMAS](PROBLEMAS), P-02).

Filtros: saídas — `startDate`, `endDate`, `exitMovementCategory`, `stockLocationId`, `activeOnly`; entradas — `stockLocationId`, `supplierId`, `nfNumber`, `nfSerie`, `activeOnly`; ambas com paginação (`X-Total-Count`).

## POST /api/movements/exit

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `stockLocationId` | int | sim | local existente |
| `category` | enum | sim | `MATERIAL_REQUEST`, `STOCK_LOCATION_TRANSFER`, `DEFECTIVE`, `RETURN`, `ADJUSTMENT` |
| `stockRequisitionId` | int | se `MATERIAL_REQUEST` | requisição `APPROVED` |
| `movementEntryId` | int \| null | não | entrada original (devolução) |
| `internalNotes`, `nfNumber`, `nfSerie` | string \| null | não | |
| `items[]` | `{ productId, quantity, unitCost }` | sim (≥ 1) | `quantity` inteiro > 0; `unitCost` > 0 |

```json
{
  "stockLocationId": 1, "category": "MATERIAL_REQUEST", "stockRequisitionId": 5,
  "items": [{ "productId": 3, "quantity": 2, "unitCost": 12.5 }]
}
```

Resposta `201` (resumo):

```json
{ "id": 9, "exitDate": "2026-01-15T12:00:00.000Z", "exitMovementCategory": "MATERIAL_REQUEST",
  "movementEntryId": null, "isActive": true, "items": [] }
```

| Status | Quando |
|--------|--------|
| 400 | `stockRequisitionId` ausente em `MATERIAL_REQUEST`; requisição não aprovada; `Insufficient stock for product ...`; validação |
| 404 | Local, requisição, entrada ou produto inexistente |

Efeitos: baixa o saldo, marca a requisição como `FINISHED`; tudo em uma transação.

## POST /api/movements/entry

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `stockLocationId` | int | sim | local existente |
| `category` | enum | sim | `PURCHASE` ou `ADJUSTMENT` |
| `entryDate` | string | não | padrão: agora |
| `purchaseId` | int \| null | não | compra existente |
| `internalNotes` | string \| null | não | |
| `items[]` | `{ productId, quantity, unitCost }` | sim (≥ 1) | `quantity` int > 0; `unitCost` ≥ 0 |

Respostas: `201`, `400`, `404`.

## DELETE

- Saída: `400 Movement exit is already inactive`; devolve saldo; requisição de material volta a `APPROVED`.
- Entrada: `400` se já inativa ou se houver saída de devolução ativa vinculada; subtrai do saldo.

## Veja também
- [API-Compras](API-Compras)
- [Negocio-Movimentacoes-de-Estoque](Negocio-Movimentacoes-de-Estoque)
