# Terrano Backend

**Objetivo:** documentação técnica do backend do **Terrano**, sistema de gerenciamento de almoxarifado (cadastros, compras, movimentações de estoque, requisições de material, alertas). O público é quem contribui com o projeto open source e quem integra com a API (inclusive o front-end).

Repositório: `Sexteto-Fantastico/terrano-backend`. Branch de desenvolvimento: `dev`.

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Runtime | Node.js 24.13.1, TypeScript |
| Framework | Express 5 |
| Banco / ORM | SQLite + TypeORM 0.3 |
| Validação / docs | Zod 4 + `@asteasolutions/zod-to-openapi` + Swagger UI |
| Auth | JWT (`jsonwebtoken`), bcrypt |
| E-mail / upload | nodemailer, multer |
| Testes | Jest, supertest |

## Contexto

```mermaid
flowchart LR
    FE[Front-end] -->|HTTPS + Bearer JWT| API[Terrano API\nExpress 5]
    API --> DB[(SQLite)]
    API --> FS[[uploads/]]
    API -->|SMTP| MAIL[Servidor de e-mail / MailHog]
    DEV[Desenvolvedor] -->|/api-docs| API
```

## Como usar esta documentação

- Começando? Leia [Comecando-Instalacao-e-Execucao](Comecando-Instalacao-e-Execucao) e [Arquitetura-Visao-Geral](Arquitetura-Visao-Geral).
- Integrando com a API? [API-Convencoes](API-Convencoes) e o Swagger em `/api-docs`.
- Vai contribuir? [Contribuindo](Contribuindo) e [PROBLEMAS](PROBLEMAS).

> **Atenção:** esta Wiki foi escrita a partir do código da branch `dev`. Em divergência, o código vence; abra um PR corrigindo a página.

## Índice

- **Início:** [Comecando-Instalacao-e-Execucao](Comecando-Instalacao-e-Execucao)
- **Arquitetura:** [Visão Geral](Arquitetura-Visao-Geral) · [Estrutura de Pastas](Arquitetura-Estrutura-de-Pastas) · [Middlewares e Erros](Arquitetura-Middlewares-e-Tratamento-de-Erros) · [Autenticação e Permissões](Arquitetura-Autenticacao-e-Permissoes) · [Auditoria e Logs](Arquitetura-Auditoria-e-Logs) · [Processamento Assíncrono](Arquitetura-Processamento-Assincrono)
- **Banco de dados:** [Modelo](Banco-de-Dados-Modelo) · [Migrations e Seeds](Banco-de-Dados-Migrations-e-Seeds)
- **Negócio:** [Usuários e Perfis](Negocio-Usuarios-Perfis-e-Politicas) · [Cadastros](Negocio-Cadastros-Basicos) · [Compras](Negocio-Compras) · [Movimentações](Negocio-Movimentacoes-de-Estoque) · [Requisições](Negocio-Requisicoes-de-Material) · [Alertas](Negocio-Alertas) · [Relatórios](Negocio-Relatorios-e-Dashboard)
- **API:** [Convenções](API-Convencoes) e uma página por domínio (ver barra lateral)
- **Guias:** [Testes](Guia-Testes) · [Novo Endpoint](Guia-Como-Criar-Novo-Endpoint) · [Novo Módulo](Guia-Como-Criar-Novo-Modulo)
- **Referência:** [Variáveis de Ambiente](Referencia-Variaveis-de-Ambiente) · [Scripts](Referencia-Scripts) · [Glossário](Glossario)
- **Operação:** [Build e Deploy](Build-e-Deploy) · [Segurança](Seguranca) · [Integrações](Integracoes-Externas)
- **Projeto:** [Contribuindo](Contribuindo) · [Dívida Técnica](Divida-Tecnica-e-Melhorias) · [PROBLEMAS](PROBLEMAS) · [Solução de Problemas](Solucao-de-Problemas)
