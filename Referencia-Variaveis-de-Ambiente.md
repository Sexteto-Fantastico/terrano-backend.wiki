# Referência: Variáveis de Ambiente

**Objetivo:** listar todas as variáveis lidas pelo código (`process.env`). Os valores de exemplo são fictícios.

| Nome | Finalidade | Obrigatória? | Padrão no código | Exemplo | Origem |
|------|------------|--------------|------------------|---------|--------|
| `PORT` | Porta HTTP | Não | `3000` | `3000` | `src/server.ts` |
| `FRONTEND_URL` | Origem permitida no CORS | Não | `http://localhost:5173` | `https://app.exemplo.com` | `src/server.ts` |
| `FRONTEND_URL` | Base do link de redefinição de senha | Não | `http://localhost:3000` | `https://app.exemplo.com` | `src/services/auth.service.ts` |
| `JWT_SECRET` | Segredo de assinatura do JWT | **Sim** (lança erro se vazio) | — | `troque-por-um-segredo-longo` | `src/utils/jwt.util.ts` |
| `JWT_EXPIRES_IN` | Consta no `.env.example`, **não é lida** (a expiração é fixa em `"1d"`) | Não | — | `1d` | `.env.example` |
| `DB_PATH` | Caminho do arquivo SQLite | Não | `database.sqlite` | `/app/data/database.sqlite` | `src/infra/config/data-source.ts` |
| `UPLOAD_DIR` | Diretório base de uploads | Não | `path.resolve(__dirname, "../../uploads")` (varia por arquivo; ver [PROBLEMAS](PROBLEMAS) P-23) | `/app/data/uploads` | `src/server.ts`, `src/middlewares/upload.middleware.ts` |
| `SMTP_HOST` | Servidor SMTP | Para enviar e-mail | — | `smtp.exemplo.com` | `src/services/email.service.ts` |
| `SMTP_PORT` | Porta SMTP | Não | `587` | `587` | idem |
| `SMTP_USER` | Usuário SMTP | Conforme servidor | — | `usuario` | idem |
| `SMTP_PASS` | Senha SMTP | Conforme servidor | — | `senha-ficticia` | idem |
| `EMAIL_FROM` | Remetente | Não | `no-reply@terrano.com.br` | `no-reply@exemplo.com` | `src/services/email.service.ts` |
| `NODE_ENV` | Definida no Dockerfile/compose (`production`); **não é lida** pelo código | Não | — | `production` | `Dockerfile` |

> **Atenção:** `FRONTEND_URL` tem dois padrões diferentes (CORS: `5173`; link de reset: `3000`). Defina-a explicitamente. O compose não a define.

> **Dica:** `src/utils/email.util.ts` também lê `SMTP_*` e `EMAIL_FROM`, mas o fluxo usado pelos services é `email.service.ts`.

O `tests/setup.ts` carrega `.env.test` (não existe no repositório).

## Veja também
- [Comecando-Instalacao-e-Execucao](Comecando-Instalacao-e-Execucao)
- [Integracoes-Externas](Integracoes-Externas)
- [Seguranca](Seguranca)
