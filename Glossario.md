# Glossário

| Termo | Significado |
|-------|-------------|
| **Almoxarifado** | Depósito de materiais; o domínio do sistema Terrano |
| **Local de estoque** (`stock_location`) | Local físico onde os produtos ficam armazenados |
| **Saldo** (`stock_balance`) | Quantidade de um produto em um local |
| **Posição de estoque** | Visão do saldo com status (`ESGOTADO`, `BAIXO`, `ADEQUADO`, `EXCESSO`) |
| **Entrada** (`movement_entry`) | Registro que aumenta o estoque (compra ou ajuste) |
| **Saída** (`movement_exit`) | Registro que reduz o estoque (requisição, transferência, defeito, devolução, ajuste) |
| **Movimento** (`movement`) | Linha de produto de uma entrada ou saída |
| **Devolução** | Saída (`RETURN`) vinculada a uma entrada original |
| **Requisição de material** (`stock_requisition`) | Pedido interno de produtos feito por um solicitante |
| **Compra** (`purchase`) | Aquisição junto a um fornecedor, com itens e pagamentos |
| **Recebimento** | Dar entrada de uma compra no estoque (`/receive`) |
| **Fornecedor** | Empresa que vende produtos (CNPJ) |
| **Role (perfil)** | Papel do usuário (`ADMIN`, `MANAGER`, `WAREHOUSE`, `PURCHASING`, `EMPLOYEE`) |
| **Policy (política)** | Permissão `resource:action` ligada a roles |
| **Soft delete** | Exclusão lógica via `deleted_at`; reversível com restore |
| **DTO** | Schema Zod de entrada/saída da API |
| **Mapper (`toXxx`)** | Função que converte entidade em DTO de resposta |
| **`createRoute`** | Helper que registra rota Express e OpenAPI (`src/utils/route-builder.ts`) |
| **NF** | Nota fiscal (`nf_number`, `nf_serie`) |
| **CPF / CNPJ** | Documentos brasileiros de pessoa física / jurídica |
