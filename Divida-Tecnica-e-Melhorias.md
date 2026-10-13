# Dívida Técnica e Melhorias

**Objetivo:** visão priorizada do que melhorar. O detalhe de cada ponto, com arquivo e sugestão, está em [PROBLEMAS](PROBLEMAS). Tom: factual, sem atribuição de culpa.

## Prioridade 1 — corrigir primeiro (segurança e integridade)

| Tema | Itens |
|------|-------|
| Segredos e seeds | P-01, P-04 |
| Autorização faltante | P-02, P-07, P-28 |
| Consistência de estoque | P-03 (duas tabelas de saldo), P-05 |
| Schema | P-25 (migration de alertas) |
| Auditoria | P-24 |

## Prioridade 2 — comportamento e contratos

P-06 (máquina de estados da requisição), P-08 (erros SQLite), P-09/P-10 (stubs), P-11 (e-mail não bloqueante), P-12 (`sortBy`), P-13 (política de senha), P-23 (uploads), P-26/P-27.

## Prioridade 3 — manutenção

P-14 a P-22 e P-29: padronização de verbos e DTOs, tipagem sem `any`, scripts/Jest, dependências sem uso, DER, ignore files.

## Melhorias sugeridas

- **Qualidade:** ESLint + Prettier, hooks de git, CI (build + testes), cobertura para `movement` e `purchase`.
- **Operação:** health check, log estruturado com request-id, `helmet`, rate limiting, backup do SQLite.
- **Arquitetura:** migrar de SQLite se for necessário escalar horizontalmente; mover e-mails para fila; mover `AsyncLocalStorage` para depois da autenticação.
- **API:** versionamento (`/api/v1`), listas de `sortBy` por domínio, headers de paginação completos, resposta de erro de validação estruturada.
- **Documentação:** regenerar o DER a partir das entidades; manter esta Wiki junto das mudanças de código.

## Veja também
- [PROBLEMAS](PROBLEMAS)
- [Contribuindo](Contribuindo)
