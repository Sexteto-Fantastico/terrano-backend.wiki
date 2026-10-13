# Negócio: Compras

**Objetivo:** descrever compras, itens, pagamentos e o recebimento no estoque. Código: `src/services/purchase.service.ts`.

## Estrutura

Uma `purchase` tem fornecedor, datas, nota fiscal (`nf_number`, `nf_serie`, `used_nf_xml_document`), `total`, `purchase_item` (produto, quantidade, preço unitário, total) e `purchase_payment` (valor e forma: `CASH`, `CREDIT_CARD`, `DEBIT_CARD`, `BANK_TRANSFER`, `PIX`).

## Regras de validação (`validatePurchaseData`)

- `supplierId`, se informado, deve existir (`404`).
- `purchaseDate` e `estimatedDeliveryDate` devem ser datas válidas e a estimada não pode ser anterior à compra (`400`).
- Pagamentos: valor positivo e forma válida. Itens: produto existente, `quantity`, `unitPrice` e `total` positivos.
- Se `products`, `payments` e `total` vêm juntos, `total` deve ser **exatamente igual** à soma dos totais dos itens e à soma dos pagamentos (comparação de ponto flutuante sem tolerância).
- A criação exige ao menos 1 pagamento e 1 item (schema Zod).

## Criação e edição

- `POST`: grava compra, pagamentos e itens em uma transação.
- `PUT`: atualiza campos informados; para `payments` e `products` faz *upsert* por `id` e **remove (soft delete)** os que não vieram no payload.
- `DELETE`/restore: soft delete e restauração (`Purchase is not deleted` se restaurar uma ativa). O restore usa `POST` (ver [PROBLEMAS](PROBLEMAS), P-14).

## Recebimento no estoque

`POST /api/purchases/:id/receive` com `items: [{ purchaseItemId, stockLocationId }]`.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as receivePurchase
    participant DB as Banco (transação)
    C->>S: { items: [{ purchaseItemId, stockLocationId }] }
    S->>DB: compra existe? (404)
    S->>DB: já existe movement_entry da compra? (400)
    S->>DB: compra tem itens? (400)
    S->>S: nº de itens enviados = nº de itens da compra? (400)
    S->>DB: cria movement_entry (PURCHASE)
    loop cada item enviado
        S->>DB: item pertence à compra? (400); local existe? (404)
        S->>DB: cria movement (+quantity) e soma ao stock_balance
    end
    S-->>C: 201 movement_entry
```

Invariantes: uma compra só pode ser recebida **uma vez** (a checagem é a existência de uma entrada **ativa** vinculada; se a entrada for excluída, o recebimento pode ser repetido); o recebimento é total (todos os itens, cada um com seu local); `unit_cost` do movimento não é gravado (o rastreamento usa `purchase_item.unit_price` como alternativa).

> **Atenção:** o recebimento atualiza `stock_balance`, mas não dispara verificação de alertas e não toca `stock_location_product` (ver [PROBLEMAS](PROBLEMAS), P-03).

## Veja também
- [API-Compras](API-Compras)
- [Negocio-Movimentacoes-de-Estoque](Negocio-Movimentacoes-de-Estoque)
