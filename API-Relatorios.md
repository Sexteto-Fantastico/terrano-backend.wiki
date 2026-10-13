# API: Relatórios

**Objetivo:** referência de `/api/home`, `/api/stock-positionings` e `/api/product-tracking`. Regras em [Negocio-Relatorios-e-Dashboard](Negocio-Relatorios-e-Dashboard).

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| GET | `/api/home/summary` | `DASHBOARD:READ` | Indicadores do dashboard |
| GET | `/api/stock-positionings` | `STOCK_POSITION:READ` | Posição de estoque paginada |
| GET | `/api/stock-positionings/metrics` | `STOCK_POSITION:READ` | Contagem por status |
| POST | `/api/stock-positionings/export` | `STOCK_POSITION:READ` | Stub (`204`, não gera arquivo) |
| GET | `/api/product-tracking` | **nenhuma** (só auth) | Rastreamento de movimentos de um produto |

## GET /api/home/summary

```json
{
  "purchases": { "total": 12500.5, "percentage": 15.3 },
  "entries":   { "total": 125, "percentage": 4.0 },
  "exits":     { "total": 98, "percentage": -2.5 },
  "alerts":    { "total": 0, "newCount": 0 }
}
```

(Estrutura conforme `HomeResponseSchema`; valores ilustrativos. `alerts` é fixo em 0.)

## GET /api/stock-positionings

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `search` | string | nome ou código do produto |
| `stockLocationId` | int | filtra por local |
| `status` | `ESGOTADO` \| `BAIXO` \| `ADEQUADO` \| `EXCESSO` | |
| `pageIndex`, `pageSize` | int | paginação (`X-Total-Count`) |

Cada item: `id`, `productId`, `product`, `quantity`, `stockLocationId`, `status`, `updatedAt`.

## GET /api/stock-positionings/metrics

Query `stockLocationId` (opcional). Resposta: `{ "totalItems": 120, "lowStock": 15, "excessStock": 5, "outOfStock": 2 }`.

## POST /api/stock-positionings/export

Corpo opcional `{ "stockLocationId": 1 }`. Responde `204`; nenhum arquivo é gerado (P-09).

## GET /api/product-tracking

| Parâmetro | Tipo | Obrigatório | Observação |
|-----------|------|-------------|------------|
| `productId` | int | sim | |
| `startDate`, `endDate` | string | não | aceitos pelo schema, mas ignorados (P-26) |

Resposta: `productId`, `averageCost`, `periodAverageCost`, `movements[]` (`id`, `date`, `type`, `quantity`, `unitCost`, `total`, `purpose`).

## Veja também
- [Negocio-Relatorios-e-Dashboard](Negocio-Relatorios-e-Dashboard)
- [PROBLEMAS](PROBLEMAS)
