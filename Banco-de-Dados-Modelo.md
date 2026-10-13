# Banco de Dados: Modelo

**Objetivo:** documentar entidades, relacionamentos, constraints e convenções do banco. Fonte: `src/infra/entities/*.entity.ts` (as entidades prevalecem sobre o DER em `src/infra/DER`, desatualizado).

- **SGBD:** SQLite (`type: "sqlite"`, arquivo em `DB_PATH`, padrão `database.sqlite`).
- **ORM:** TypeORM 0.3, `synchronize: false`, migrations em `src/infra/migrations`.
- **Enums** são `simple-enum` (texto no SQLite).

## Campos comuns (`TerranoBaseEntity`)

| Campo | Tipo | Observação |
|-------|------|------------|
| `id` | integer, PK autoincrement | |
| `created_at` | datetime | `@CreateDateColumn` |
| `updated_at` | datetime | `@UpdateDateColumn` |
| `deleted_at` | datetime, nulo | `@DeleteDateColumn` — **soft delete** |
| `created_by`, `updated_by` | int, nulos | preenchidos manualmente por alguns services |

Exceção: `ErrorLog` estende `BaseEntity` direto.

## Diagrama

```mermaid
erDiagram
    USER }o--|| ROLE : role_id
    USER }o--|| DEPARTMENT : department_id
    DEPARTMENT }o--o| USER : manager_id
    ROLE }o--o{ POLICY : role_policies

    PRODUCT }o--|| PRODUCT_CATEGORY : category_id
    PRODUCT }o--|| PRODUCT_BRAND : brand_id
    PRODUCT }o--|| MEASUREMENT_UNIT : measurement_unit_id
    PRODUCT_CATEGORY }o--o| PRODUCT_CATEGORY : parent_id

    STOCK_LOCATION ||--o| ADDRESS : stock_location_id
    SUPPLIER ||--o| ADDRESS : supplier_id
    STOCK_BALANCE }o--|| PRODUCT : product_id
    STOCK_BALANCE }o--|| STOCK_LOCATION : location_id
    STOCK_LOCATION_PRODUCT }o--|| PRODUCT : product_id
    STOCK_LOCATION_PRODUCT }o--|| STOCK_LOCATION : location_id

    PURCHASE }o--|| SUPPLIER : supplier_id
    PURCHASE ||--o{ PURCHASE_ITEM : purchase_id
    PURCHASE ||--o{ PURCHASE_PAYMENT : purchase_id
    PURCHASE_ITEM }o--|| PRODUCT : product_id

    MOVEMENT_ENTRY }o--o| PURCHASE : purchase_id
    MOVEMENT_EXIT }o--o| PURCHASE : purchase_id
    MOVEMENT_EXIT }o--o| STOCK_REQUISITION : stock_requisition_id
    MOVEMENT_EXIT }o--o| MOVEMENT_ENTRY : movement_entry_id
    MOVEMENT }o--|| PRODUCT : product_id
    MOVEMENT }o--|| STOCK_LOCATION : stock_location_id
    MOVEMENT }o--o| MOVEMENT_ENTRY : movement_entry_id
    MOVEMENT }o--o| MOVEMENT_EXIT : movement_exit_id

    STOCK_REQUISITION }o--|| DEPARTMENT : department_id
    STOCK_REQUISITION ||--o{ STOCK_REQUISITION_ITEM : stock_requisition_id
    STOCK_REQUISITION ||--o{ STOCK_REQUISITION_STATUS_LOG : stock_requisition_id
    STOCK_REQUISITION_ITEM }o--|| PRODUCT : product_id

    ALERT ||--o{ ALERT_USER : alert_id
    ALERT ||--o{ ALERT_PRODUCT_THRESHOLD : alert_id
    ALERT_USER }o--|| USER : user_id
    ALERT_PRODUCT_THRESHOLD }o--|| PRODUCT : product_id

    SYSTEM_LOG }o--o| USER : user_id
```

## Dicionário de dados

Além dos campos comuns. `*` = obrigatório (NOT NULL), `U` = único.

### Acesso
| Tabela | Campos |
|--------|--------|
| `user` | `name*` varchar(100), `phone` varchar(20), `cpf` varchar(14), `email*U` varchar(300), `username*U` varchar(50), `password*` varchar(100) (hash bcrypt), `requires_password_reset*` bool=false, `password_reset_token`, `password_reset_token_expires_at`, `profile_picture` varchar(255), `role_id`, `department_id` |
| `role` | `name*U` varchar(50), `description` |
| `policy` | `name*U` varchar(100), `description`, `resource*` varchar(50), `module*` varchar(50), `action*` varchar(50) |
| `role_policies` | `role_id`, `policy_id` (N:N) |

