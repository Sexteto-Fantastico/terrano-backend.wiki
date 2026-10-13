# Guia: Como Criar um Novo Endpoint

**Objetivo:** passo a passo para adicionar um endpoint seguindo os padrões do projeto (`AGENTS.md`). Exemplo: `PATCH /api/stock-requisitions/:id/status`.

## 1. Caminho em `Endpoints`

```ts
// src/utils/constants/endpoints.ts
STOCK_REQUISITIONS: {
    BASE: `${API_PREFIX}/stock-requisitions`,
    ...CRUD_ROUTES,
    UPDATE_STATUS: "/:id/status",
},
```

## 2. DTO (schema Zod + tipo)

Em `src/dtos/<dominio>.dto.ts`, registre o schema (nome sem sufixo `Dto`, conforme `AGENTS.md`) e exporte o tipo inferido:

```ts
// adaptado: o original registra "UpdateStockRequisitionStatusDto"
export const UpdateStockRequisitionStatusBodySchema = registry.register(
    "UpdateStockRequisitionStatusBody",
    z.object({
        status: z.nativeEnum(RequisitionStatus),
        changeJustification: z.string().optional(),
    })
);
```

> **Atenção:** o código existente ainda usa `registry.register("...Dto")` em alguns pontos; para novos DTOs siga o `AGENTS.md`.

## 3. Repository

Função `async` que recebe filtros e retorna entidades:

```ts
// src/repositories/department.repository.ts (padrão)
async function getAllDepartments(filters: DepartmentQuery = {}): Promise<[Department[], number]> { ... }
```

## 4. Service

Função `async` que valida regras, lança `NotFoundError`/`BadRequestError`/`ConflictError` e devolve DTO via mapper (`toXxxResponse`). Não chame outros services (use repositories).

## 5. Controller

Sem `try/catch`; usa dados já validados:

```ts
// src/controllers/stock-requisition.controller.ts
async function updateStockRequisitionStatus(req: Request, res: Response) {
    const requisition = await StockRequisitionService.updateStockRequisitionStatus(
        Number(req.params.id),
        req.body
    );
    return res.status(200).json(requisition);
}
```

## 6. Rota com `createRoute`

```ts
// src/routes/stock-requisition.routes.ts (reduzido)
createRoute(router, {
    method: HttpMethod.PATCH,
    path: Endpoints.STOCK_REQUISITIONS.UPDATE_STATUS,
    basePath: Endpoints.STOCK_REQUISITIONS.BASE,
    tags: ["Stock Requisitions"],
    summary: "Update stock requisition status",
    request: {
        params: stockRequisitionIdSchema.shape.params,
        body: { content: { [ContentType.JSON]: { schema: UpdateStockRequisitionStatusBodySchema } } }
    },
    responses: { 200: { description: "The updated stock requisition" }, 404: { description: "Stock requisition not found" } },
    permissions: { resource: "MATERIAL_REQUESTS_MANAGEMENT", action: "UPDATE" },
}, updateStockRequisitionStatus);
```

`createRoute` registra o OpenAPI, aplica permissão e validação Zod e envolve o controller em `asyncHandler`.

## 7. Permissões

Use `permissions: { resource, action }`. Se for um recurso novo, adicione as policies em `src/infra/seeds/policy.seed.ts` (o seed concede tudo ao `ADMIN`).

## 8. Checklist

- [ ] Status code: `POST` 201, `GET`/`PUT`/`PATCH` 200, `DELETE` 204 (restore com `PATCH`).
- [ ] `permissions` definido (não repita P-02/P-07).
- [ ] Erros via classes de `src/errors/`.
- [ ] Teste em `tests/integration/`.
- [ ] Rota aparece em `/api-docs`.
- [ ] Atualizou a página `API-*` correspondente nesta Wiki.

## Veja também
- [Guia-Como-Criar-Novo-Modulo](Guia-Como-Criar-Novo-Modulo)
- [Arquitetura-Visao-Geral](Arquitetura-Visao-Geral)
