# Integrações Externas

**Objetivo:** listar serviços externos usados pelo backend.

| Integração | Finalidade | Onde | Configuração |
|-----------|------------|------|--------------|
| **SMTP** (nodemailer) | E-mails de redefinição de senha e alertas | `src/services/email.service.ts`; templates em `src/types/email/` | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM` |
| **MailHog** | SMTP de desenvolvimento (captura e-mails) | `docker-compose.yaml` | UI em `http://localhost:8025` |
| **Sistema de arquivos local** | Fotos de perfil | `src/middlewares/upload.middleware.ts` | `UPLOAD_DIR` |

Não há APIs de terceiros, mensageria, webhooks nem storage em nuvem.

## E-mail

`createEmailSender` recebe um `transporter` e o remetente e expõe `sendEmail({ to, template })`; o transporter usa `secure: false` (porta 587 com STARTTLS ou 1025 no MailHog). Falhas lançam `EmailSendError` (502); transporter/remetente ausentes lançam `EmailConfigurationError` (500).

E-mails enviados: redefinição de senha (`reset-password.template.ts`, link `FRONTEND_URL/defina-sua-senha?token=...`), alerta de estoque mínimo e nova requisição de material (textos em português montados em `alert.service.ts`).

> **Atenção:** o envio é síncrono e uma falha afeta a requisição (P-11). Há também `src/utils/email.util.ts`, uma segunda implementação de envio.

## Veja também
- [Referencia-Variaveis-de-Ambiente](Referencia-Variaveis-de-Ambiente)
- [Negocio-Alertas](Negocio-Alertas)
