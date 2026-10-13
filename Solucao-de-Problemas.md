# Solução de Problemas

**Objetivo:** erros comuns ao rodar o projeto, com causa e solução. Todos derivam do código; nenhum foi reproduzido em execução.

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| `Error: JWT_SECRET environment variable is required` ao iniciar | `JWT_SECRET` vazio/ausente (`src/utils/jwt.util.ts`) | Defina no `.env` ou no ambiente do container |
| `Database initialization failed` e o processo encerra | Falha em conexão, migration ou seed (`server.ts`) | Leia o log `Migration error:`; apague o `database.sqlite` local de teste ou corrija a migration |
| Erros de `sqlite3`/`bcrypt` no `npm ci` | Binário nativo não compilou | Use Node 24.13.1; instale toolchain (`python3 make g++`) |
| `401 Bearer token missing` | Header ausente ou sem prefixo `Bearer ` | Envie `Authorization: Bearer <token>` |
| `401 Invalid or expired token` | Token expirado (1 dia) ou `JWT_SECRET` diferente do que assinou | Refaça login; mantenha o mesmo segredo entre reinícios |
| `403 Insufficient permissions: X:Y` | A role do usuário não tem a policy | Atribua em `PUT /api/roles/:id/policies` |
| `400 Validation failed: ...` | Payload não passou no Zod | Confira o schema no Swagger |
| `500` em `/api/alerts` ou ao criar requisição | Tabelas de alerta inexistentes (P-25) | Gere/rode a migration de alertas |
| Posição de estoque/alertas não refletem movimentações | Leem `stock_location_product` (P-03) | Ver [PROBLEMAS](PROBLEMAS) |
| Link do e-mail de reset aponta para porta errada | `FRONTEND_URL` não definida (padrões divergentes) | Defina `FRONTEND_URL` |
| `502`/`500` ao pedir reset de senha | SMTP indisponível ou mal configurado | Em dev, suba o MailHog (`docker compose up mailhog`) e use `SMTP_HOST=localhost`, `SMTP_PORT=1025` |
| Foto de perfil não aparece | `UPLOAD_DIR` diferente entre gravação e leitura (P-23) | Defina `UPLOAD_DIR` explicitamente |
| `npm run db:create` falha | Arquivo `ensure-database.ts` não existe | Não use; o banco é criado ao iniciar |
| `npm test` não encontra config | Sem `jest.config` (ignorado pelo git, P-29) | Crie a configuração local; ver [Guia-Testes](Guia-Testes) |
| Erro de coluna ao ordenar | `sortBy` com coluna inexistente (P-12) | Use nome de coluna válido da entidade |

> **Dica:** para qualquer `500`, consulte a tabela `error_log` (campos `path`, `method`, `stack`).

## Veja também
- [PROBLEMAS](PROBLEMAS)
- [Comecando-Instalacao-e-Execucao](Comecando-Instalacao-e-Execucao)
