# Problemas Encontrados

**Objetivo:** listar problemas, inconsistências e riscos identificados durante a documentação do backend. Cada item aponta o arquivo de origem e uma sugestão. Nenhum valor secreto é reproduzido aqui.

> **Atenção:** a lista descreve o estado do código na branch `dev` (commit `f092d09`). Corrigido um item, remova-o daqui. Itens de severidade **Alta** merecem prioridade por se tratar de um repositório open source.

Severidades: **Alta** (segurança ou perda/inconsistência de dados), **Média** (comportamento incorreto ou lacuna relevante), **Baixa** (manutenção e consistência).

## Resumo

| ID | Sev. | Área | Problema |
|----|------|------|----------|
| P-01 | Alta | Segurança | Segredos e credenciais versionados no repositório |
| P-02 | Alta | Segurança | Rotas de movimentação de estoque sem checagem de permissão |
| P-03 | Alta | Dados | Saldo de estoque gravado em `stock_balance`, mas lido de `stock_location_product` |
| P-04 | Alta | Operação | Seeds de demonstração e admin com senha fixa rodam em todo boot |
| P-05 | Média | Negócio | `checkLowStockAlerts()` nunca é executada após movimentações |
| P-06 | Média | Negócio | Transições de status da requisição não são validadas |
| P-07 | Média | Segurança | `GET /api/product-tracking` sem permissão |
| P-08 | Média | Erros | Handler de erros de banco só cobre códigos MySQL |
| P-09 | Média | Negócio | Exportação de posição de estoque é um stub |
| P-10 | Média | Negócio | Indicador `alerts` do dashboard é fixo em 0 |
| P-11 | Média | Resiliência | Falha de SMTP quebra a operação principal |
| P-12 | Média | API | `sortBy` livre vai direto para o `order` do TypeORM |
| P-13 | Média | Segurança | Política de senha mínima de 1 caractere; `/uploads` e `/api-docs` públicos |
| P-14 | Baixa | API | `restore` com `POST` em compras e requisições |
| P-15 | Baixa | API | Headers de paginação expostos mas não enviados; `X-Total-Count` ausente em alguns |
| P-16 | Baixa | Código | Uso de `any` e nomenclatura de DTOs fora do padrão do `AGENTS.md` |
| P-17 | Baixa | Tooling | Scripts e configuração de testes quebrados ou ausentes |
| P-18 | Baixa | Dependências | Dependências sem uso aparente e variáveis ignoradas |
| P-19 | Baixa | Documentação | DER (`src/infra/DER`) desatualizado |
| P-20 | Baixa | Qualidade | Sem CI, lint, helmet, rate limit, health check; testes só de `department` |
| P-21 | Baixa | Autorização | Roles/policies protegidas pelo recurso `USER`; permissões consultadas a cada requisição |
| P-22 | Baixa | Código | Duplicações (utilitários de e-mail, seeds, `Promise.all` em transação) |
| P-23 | Média | Config | Diretório padrão de uploads difere entre `server.ts` e `upload.middleware.ts` |
| P-24 | Alta | Auditoria | `system_log.user_id` nunca é preenchido (contexto criado antes da autenticação) |
| P-25 | Alta | Banco | Nenhuma migration cria as tabelas `alert`, `alert_user` e `alert_product_threshold` |
| P-26 | Média | API | `product-tracking` ignora `startDate`/`endDate` |
| P-27 | Baixa | Negócio | Compras: igualdade exata de floats nos totais e `console.log` do payload |
| P-28 | Média | Segurança | `PATCH /api/users/:id/avatar` sem permissão nem checagem de dono |
| P-29 | Média | Repositório | `.gitignore` e `.dockerignore` parecem trocados; `docs/` e `*.config.js` estão ignorados pelo git |

## Detalhes

### P-01 — Segredos e credenciais versionados
- **Onde:** `docker-compose.yaml` (variáveis `JWT_SECRET`, `SMTP_USER`, `SMTP_PASS` com valores literais) e `mailhog.auth.txt`.
- **Impacto:** em um repositório público, qualquer pessoa conhece o segredo usado para assinar JWT caso o compose seja usado como está. Isso permite forjar tokens.
- **Sugestão:** ler os valores de variáveis/`.env` não versionado, rotacionar qualquer valor já publicado e remover `mailhog.auth.txt` do controle de versão (incluindo histórico, se necessário).

