# Arquitetura: Auditoria e Logs

**Objetivo:** documentar a auditoria de entidades (`system_log`), o log de erros (`error_log`) e o que **não** existe em observabilidade.

## Auditoria de entidades: `system_log`

`AuditSubscriber` (`src/infra/subscribers/audit.subscriber.ts`) é um `EventSubscriber` do TypeORM carregado pelo `data-source.ts`. Após cada insert, update e remove, grava em `system_log`:

| Campo | Valor |
|-------|-------|
| `entity_name` | nome da tabela (`product`, `user`...) |
| `entity_id` | `id` da entidade |
| `action` | `CREATE`, `UPDATE` ou `DELETE` |
| `user_id` | `userId` de `getRequestContext()` |

A tabela `system_log` é ignorada para evitar recursão. O conteúdo da mudança **não** é gravado (`metadata` existe na entidade, mas o subscriber não o preenche).

```ts
// src/infra/subscribers/audit.subscriber.ts (reduzido)
const { userId } = getRequestContext();
await event.manager.getRepository(SystemLog).save({
    entity_name: event.metadata.tableName,
    entity_id: entity.id,
    action,
    user_id: userId,
});
```

Consulta: `GET /api/{recurso}/:id/logs` (usuários, produtos, locais, departamentos, marcas, categorias e unidades) retorna os registros da entidade em ordem decrescente, com a relação `user`.

> **Atenção:** `requestContextMiddleware` é registrado antes do `authMiddleware`, portanto `user_id` fica nulo (ver [PROBLEMAS](PROBLEMAS), P-24). Além disso, soft delete pelo `softRemove` gera evento de update/remove conforme o TypeORM; confira os registros reais antes de depender da ação gravada.

## Log de erros: `error_log`

`DatabaseLogger` (`src/infra/logger/database.logger.ts`) implementa `ILogger` e grava cada erro tratado em `error_log`:

| Campo | Descrição |
|-------|-----------|
| `level` | `LogLevel` (`WARN`, `ERROR`, `FATAL`, ...) |
| `message` | até 1000 caracteres |
| `status_code`, `is_operational` | do erro |
| `stack`, `path`, `method` | contexto |
| `metadata` | JSON (`errorType`: `DATABASE`, `APPLICATION`, `PARSE`, `UNEXPECTED`) |

A gravação é assíncrona e sem `await`; se falhar, o erro vai para `console.error`.

## O que não existe

- Log de acesso HTTP, correlação por request-id e logs estruturados (apenas `console.log` na inicialização).
- Métricas, APM, tracing, health check (`/health`) ou alertas de infraestrutura.

> **Dica:** para diagnosticar um `500`, consulte `error_log` (campos `path`, `method`, `stack`) no SQLite.

## Veja também
- [Arquitetura-Middlewares-e-Tratamento-de-Erros](Arquitetura-Middlewares-e-Tratamento-de-Erros)
- [Banco-de-Dados-Modelo](Banco-de-Dados-Modelo)
