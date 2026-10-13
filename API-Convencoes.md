# API: Convenções

**Objetivo:** padrões comuns a todos os endpoints. Os detalhes de cada domínio estão nas páginas `API-*`.

## Base e documentação

| Item | Valor |
|------|-------|
| Prefixo | `/api` (sem versionamento na URL) |
| Formato | JSON (`Content-Type: application/json`); upload de avatar usa `multipart/form-data` |
| Swagger UI | `/api-docs` (público) |
| OpenAPI JSON | `/api-docs.json` (público) |
| Arquivos enviados | `/uploads/...` (público) |

> **Dica:** o Swagger é gerado a partir das rotas (`createRoute`) e dos schemas Zod, portanto é a referência mais fiel dos contratos de request/response. Estas páginas resumem rotas, permissões e regras; para o schema completo de um campo, consulte o Swagger ou o arquivo em `src/dtos/`.

## Autenticação

Todas as rotas, exceto `POST /api/auth/login`, `forgot-password` e `reset-password`, exigem:

```http
Authorization: Bearer <jwt>
```

Sem token ou token inválido/expirado → `401`. Falta de permissão → `403` com mensagem `Insufficient permissions: RECURSO:ACAO`. Ver [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes).

## CORS

Origem única `FRONTEND_URL` (padrão `http://localhost:5173`), `credentials: true`.

## Padrão CRUD

| Operação | Método e caminho | Sucesso |
|----------|------------------|---------|
| Criar | `POST /api/{recurso}` | `201` + objeto |
| Listar | `GET /api/{recurso}` | `200` + array |
| Buscar | `GET /api/{recurso}/:id` | `200` |
| Atualizar | `PUT /api/{recurso}/:id` | `200` |
| Excluir (soft) | `DELETE /api/{recurso}/:id` | `204` sem corpo |
| Restaurar | `PATCH /api/{recurso}/:id/restore` | `200` (exceção: `POST` em compras e requisições) |
| Histórico | `GET /api/{recurso}/:id/logs` | `200` (users, products, stock-locations, departments, product-brands, product-categories, measurement-units) |

`:id` é validado como inteiro positivo.

## Paginação, filtros e ordenação

Query params de listagem (`paginationFields` em `src/dtos/common/pagination.dto.ts`):

| Parâmetro | Tipo | Regra |
|-----------|------|-------|
| `pageIndex` | inteiro > 0 | Página (base 1) |
| `pageSize` | inteiro 1–100 | Itens por página |
| `sortBy` | string | Nome da coluna da entidade (sem lista de permitidos) |
| `sortOrder` | `asc` \| `desc` | Padrão `ASC` |
| `activeOnly` | `true` \| `false` | Em geral padrão `true`; `false` inclui registros excluídos |

Além desses, cada domínio tem filtros próprios (ex.: `name`, `categoryId`, `supplierId`).

- O total vem no header de resposta **`X-Total-Count`**; o corpo é um array simples.
- Em repositórios como o de usuários, se `pageIndex`/`pageSize` forem omitidos a listagem retorna **todos** os registros. Em requisições de material o padrão é página 1 e 10 itens.
- Os headers `X-Total-Pages`, `X-Page` e `X-Limit` são expostos no CORS, mas não são enviados.

```bash
curl -i "http://localhost:3000/api/products?pageIndex=1&pageSize=10&sortBy=name&sortOrder=asc" \
  -H "Authorization: Bearer $TOKEN"
# HTTP/1.1 200 OK
# X-Total-Count: 42
```

## Formato de erro

```json
{ "statusCode": 400, "message": "Validation failed: body.name: Product name is required", "timestamp": "2026-01-15T12:00:00.000Z", "path": "/api/products" }
```

| Status | Quando |
|--------|--------|
| 400 | Validação Zod, regra de negócio, JSON inválido |
| 401 | Token ausente/inválido; credenciais inválidas |
| 403 | Sem permissão |
| 404 | Recurso não encontrado |
| 409 | Conflito (duplicidade) |
| 500 | Erro inesperado |
| 502 | Falha ao enviar e-mail |

A validação cobre `body`, `query` e `params`; mensagens no formato `caminho: mensagem`. Detalhes em [Arquitetura-Middlewares-e-Tratamento-de-Erros](Arquitetura-Middlewares-e-Tratamento-de-Erros).

## Datas e números

Datas em ISO 8601 (`purchaseDate` aceita `YYYY-MM-DD`). Campos JSON em `camelCase`; colunas do banco em `snake_case`.

## Rate limiting e limites

Não há rate limiting. Upload de avatar: JPEG/PNG/WebP até 5 MB. Limite de body: padrão do Express.

## Veja também
- [API-Autenticacao](API-Autenticacao)
- [Seguranca](Seguranca)
