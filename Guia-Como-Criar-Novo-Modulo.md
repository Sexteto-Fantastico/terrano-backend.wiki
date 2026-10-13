# Guia: Como Criar um Novo Módulo

**Objetivo:** criar um domínio completo (entidade até rota). Exemplo hipotético: `warehouse-zone`.

## Passos

1. **Entidade** — `src/infra/entities/warehouse-zone.entity.ts`. Estenda `TerranoBaseEntity`, defina `IWarehouseZone` para o construtor e `@JoinColumn({ name: "..._id" })` em snake_case. O `data-source.ts` carrega `*.entity{.ts,.js}` automaticamente.

   ```ts
   @Entity("warehouse_zone")
   export class WarehouseZone extends TerranoBaseEntity implements IWarehouseZone {
       @Column({ type: "varchar", length: 100 })
       name: string;
   }
   ```

2. **Migration** — `npm run migration:generate -- WarehouseZone`, revise e rode (`npm run migration:run`). Lembre-se: não há `synchronize` (P-25 mostra o risco de esquecer).
3. **Endpoints** — adicione `WAREHOUSE_ZONES: { BASE: \`${API_PREFIX}/warehouse-zones\`, ...CRUD_ROUTES }` em `src/utils/constants/endpoints.ts`.
4. **DTO** — `src/dtos/warehouse-zone.dto.ts`: `CreateWarehouseZoneBodySchema`, `UpdateWarehouseZoneBodySchema`, `WarehouseZoneQuerySchema` (use `paginationFields` e `activeOnlyField`), `WarehouseZoneResponseSchema`, tipos `CreateWarehouseZoneBody`, `WarehouseZoneQuery`, `WarehouseZoneResponse` e mappers `toWarehouseZoneResponse`/`toWarehouseZoneResponseList`. Reutilize `idParamSchema`.
5. **Repository** — `src/repositories/warehouse-zone.repository.ts`: funções `getAll`, `getById` (com `withDeleted`), `save`, `softRemove`, `restore`. Modelo: `department.repository.ts`.
6. **Service** — `src/services/warehouse-zone.service.ts`: regras, erros e mapeamento para DTO. Modelo: `department.service.ts`.
7. **Controller** — `src/controllers/warehouse-zone.controller.ts`: sem `try/catch`; listagens definem `X-Total-Count`; `DELETE` responde `204`.
8. **Rotas** — `src/routes/warehouse-zone.routes.ts` com `createRoute` (tag PascalCase singular em inglês, ex.: `WarehouseZone`).
9. **Registro** — em `src/server.ts`, depois de `authMiddleware`: `app.use(Endpoints.WAREHOUSE_ZONES.BASE, warehouseZoneRoutes);`.
10. **Permissões** — policies `WAREHOUSE_ZONE_*` em `policy.seed.ts`.
11. **Logs de auditoria** (opcional) — adicione a entidade em `system-log.controller.ts` e a rota `/:id/logs`.
12. **Testes** e **documentação** (esta Wiki: `API-*`, `Negocio-*`, `Banco-de-Dados-Modelo`).

> **Dica:** copie `department` como molde — é o módulo mais enxuto e com testes.

## Veja também
- [Guia-Como-Criar-Novo-Endpoint](Guia-Como-Criar-Novo-Endpoint)
- [Arquitetura-Estrutura-de-Pastas](Arquitetura-Estrutura-de-Pastas)