### P-02 — Movimentações sem permissão
- **Onde:** `src/routes/movement.routes.ts` — `POST /api/movements/exit` e `POST /api/movements/entry` só passam pelo `authMiddleware` global. As políticas `MOVEMENT_ENTRY_CREATE` e `MOVEMENT_EXIT_CREATE` existem em `policy.seed.ts`, mas não são aplicadas.
- **Impacto:** qualquer usuário autenticado altera o saldo de estoque.
- **Sugestão:** adicionar `permissions: { resource: "MOVEMENT_ENTRY" | "MOVEMENT_EXIT", action: "CREATE" }`. Confirmar com o time se é intencional (ver `PENDENCIAS`).

### P-03 — Duas tabelas de saldo
- **Onde:** `movement.service.ts` e `purchase.service.ts` (`receivePurchase`) atualizam `stock_balance`. `stock-positioning.repository.ts` e `alert.service.ts` (`checkLowStockAlerts`) leem `stock_location_product`, que só é populada por seed.
- **Impacto:** posição de estoque, métricas e alertas de estoque mínimo não refletem as movimentações reais.
- **Sugestão:** unificar em uma única tabela (migration de dados) ou fazer as leituras usarem `stock_balance`.

### P-04 — Seeds executados em todo boot
- **Onde:** `src/infra/config/migration-manager.ts` (`migrateDatabase()`), chamado por `src/server.ts`. Cria usuário `admin@terrano.com` com senha fixa definida em `admin.seed.ts`, além de produtos, compras, requisições e logs de exemplo. `createRoleSeed` e `createAdminSeed` são chamados mais de uma vez.
- **Impacto:** em produção, a conta admin conhecida e os dados de demonstração são recriados se ausentes.
- **Sugestão:** separar seeds essenciais (roles, policies) de seeds de demonstração, executar estes só fora de produção, e exigir senha inicial por variável de ambiente.

### P-05 — Alerta de estoque mínimo inalcançável
- **Onde:** `src/services/movement.service.ts`, em `createMovementEntry` e `createMovementExit`: `return await AppDataSource.manager.transaction(...)` seguido de `await AlertService.checkLowStockAlerts()`.
- **Impacto:** a linha após o `return` nunca executa. Mesmo corrigida, ela consultaria `stock_location_product` (P-03).
- **Sugestão:** guardar o resultado da transação, chamar o alerta e só então retornar.

### P-06 — Status da requisição sem máquina de estados
- **Onde:** `updateStockRequisitionStatus` em `src/services/stock-requisition.service.ts` aceita qualquer valor de `RequisitionStatus` a partir de qualquer estado. Em `deleteStockRequisition` também não há checagem de estado.
- **Sugestão:** definir a tabela de transições válidas (ver [Negocio-Requisicoes-de-Material](Negocio-Requisicoes-de-Material)) e validá-la no service.

### P-07 — Tracking sem permissão
- **Onde:** `src/routes/product-tracking.routes.ts` não define `permissions`; a política `PRODUCT_TRACE_READ` existe no seed e não é usada.

### P-08 — Erros de banco mapeados só para MySQL
- **Onde:** `src/errors/database-error-handler.ts` (`ER_DUP_ENTRY`, `ER_NO_REFERENCED_ROW_2` etc.). O banco real é SQLite (`data-source.ts`), cujos erros têm códigos como `SQLITE_CONSTRAINT`.
- **Impacto:** violações de unicidade/FK não tratadas nos services viram `500`.
- **Sugestão:** mapear `SQLITE_CONSTRAINT*` ou validar sempre nos services.

### P-09 — Exportação é stub
- **Onde:** `exportStockReport` em `src/services/stock-positioning.service.ts` apenas retorna `true`; `POST /api/stock-positionings/export` não gera arquivo.

### P-10 — Alertas do dashboard fixos
- **Onde:** `src/services/home.service.ts` retorna `alerts: { total: 0, newCount: 0 }`.

