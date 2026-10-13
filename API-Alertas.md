# API: Alertas

**Objetivo:** referência de `/api/alerts`. Fonte: `alert.routes.ts`, `alert.controller.ts`, `alert.service.ts`, `alert.dto.ts`. Regras em [Negocio-Alertas](Negocio-Alertas).

> **Atenção:** nenhuma migration cria as tabelas de alertas (P-25); em banco criado só por migrations estes endpoints podem falhar.

| Método | Caminho | Permissão | Descrição |
|--------|---------|-----------|-----------|
| POST | `/api/alerts` | `ALERT:CREATE` | Cria (`201`) |
| GET | `/api/alerts` | `ALERT:READ` | Lista |
| GET | `/api/alerts/:id` | `ALERT:READ` | Detalhe |
| PUT | `/api/alerts/:id` | `ALERT:UPDATE` | Atualiza |
| DELETE | `/api/alerts/:id` | `ALERT:DELETE` | Soft delete (`204`) |
| PATCH | `/api/alerts/:id/restore` | `ALERT:UPDATE` | Restaura |
| POST | `/api/alerts/check-low-stock` | `ALERT:READ` | Executa a verificação de estoque mínimo |

## POST /api/alerts

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `name` | string | sim | não vazio |
| `type` | `PRODUCT_LOW_STOCK` \| `NEW_MATERIAL_REQUEST` | sim | |
| `userIds` | int[] | sim (≥ 1) | usuários existentes |
| `description` | string | não | |
| `productThresholds[]` | `{ productId, minQuantity }` | não | `minQuantity` ≥ 0 |

```json
{ "name": "Estoque mínimo", "type": "PRODUCT_LOW_STOCK", "userIds": [1, 2],
  "productThresholds": [{ "productId": 5, "minQuantity": 10 }] }
```

Respostas: `201`, `400`, `404 User N not found` / `Product N not found`.

## PUT /api/alerts/:id

Todos os campos opcionais; `userIds` e `productThresholds` substituem as listas. `404 Alert not found`.

## POST /api/alerts/check-low-stock

Sem corpo. Responde `200 { "succeeded": true }` após percorrer os alertas (pode enviar e-mails). Falha de SMTP interrompe o processo com erro.

## Veja também
- [Negocio-Alertas](Negocio-Alertas)
- [Integracoes-Externas](Integracoes-Externas)
