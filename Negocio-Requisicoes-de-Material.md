# Negócio: Requisições de Material

**Objetivo:** descrever o ciclo de vida de uma requisição de material (`stock_requisition`). Código: `src/services/stock-requisition.service.ts`.

## Estados

`RequisitionStatus` (`stock-requisition.entity.ts`): `PENDING`, `APPROVED`, `DENIED`, `CANCELLED`, `WAITING_PURCHASE`, `WAITING_ARRIVAL`, `FINISHED`.

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /stock-requisitions
    PENDING --> QualquerStatus: PATCH /:id/status (sem validação de transição)
    APPROVED --> FINISHED: saída MATERIAL_REQUEST criada
    FINISHED --> APPROVED: saída MATERIAL_REQUEST excluída
    note right of QualquerStatus
        PENDING, APPROVED, DENIED, CANCELLED,
        WAITING_PURCHASE, WAITING_ARRIVAL, FINISHED
    end note
```

> **Atenção:** o diagrama mostra apenas o que o código impõe. O código **não valida transições**: `PATCH /:id/status` aceita qualquer status a partir de qualquer estado (ver [PROBLEMAS](PROBLEMAS), P-06; fluxo oficial em `PENDENCIAS`). As únicas mudanças automáticas são `APPROVED → FINISHED` e `FINISHED → APPROVED`, feitas pelas saídas ([Negocio-Movimentacoes-de-Estoque](Negocio-Movimentacoes-de-Estoque)).

## Regras

- **Criação:** exige `requesterJustification` e ao menos um item (`productId`, `quantity` inteira positiva). Produtos devem existir (`404`). Status inicial `PENDING`; `departmentId` é opcional. Dispara `notifyNewMaterialRequestAlert`.
- **Edição (`PUT`):** só em `PENDING` (`400` caso contrário). Se `items` for enviado, **substitui** todos os itens (apaga e recria) em transação.
- **Mudança de status (`PATCH /:id/status`):** grava `stock_requisition_status_log` (`previous_status`, `current_status`, `change_justification`) e atualiza o status. Exige a permissão `MATERIAL_REQUESTS_MANAGEMENT:UPDATE`.
- **Cancelamento (`DELETE`):** soft delete da requisição. Restaurar usa `POST /:id/restore`.
- **Separação de papéis:** solicitante usa `MATERIAL_REQUESTER`; gestor usa `MATERIAL_REQUESTS_MANAGEMENT` apenas para alterar status.

Efeitos colaterais: e-mail para destinatários de alertas `NEW_MATERIAL_REQUEST` (ver [Negocio-Alertas](Negocio-Alertas)); a atualização de status e o log não rodam na mesma transação.

## Veja também
- [API-Requisicoes-de-Material](API-Requisicoes-de-Material)
- [Banco-de-Dados-Modelo](Banco-de-Dados-Modelo)