### P-11 — E-mail inline
- **Onde:** `createStockRequisition` chama `AlertService.notifyNewMaterialRequestAlert` depois de salvar; erro de SMTP (`EmailSendError`, 502) faz a requisição responder erro apesar de a requisição já estar gravada. O mesmo vale para `forgotPassword`.
- **Sugestão:** tratar falhas de envio como não fatais e registrar em log, ou usar fila.

### P-12 — `sortBy` sem lista de permitidos
- **Onde:** repositórios como `department.repository.ts` usam `options.order = { [sortBy]: ... }` com `sortBy` string livre (`paginationFields`).
- **Impacto:** coluna inexistente gera erro do TypeORM (500).
- **Sugestão:** validar `sortBy` com `z.enum` por domínio.

### P-13 — Senhas fracas e rotas públicas
- **Onde:** `password: z.string().min(1)` em `auth.dto.ts` e `user.dto.ts`. `/uploads` (fotos de perfil) e `/api-docs` são servidos antes do `authMiddleware` em `server.ts`.
- **Sugestão:** política de senha mínima; decidir se Swagger e uploads devem ser públicos em produção.

### P-14 — Verbo de `restore`
- **Onde:** `stock-requisition.routes.ts` e `purchase.routes.ts` usam `POST` em `/:id/restore`; os demais módulos usam `PATCH`, como pede o `AGENTS.md`.

### P-15 — Headers de paginação
- **Onde:** `server.ts` expõe `X-Total-Count`, `X-Total-Pages`, `X-Page`, `X-Limit` no CORS, mas só `X-Total-Count` é enviado pelos controllers de listagem. Controllers de `auth`, `home`, `policy`, `role`, `product-tracking` e `system-log` não enviam nenhum.

### P-16 — Tipagem e nomenclatura
- **Onde:** cerca de 28 ocorrências de `any` (`purchase.service.ts` define `type CreatePurchaseBody = any`; `stock-requisition.service.ts` usa `filters: any`; `route-builder.ts`, `request-context.ts`). Services e DTOs de requisição usam o sufixo `Dto` (`CreateStockRequisitionDto`) e `registry.register("...Dto")`, contra o padrão do `AGENTS.md`.

### P-17 — Scripts e testes
- `npm run db:create` aponta para `src/infra/config/ensure-database.ts`, que não existe.
- Não há `jest.config.*` nem `ts-jest` configurado, e `tests/setup.ts` carrega `.env.test`, ausente do repositório.
- O Dockerfile não copia `uploads/` (o compose usa volume).
- `migration:generate` usa `typeorm-ts-node-commonjs` via `scripts/generate-migration.js`.

### P-18 — Dependências e variáveis
- `ts-morph`, `mysql2` e `@types/swagger-jsdoc` não têm uso visível no `src/`.
- `JWT_EXPIRES_IN` consta no `.env.example`, mas `jwt.util.ts` fixa `"1d"`.
- `FRONTEND_URL`: CORS usa padrão `http://localhost:5173`; `auth.service.ts` usa `http://localhost:3000` para o link de reset.
- O compose não define `FRONTEND_URL`.

### P-19 — DER desatualizado
- `src/infra/DER/database-structure.dbml` usa `material_request*` (hoje `stock_requisition*`), não traz `alert*`, `stock_location_product` nem `stock_requisition*`. A fonte atual são as entidades.

### P-20 — Qualidade e operação
- Sem `.github/` (CI), ESLint/Prettier, hooks, `helmet`, rate limiting ou health check. Logs de erro vão apenas para `error_log` (sem correlação de requisição). Testes: 4 specs, todos de `department`.

### P-21 — Autorização
- `roles` e `policies` usam o recurso `USER`. `requirePermission` consulta o banco (`getUserWithPermissions`) em cada requisição protegida.

### P-22 — Duplicações
- Dois utilitários de envio de e-mail (`src/utils/email.util.ts` e `src/services/email.service.ts`).
- `alert.service.ts` usa `Promise.all` com `manager.save` dentro de transação e `create` busca usuários fora do `manager`.
- `purchase.service.ts` importa `getProductById` de `product.service` (service chamando service, contra o `AGENTS.md`); `movement.service` e `stock-requisition.service` também chamam `alert.service`.

