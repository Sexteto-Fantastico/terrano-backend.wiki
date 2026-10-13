# Banco de Dados: Migrations e Seeds

**Objetivo:** explicar como o schema evolui e como os dados iniciais são criados.

## Migrations

Ficam em `src/infra/migrations/` e são carregadas por `data-source.ts` (`migrations/*{.ts,.js}`).

| Migration | Conteúdo |
|-----------|----------|
| `1781313050062-InitialDatabase.ts` | Schema inicial (usuários, produtos, estoque, compras, requisições, logs...) |
| `1781383972002-Policies.ts` | Ajustes em `policy` (coluna `module`), `user` e `stock_requisition_status_log` |
| `1781450000001-MovementEntryExitEnhancements.ts` | `movement_entry.internal_notes`; `movement_exit.nf_number`, `nf_serie`, `movement_entry_id` |

> **Atenção:** não existe migration para `alert`, `alert_user` e `alert_product_threshold` (ver [PROBLEMAS](PROBLEMAS), P-25).

### Fluxo

```bash
# 1. alterar a entidade em src/infra/entities
# 2. gerar a migration comparando entidades x banco
npm run migration:generate -- NomeDaMigration
# 3. revisar o arquivo gerado em src/infra/migrations
npm run migration:run
# reverter a última
npm run migration:revert
```

Na inicialização, `server.ts` chama `migrateDatabase()`, que executa `AppDataSource.runMigrations()` automaticamente. Em SQLite, o TypeORM recria tabelas (`temporary_*`) em alterações — por isso as migrations têm blocos longos de `CREATE TABLE`/`INSERT`/`DROP`.

> **Dica:** `migration:generate` compara com o banco apontado por `DB_PATH`. Use um banco que já esteja na versão atual das migrations, senão a migration gerada incluirá diferenças alheias.

## Seeds

Executados **em todo boot** por `migrateDatabase()` (`src/infra/config/migration-manager.ts`), em sequência, depois das migrations. Cada seed verifica se o registro já existe antes de inserir.

Ordem: roles → admin → policies → role-policies (todas as policies para `ADMIN`) → categorias → marcas → unidades → locais de estoque → fornecedores → departamentos → usuários de exemplo → produtos → `stock_location_product` → `stock_balance` → compras (itens e pagamentos) → requisições (e itens) → movimentações → `system_log` → `error_log`.

| Seed | Natureza |
|------|----------|
| roles, policies, role-policies, admin | Essenciais para funcionar |
| demais (`product`, `purchase`, `movement`, `system-log`, `error-log` ...) | Dados de demonstração |

O usuário admin é `admin@terrano.com` / username `admin`; a senha inicial é definida em `src/infra/seeds/admin.seed.ts` (não reproduzida aqui). `createRoleSeed` e `createAdminSeed` aparecem mais de uma vez na lista.

> **Atenção:** não há distinção por `NODE_ENV`; dados de demonstração e o admin são recriados em produção (ver [PROBLEMAS](PROBLEMAS), P-04).

## Transações e acesso a dados

- Operações de estoque usam `AppDataSource.manager.transaction(...)` (movimentações, recebimento de compra, atualização de compra, alertas).
- Repositories usam `Repository` e `FindManyOptions`/`QueryBuilder` do TypeORM e devolvem entidades; os services mapeiam para DTOs.
- Testes usam `TestDataSource` (SQLite em memória com `synchronize: true`) — ver [Guia-Testes](Guia-Testes).

## Veja também
- [Banco-de-Dados-Modelo](Banco-de-Dados-Modelo)
- [Referencia-Scripts](Referencia-Scripts)
