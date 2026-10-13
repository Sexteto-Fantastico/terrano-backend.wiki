# Segurança

**Objetivo:** práticas adotadas, lacunas e cuidados para quem contribui. Detalhes das lacunas em [PROBLEMAS](PROBLEMAS).

## Controles existentes

| Tema | Implementação |
|------|---------------|
| Autenticação | JWT HS256 (`jsonwebtoken`), segredo obrigatório em `JWT_SECRET`, expiração 1 dia |
| Senhas | bcrypt (10 rounds); `password` nunca retorna nos DTOs de usuário |
| Autorização | `requirePermission(resource, action)` por rota, com policies por role |
| Validação de entrada | Zod em `body`, `query`, `params` (`validateRequest`) |
| Injeção SQL | TypeORM com parâmetros; `LIKE` com bind; **atenção** a `sortBy` livre (P-12) |
| Upload | Somente JPEG/PNG/WebP, 5 MB, nome aleatório (SHA-256) |
| Reset de senha | Token aleatório de 32 bytes, validade 1 hora; resposta não revela se o e-mail existe |
| CORS | Origem única configurável, `credentials: true` |
| Erros | Respostas 500 genéricas (sem stack); stack só em `error_log` |
| Soft delete | Usuário excluído não faz login |

## Lacunas conhecidas

- Segredos versionados em `docker-compose.yaml` e `mailhog.auth.txt` (P-01).
- `POST /movements/*`, `GET /product-tracking` e `PATCH /users/:id/avatar` sem autorização adequada (P-02, P-07, P-28).
- Conta admin e dados de demonstração criados em todo boot (P-04).
- Sem `helmet`, rate limiting, limite explícito de body, política de senha, bloqueio por tentativas, refresh/revogação de token.
- `/api-docs` e `/uploads` públicos.
- Token de reset de senha guardado em texto no banco.
- O CPF é um dado pessoal armazenado em texto (`user.cpf`); não há tratamento específico de LGPD no código (consentimento, anonimização, exclusão definitiva).

## Cuidados ao contribuir

- Nunca versione `.env`, bancos `.sqlite` ou uploads (`.dockerignore` e `.gitignore` ajudam, confira).
- Toda rota nova deve declarar `permissions`.
- Não registre senhas, tokens ou payloads sensíveis em log (note que `purchase.service.ts` faz `console.log` do payload, P-27).
- Para vulnerabilidades, não há política publicada (`SECURITY.md` ausente); veja [PENDENCIAS](PENDENCIAS).

## Veja também
- [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes)
- [Build-e-Deploy](Build-e-Deploy)