### P-23 — Diretório padrão de uploads inconsistente
- **Onde:** `src/server.ts` usa `path.resolve(__dirname, "../../uploads")` e `src/middlewares/upload.middleware.ts` usa o mesmo trecho, mas os dois arquivos estão em profundidades diferentes (`src/` e `src/middlewares/`). Sem `UPLOAD_DIR`, o arquivo é gravado em um diretório e servido por `/uploads` a partir de outro (em desenvolvimento, `server.ts` resolve para fora da raiz do repositório).
- **Sugestão:** sempre definir `UPLOAD_DIR` ou centralizar o cálculo em um único módulo.

### P-24 — Auditoria sem usuário
- **Onde:** em `src/server.ts`, `requestContextMiddleware` é registrado antes de `authMiddleware`. Ele lê `req.user?.id` no momento em que o usuário ainda não foi definido, e grava `{ userId: undefined }` no `AsyncLocalStorage` (`src/utils/request-context.ts`). `AuditSubscriber` usa esse valor.
- **Impacto:** os registros de `system_log` (e as rotas `/:id/logs`) não identificam quem fez a alteração.
- **Sugestão:** mover o `AsyncLocalStorage.run` para depois da autenticação (ou chamar `enterWith`/atualizar o store no `authMiddleware`).

### P-25 — Tabelas de alertas sem migration
- **Onde:** `src/infra/migrations/` tem 3 migrations e nenhuma cria `alert`, `alert_user` ou `alert_product_threshold`; as entidades existem desde o commit `1ecb76c` ("add alerts module"). `data-source.ts` usa `synchronize: false`.
- **Impacto (análise estática, não executada):** em um banco criado só por migrations, os endpoints `/api/alerts` falham, e `createStockRequisition` (que chama `notifyNewMaterialRequestAlert` depois de salvar) tende a responder erro, mesmo com a requisição gravada.
- **Sugestão:** gerar a migration (`npm run migration:generate -- Alerts`) e conferir se outras entidades também estão sem migration.

### P-26 — Filtros de data do rastreamento
- **Onde:** `ProductTrackingQuerySchema` define `startDate`/`endDate`, mas `product-tracking.controller.ts` chama o service só com `productId` e `product-tracking.repository.ts` não filtra por data. O campo `periodAverageCost` da resposta é igual a `averageCost`.

### P-27 — Validação de totais da compra
- **Onde:** `validatePurchaseData` em `purchase.service.ts` compara `total` com a soma de itens e pagamentos usando `!==`; valores com casas decimais (ex.: `15.075 * 10`) podem falhar por erro de ponto flutuante. A mesma função faz `console.log("Validating purchase data:", data)` com o payload.
- **Sugestão:** comparar em centavos ou com tolerância e remover o log.

### P-28 — Avatar sem autorização
- **Onde:** `src/routes/user.routes.ts` (rota `UPLOAD_AVATAR`) só tem o middleware do multer. Qualquer usuário autenticado altera a foto de outro usuário.
- **Sugestão:** exigir `USER:UPDATE` ou que `:id` seja o do usuário do token.

### P-29 — Arquivos de ignore trocados
- **Onde:** o conteúdo de `.gitignore` começa com `# Optimized .dockerignore for Node.js + React Todo App` (lista de um `.dockerignore`) e o `.dockerignore` contém uma lista mínima (`node_modules`, `dist`, `.git`, ...). Comprovado com `git check-ignore`: `docs/` (linha 29) e `*.config.js` (linha 37) são ignorados pelo git, o que explica a ausência de um `jest.config.js` versionado; `.env*` (linha 16) também é ignorado.
- **Impacto:** configurações como `jest.config.js` nunca entram no repositório, e a pasta `docs/` não é versionada. Esta Wiki deve ser publicada no repositório `.wiki.git` do GitHub, não neste.
- **Sugestão:** separar corretamente os dois arquivos e liberar `!jest.config.js`.

## Veja também
- [Divida-Tecnica-e-Melhorias](Divida-Tecnica-e-Melhorias)
- [Seguranca](Seguranca)
- [Solucao-de-Problemas](Solucao-de-Problemas)