### Cadastros
| Tabela | Campos |
|--------|--------|
| `department` | `name*` varchar(100), `manager_id` → user |
| `product` | `name*` varchar(200), `code*U` varchar(50), `description`, `category_id*`, `brand_id*`, `measurement_unit_id*`, `min_stock`, `max_stock` |
| `product_brand` | `name*U` varchar(100), `is_active` bool=true |
| `product_category` | `name*` varchar(200), `description`, `parent_id` (auto-relacionamento) |
| `measurement_unit` | `name*U` varchar(100), `symbol*` (`UN`,`KG`,`L`,`M`,`CX`,`PCT`,`OTHER`), `type*` (`MASS`,`VOLUME`,`LENGTH`,`AREA`,`UNIT`) |
| `supplier` | `corporate_name*`, `trade_name*`, `cnpj*U` varchar(14), `email*U`, `phone*` varchar(20) |
| `address` | `street*`, `number*`, `neighborhood*`, `city*`, `state*`, `country*`, `complement`, `supplier_id`, `stock_location_id` (ambos `ON DELETE CASCADE`) |
| `stock_location` | `name*` varchar(100), `description` |

### Estoque
| Tabela | Campos |
|--------|--------|
| `stock_balance` | `product_id`, `location_id`, `quantity*` int=0 — **atualizada por movimentações e recebimentos** |
| `stock_location_product` | `product_id`, `location_id`, `quantity*` int=0 — **lida por posição de estoque e alertas; populada por seed** (ver [PROBLEMAS](PROBLEMAS), P-03) |
| `movement` | `product_id`, `quantity*` int (negativo = saída), `unit_cost` real, `movement_entry_id`, `movement_exit_id`, `stock_location_id` |
| `movement_entry` | `entry_date*`, `entry_movement_category*` (`PURCHASE`,`ADJUSTMENT`), `purchase_id`, `internal_notes` |
| `movement_exit` | `exit_date*`, `exit_movement_category*` (`MATERIAL_REQUEST`,`STOCK_LOCATION_TRANSFER`,`DEFECTIVE`,`RETURN`,`ADJUSTMENT`), `purchase_id`, `stock_requisition_id`, `movement_entry_id`, `internal_notes`, `nf_number`, `nf_serie` |

### Compras
| Tabela | Campos |
|--------|--------|
| `purchase` | `nf_number`, `nf_serie`, `total*` real=0, `used_nf_xml_document*` bool=false, `internal_notes`, `purchase_date*` date, `estimated_delivery_date` date, `supplier_id` |
| `purchase_item` | `product_id`, `purchase_id`, `quantity*` real, `unit_price*` real, `total*` real |
| `purchase_payment` | `purchase_id`, `total*` real, `payment_method*` (`CASH`,`CREDIT_CARD`,`DEBIT_CARD`,`BANK_TRANSFER`,`PIX`) |

### Requisições
| Tabela | Campos |
|--------|--------|
| `stock_requisition` | `status*` (`PENDING`,`CANCELLED`,`DENIED`,`APPROVED`,`WAITING_PURCHASE`,`WAITING_ARRIVAL`,`FINISHED`; padrão `PENDING`), `requester_justification*` varchar(500), `department_id` |
| `stock_requisition_item` | `stock_requisition_id`, `product_id`, `quantity*` int, `delivered*` bool=false |
| `stock_requisition_status_log` | `stock_requisition_id*`, `previous_status`, `current_status*`, `change_justification` varchar(255) |

### Alertas
| Tabela | Campos |
|--------|--------|
| `alert` | `name*` varchar(100), `description`, `type*` (`PRODUCT_LOW_STOCK`,`NEW_MATERIAL_REQUEST`) |
| `alert_user` | `alert_id`, `user_id` |
| `alert_product_threshold` | `alert_id`, `product_id`, `min_quantity*` int=0 |

> **Atenção:** nenhuma migration cria as tabelas de alertas (ver [PROBLEMAS](PROBLEMAS), P-25).

### Logs
| Tabela | Campos |
|--------|--------|
| `system_log` | `entity_name*` varchar(100), `entity_id`, `action*` varchar(50), `user_id`, `metadata` (simple-json) |
| `error_log` | `id`, `level*` (`INFO`,`WARN`,`ERROR`,`FATAL`), `message*` varchar(1000), `status_code*`, `is_operational*`, `stack`, `path` varchar(500), `method` varchar(10), `metadata` (json), `created_at` |

## Índices e constraints

- Únicos: `user.email`, `user.username`, `role.name`, `policy.name`, `product.code`, `product_brand.name`, `measurement_unit.name`, `supplier.cnpj`, `supplier.email`.
- Não há índices adicionais declarados nas entidades. FKs usam `NO ACTION`, exceto `address` (`CASCADE`).
- **Não há** unicidade em `stock_balance (product_id, location_id)`; a aplicação garante um registro por par (find-or-create).
- Soft delete: leituras padrão excluem `deleted_at`; muitos endpoints usam `activeOnly` para incluir excluídos.

## Veja também
- [Banco-de-Dados-Migrations-e-Seeds](Banco-de-Dados-Migrations-e-Seeds)
- [Negocio-Movimentacoes-de-Estoque](Negocio-Movimentacoes-de-Estoque)
