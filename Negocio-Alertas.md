# Negócio: Alertas

**Objetivo:** descrever os alertas por e-mail. Código: `src/services/alert.service.ts`.

## Tipos (`AlertType`)

| Tipo | Gatilho | Conteúdo do e-mail |
|------|---------|--------------------|
| `PRODUCT_LOW_STOCK` | `checkLowStockAlerts()` | Produto em nível crítico, estoque atual e mínimo configurado |
| `NEW_MATERIAL_REQUEST` | `createStockRequisition` | ID da nova requisição |

Um alerta tem `name`, `description`, `type`, destinatários (`alert_user`) e, para estoque baixo, limites por produto (`alert_product_threshold.min_quantity`).

## Regras

- Criação: exige ao menos 1 destinatário (`userIds`); usuários e produtos devem existir (`404`). `productThresholds` é opcional.
- Atualização: se `userIds` ou `productThresholds` forem enviados, **substituem** a lista anterior.
- `checkLowStockAlerts`: para cada alerta ativo `PRODUCT_LOW_STOCK` e cada limite, soma `quantity` de `stock_location_product` do produto; se `<= min_quantity`, envia um e-mail aos destinatários (um único `to` com todos os e-mails). Alertas sem destinatários são ignorados.
- `notifyNewMaterialRequestAlert`: envia aos destinatários de todos os alertas ativos `NEW_MATERIAL_REQUEST`.
- `POST /api/alerts/check-low-stock` dispara a verificação manualmente (permissão `ALERT:READ`).
- Não há deduplicação: cada verificação pode reenviar e-mails para o mesmo produto.

> **Atenção:** (1) a chamada automática após movimentações é código inalcançável (P-05); (2) a soma usa `stock_location_product`, não `stock_balance` (P-03); (3) as tabelas de alertas não têm migration (P-25); (4) falha de SMTP interrompe a operação (P-11). Ver [PROBLEMAS](PROBLEMAS).

O indicador `alerts` do dashboard é fixo em `0` (P-10).

## Veja também
- [API-Alertas](API-Alertas)
- [Integracoes-Externas](Integracoes-Externas)
