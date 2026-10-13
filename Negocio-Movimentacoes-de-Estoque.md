# Negócio: Movimentações de Estoque

**Objetivo:** descrever entradas, saídas, devoluções e a atualização de saldo. Código: `src/services/movement.service.ts`.

## Conceitos

- **Entrada** (`movement_entry`): reposição. Categorias: `PURCHASE`, `ADJUSTMENT`.
- **Saída** (`movement_exit`): baixa. Categorias: `MATERIAL_REQUEST`, `STOCK_LOCATION_TRANSFER`, `DEFECTIVE`, `RETURN`, `ADJUSTMENT`.
- **Movimento** (`movement`): uma linha por produto. `quantity` é positivo na entrada e negativo na saída; `unit_cost` é opcional.
- **Saldo** (`stock_balance`): um registro por produto + local.
- **Devolução:** uma saída com `movementEntryId` apontando a entrada original.

## Saída

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as createMovementExit
    participant DB as Banco (transação)
    C->>S: POST /api/movements/exit
    S->>DB: busca local (404 se não existe)
    alt category = MATERIAL_REQUEST
        S->>DB: exige stockRequisitionId, status APPROVED
        S->>DB: status da requisição -> FINISHED
    end
    S->>DB: cria movement_exit
    loop cada item
        S->>DB: busca produto (404) e saldo (cria com 0 se faltar)
        alt saldo < quantidade
            S-->>C: 400 Insufficient stock
        end
        S->>DB: cria movement (-qtd) e saldo -= qtd
    end
    S-->>C: 201
```

Regras:
1. Local e produtos devem existir (`NotFoundError`).
2. `MATERIAL_REQUEST` exige `stockRequisitionId` e requisição `APPROVED`; a requisição passa a `FINISHED`. O código **não** verifica se os itens da saída coincidem com os da requisição.
3. Saldo insuficiente → `BadRequestError` com mensagem `Insufficient stock for product ...`; a transação é revertida inteira.
4. `exitDate` é sempre a data atual; `unitCost` é obrigatório e positivo.

## Entrada

Regras: local obrigatório; `purchaseId` opcional (compra deve existir); `entryDate` opcional (padrão: agora); para cada item soma `quantity` ao saldo (cria o saldo se não existir). `unitCost` pode ser `0`.

## Exclusão (inativação)

- **Saída:** devolve `abs(quantity)` ao saldo de cada movimento; se for `MATERIAL_REQUEST`, a requisição volta para `APPROVED`; `softRemove` na saída. Já inativa → `400`.
- **Entrada:** recusa (`400`) se existir saída ativa de devolução vinculada; senão **subtrai** a quantidade do saldo e aplica `softRemove`. O código não impede saldo negativo nesse caso.

## Recebimento de compra

`POST /api/purchases/:id/receive` cria uma entrada `PURCHASE` com uma linha por item, em transação (ver [Negocio-Compras](Negocio-Compras)). Não grava `unit_cost`.

## Invariantes e efeitos colaterais

- Todas as operações são transacionais.
- Saldo nunca fica negativo por saída (checagem em código, sem constraint no banco).
- A checagem de alerta de estoque mínimo após a movimentação **nunca executa** (código após `return`) — ver [PROBLEMAS](PROBLEMAS), P-05.
- Posição de estoque e alertas leem `stock_location_product`, não `stock_balance` (P-03).
- Concorrência: o código não usa locks explícitos nem versionamento de saldo.

## Veja também
- [API-Movimentacoes](API-Movimentacoes)
- [Negocio-Requisicoes-de-Material](Negocio-Requisicoes-de-Material)
- [Negocio-Alertas](Negocio-Alertas)
