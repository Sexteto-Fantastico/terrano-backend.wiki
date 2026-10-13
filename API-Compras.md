# API: Compras

**Objetivo:** referência de `/api/purchases`. Fonte: `purchase.routes.ts`, `purchase.controller.ts`, `purchase.service.ts`, `purchase.dto.ts`. Regras em [Negocio-Compras](Negocio-Compras).

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| GET | `/api/purchases` | `PURCHASE:READ` | Lista |
| GET | `/api/purchases/:id` | `PURCHASE:READ` | Detalhe com itens e pagamentos |
| POST | `/api/purchases` | `PURCHASE:CREATE` | Cria (`201`) |
| PUT | `/api/purchases/:id` | `PURCHASE:UPDATE` | Atualiza (upsert de itens/pagamentos) |
| DELETE | `/api/purchases/:id` | `PURCHASE:DELETE` | Soft delete (`204`) |
| POST | `/api/purchases/:id/restore` | `PURCHASE:UPDATE` | Restaura |
| POST | `/api/purchases/:id/receive` | `PURCHASE:UPDATE` | Recebe no estoque |

Filtros da listagem: `supplierId`, `purchaseDate`, `estimatedDeliveryDate`, `nfNumber`, `nfSerie`, `activeOnly`, paginação/ordenação.

## POST /api/purchases

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `total` | number > 0 | sim | = soma de `products[].total` = soma de `payments[].total` |
| `purchaseDate` | string (data) | sim | |
| `estimatedDeliveryDate` | string (data) | não | não pode ser anterior à compra |
| `supplierId` | int | não | fornecedor existente |
| `nfNumber`, `nfSerie` | string | não | |
| `usedNfXmlDocument` | boolean | sim | |
| `internalNotes` | string | não | |
| `payments[]` | `{ total, paymentMethod }` | sim (≥ 1) | `CASH`, `CREDIT_CARD`, `DEBIT_CARD`, `BANK_TRANSFER`, `PIX` |
| `products[]` | `{ productId, quantity, unitPrice, total }` | sim (≥ 1) | valores > 0, produto existente |

```json
{
  "total": 150, "purchaseDate": "2026-01-10", "usedNfXmlDocument": false, "supplierId": 1,
  "payments": [{ "total": 150, "paymentMethod": "PIX" }],
  "products": [{ "productId": 1, "quantity": 10, "unitPrice": 15, "total": 150 }]
}
```

Respostas: `201` compra; `400` validação/totais divergentes; `404` fornecedor ou produto.

## POST /api/purchases/:id/receive

Dá entrada dos itens no estoque, criando uma `movement_entry` de categoria `PURCHASE`.

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| `items[]` | `{ purchaseItemId, stockLocationId }` | sim (≥ 1; um por item da compra) |

```json
{ "items": [{ "purchaseItemId": 12, "stockLocationId": 1 }] }
```

| Status | Quando |
|--------|--------|
| 201 | Entrada criada e saldos atualizados |
| 400 | Compra já recebida; sem itens; quantidade de itens ≠ itens da compra; item de outra compra |
| 404 | Compra ou local inexistente |

Transação única. Ver fluxo em [Negocio-Compras](Negocio-Compras).

## Veja também
- [API-Movimentacoes](API-Movimentacoes)
- [Negocio-Compras](Negocio-Compras)
