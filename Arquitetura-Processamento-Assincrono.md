# Arquitetura: Processamento Assíncrono

**Objetivo:** registrar como a aplicação lida com trabalho em segundo plano.

O backend **não possui** jobs, filas, cron, workers, eventos de domínio nem webhooks. Todo trabalho acontece dentro do ciclo da requisição.

| Necessidade | Como é feita hoje |
|-------------|-------------------|
| E-mail de redefinição de senha | `sendEmail` chamado em `forgotPassword` (`src/services/auth.service.ts`), com `await` |
| Alerta de nova requisição de material | `AlertService.notifyNewMaterialRequestAlert` em `createStockRequisition`, com `await` |
| Alerta de estoque mínimo | `AlertService.checkLowStockAlerts` — chamada que nunca é executada nas movimentações (ver [PROBLEMAS](PROBLEMAS), P-05). Pode ser disparada manualmente por `POST /api/alerts/check-low-stock` |
| Gravação de `error_log` | `save(...)` sem `await` (fire-and-forget) |

Não há retentativa nem idempotência explícitas. Falha no envio de e-mail lança `EmailSendError` (HTTP 502) na própria requisição.

> **Dica:** se for introduzir uma fila, comece pelos e-mails de alerta, para que falhas de SMTP não afetem a operação principal (ver [PROBLEMAS](PROBLEMAS), P-11).

## Veja também
- [Negocio-Alertas](Negocio-Alertas)
- [Integracoes-Externas](Integracoes-Externas)
