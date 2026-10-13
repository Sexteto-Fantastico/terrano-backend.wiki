# Pendências (uso interno)

Itens a confirmar com os mantenedores. Esta página não consta na sidebar.

## Decisões de arquitetura
1. **SQLite x MySQL:** há `mysql2` e um handler de erros MySQL, mas o `data-source` é SQLite. Qual é o banco-alvo em produção?
2. **Autenticação:** a ausência de refresh token e logout é intencional? Por que as permissões são consultadas no banco a cada requisição?
3. **Duas tabelas de saldo** (`stock_balance` e `stock_location_product`): qual é a fonte de verdade?

## Regras de negócio
4. **Fluxo oficial de status** da requisição de material (transições válidas e quem executa).
5. **`POST /movements/entry|exit` sem permissão** (e `GET /product-tracking`, `PATCH /users/:id/avatar`): intencional?
6. **Recebimento de compra:** deve gravar `unit_cost` e disparar verificação de alertas? Receber parcialmente deve ser permitido?
7. **Custo médio** no rastreamento: regra desejada (ponderado de entradas?).
8. Devolução: deve validar que itens/quantidades pertencem à entrada original?

## Infra e operação
9. Ambientes (dev/homologação/produção), onde roda, processo de deploy e rollback.
10. Backup/restauração do SQLite, rotação de `JWT_SECRET`, resposta a incidentes.
11. Seeds de demonstração devem rodar em produção?
12. Monitoramento, health check e logs centralizados.

## Convenções
13. Padrão de commits e branches (hoje inferido do histórico: `feat:`/`fix:`, `feature/*`, `fix/*`, PR para `dev`).
14. Versionamento da API (`/api/v1`?).
15. Verbo de restore (`PATCH` x `POST`).
16. Configuração do Jest e `.env.test` (arquivos ignorados pelo `.gitignore`).
17. **Licença** (`package.json` diz `ISC`; não há arquivo `LICENSE`) e política de segurança (`SECURITY.md`).
18. A pasta `docs/` está no `.gitignore`: onde esta Wiki será publicada (repositório `.wiki.git`)?

## Documentação
19. O DER em `src/infra/DER` deve ser regenerado ou removido?
20. Contratos completos de request/response por rota: hoje só os endpoints com regra de negócio estão detalhados; os demais remetem ao Swagger.
