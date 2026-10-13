# Negócio: Relatórios e Dashboard

**Objetivo:** documentar o resumo da home, a posição de estoque e o rastreamento de produto.

## Dashboard (`GET /api/home/summary`)

`src/services/home.service.ts` retorna indicadores `{ total, percentage }` para:

- **purchases:** total geral de compras e variação % do mês atual sobre o anterior;
- **entries / exits:** soma de quantidades dos movimentos `IN` / `OUT` e variação mensal;
- **alerts:** `{ total: 0, newCount: 0 }` — valor fixo (P-10).

Cálculo da variação: `previous = 0` → `100` se `current > 0`, senão `0`; caso contrário `((current - previous) / previous) * 100` com 1 casa decimal.

## Posição de estoque (`/api/stock-positionings`)

Lê `stock_location_product` (não `stock_balance`; ver P-03). Cada linha recebe um status, calculado em `toStockPositioningStatus`:

| Condição | Status |
|----------|--------|
| `quantity <= 0` | `ESGOTADO` |
| `min_stock` definido e `quantity < min_stock` | `BAIXO` |
| `max_stock` definido e `quantity > max_stock` | `EXCESSO` |
| demais | `ADEQUADO` |

Filtros: `search` (nome/código), `stockLocationId`, `status`, paginação. `GET /metrics` conta `totalItems`, `lowStock`, `excessStock`, `outOfStock` (opcionalmente por local). `POST /export` ainda é um stub: responde `204` sem gerar arquivo (P-09).

## Rastreamento de produto (`GET /api/product-tracking`)

Requer `productId`. O schema aceita `startDate` e `endDate`, mas o controller só repassa `productId` — os filtros de data são **ignorados** (P-26). Retorna os movimentos do produto com `unitCost` (usa `movement.unit_cost`; se nulo, o `unit_price` do item da compra vinculada; senão `0`), `total`, tipo (`IN` se há entrada, senão `OUT`) e finalidade (categoria da entrada/saída), além de `averageCost` e `periodAverageCost`.

> **Atenção:** sem checagem de permissão (P-07). O custo médio soma `unitCost × quantity` com quantidades assinadas (saídas negativas) dividido pela quantidade líquida, o que não é um custo médio ponderado de entradas; confirme a regra pretendida com o time.

## Veja também
- [API-Relatorios](API-Relatorios)
- [Negocio-Movimentacoes-de-Estoque](Negocio-Movimentacoes-de-Estoque)
