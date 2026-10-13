# API: Cadastros Básicos

**Objetivo:** rotas dos cadastros de apoio. Todos seguem o padrão CRUD de [API-Convencoes](API-Convencoes); aqui estão os caminhos, permissões e particularidades. Regras em [Negocio-Cadastros-Basicos](Negocio-Cadastros-Basicos). Contratos completos: Swagger (`/api-docs`) ou `src/dtos/*.dto.ts`.

## Rotas por recurso

Para cada recurso, as permissões são `RECURSO:CREATE` (POST), `RECURSO:READ` (GET, GET `/:id`, GET `/:id/logs`), `RECURSO:UPDATE` (PUT e restore) e `RECURSO:DELETE` (DELETE).

| Base | Recurso (permissão) | Extras |
|------|---------------------|--------|
| `/api/products` | `PRODUCT` | `/:id/logs`, restore `PATCH` |
| `/api/product-brands` | `PRODUCT_BRAND` | `/:id/logs` |
| `/api/product-categories` | `PRODUCT_CATEGORY` | `/:id/logs` |
| `/api/measurement-units` | `MEASUREMENT_UNIT` | `/:id/logs` |
| `/api/departments` | `DEPARTMENT` | `/:id/logs` |
| `/api/stock-locations` | `STOCK_LOCATION` | `/:id/logs`; aceita `address` |
| `/api/suppliers` | `SUPPLIER` | sem `/:id/logs`; aceita `address` |

Rotas de cada base: `POST /`, `GET /`, `GET /:id`, `PUT /:id`, `DELETE /:id`, `PATCH /:id/restore`.

## Produtos

Filtros de listagem: `name`, `code`, `brandId`, `categoryId`, `activeOnly`, paginação/ordenação.

`POST /api/products`:

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| `name`, `code` | string | sim |
| `categoryId`, `brandId`, `measurementUnitId` | int | sim |
| `description` | string | não |
| `minStock`, `maxStock` | int ≥ 0 | não |

```json
{ "name": "Vergalhão 12mm", "code": "PROD-001", "categoryId": 1, "brandId": 1, "measurementUnitId": 1, "minStock": 10, "maxStock": 100 }
```

Respostas: `201` produto (com `category`, `brand`, `measurementUnit` aninhados); `404` referência inexistente; `409 Product code already exists`.

## Departamentos

`POST` exige `name` e `managerId` (usuário existente). `PUT` aceita campos opcionais.

## Fornecedores

Campos: `corporateName`, `tradeName`, `cnpj`, `email`, `phone` e `address` opcional (`street`, `number`, `neighborhood`, `city`, `state`, `country`, `complement`). Duplicidade de CNPJ/e-mail → `400`.

## Locais de estoque

Corpo com `name`, `description` e `address` opcional (mesmos campos acima).

## Respostas comuns

`201` criação, `200` leitura/atualização/restore, `204` exclusão, `400` validação/restore de registro ativo, `401`, `403`, `404`.

## Veja também
- [API-Convencoes](API-Convencoes)
- [Banco-de-Dados-Modelo](Banco-de-Dados-Modelo)
