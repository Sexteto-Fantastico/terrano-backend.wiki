# Contribuindo

**Objetivo:** como propor mudanças neste projeto open source. Pontos marcados como "a confirmar" não estão formalizados no repositório.

## Antes de começar

1. Configure o ambiente: [Comecando-Instalacao-e-Execucao](Comecando-Instalacao-e-Execucao).
2. Leia as regras do `AGENTS.md` (raiz e por camada: `src/controllers`, `services`, `repositories`, `routes`, `dtos`, `infra/entities`) e [Arquitetura-Estrutura-de-Pastas](Arquitetura-Estrutura-de-Pastas).
3. Consulte [PROBLEMAS](PROBLEMAS) para evitar duplicar trabalho e escolher itens para corrigir.

## Regras de código (resumo)

- Código, comentários e logs em **inglês**; arquivos `kebab-case`.
- Sem `any`; DTOs com Zod; controllers/services/repositories como funções.
- Erros com as classes de `src/errors/`; sem `try/catch` para montar `res.status`.
- Toda rota com `createRoute` e `permissions`.
- Mudou o schema? Gere e inclua a migration.

## Fluxo de branches e PR

Observado no histórico do git (a confirmar com os mantenedores):

- Branch base: `dev`.
- Branches de trabalho: `feature/<nome>` e `fix/<nome>` (ex.: `feature/alerts`, `fix/stock-requisition`).
- Pull requests mesclados em `dev` (ex.: "Merge pull request #64 from Sexteto-Fantastico/feature/alerts").
- Mensagens de commit: prefixos `feat:` e `fix:` (alguns commits usam `feature:`).

## Definição de pronto (sugestão)

- [ ] Compila (`npm run build`).
- [ ] Testes novos/ajustados passando (`npm test`).
- [ ] Migration incluída e revertível, se houver mudança de schema.
- [ ] Endpoint visível no Swagger, com permissões.
- [ ] Wiki atualizada (`API-*`, `Negocio-*`, `Banco-de-Dados-Modelo`) quando o comportamento mudar.
- [ ] Nenhum segredo, `.env`, `.sqlite` ou upload no commit.

> **Atenção:** não há lint, formatação automática, hooks de git nem CI. Revise manualmente os pontos acima.

## Veja também
- [Guia-Como-Criar-Novo-Endpoint](Guia-Como-Criar-Novo-Endpoint)
- [Guia-Testes](Guia-Testes)
- [Divida-Tecnica-e-Melhorias](Divida-Tecnica-e-Melhorias)
