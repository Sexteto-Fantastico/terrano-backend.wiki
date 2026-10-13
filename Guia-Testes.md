# Guia: Testes

**Objetivo:** descrever os testes existentes, como executá-los e como escrever novos.

## Estado atual

- Ferramentas: Jest 30, ts-jest e supertest (`package.json`).
- Existem apenas testes de integração do módulo **department** (`tests/integration/department/*.spec.ts`: create, get, update, delete).
- Estrutura: `tests/helpers` (`auth.ts`, `server.ts`, `test-app.ts`), `tests/factories`, `tests/setup.ts`.
- Não há `jest.config.*` no repositório nem `.env.test` (`tests/setup.ts` o carrega com `dotenv`). Confirme a configuração do Jest (preset `ts-jest` e `setupFilesAfterEnv` apontando para `tests/setup.ts`) antes de executar — ver [PROBLEMAS](PROBLEMAS), P-17 e [PENDENCIAS](PENDENCIAS).

```bash
npm test            # jest
npm run test:watch
npm run test:cov
```

## Como os testes funcionam

- `tests/setup.ts` inicializa `TestDataSource` (SQLite em memória, `synchronize: true`, `dropSchema: true`, entidades `*.entity`) e copia suas propriedades para `AppDataSource`, de forma que repositories usem o banco de teste. `beforeEach` chama `synchronize(true)` para limpar o schema.
- `tests/helpers/auth.ts` faz `jest.mock` do `authMiddleware` para injetar `req.user = { id: 1 }`.
- `tests/helpers/server.ts` mocka `express.application.listen`.
- `tests/helpers/test-app.ts` monta um `express()` com apenas as rotas do módulo testado (`/departments`) e o `globalErrorMiddleware`.

```ts
// tests/integration/department/create-department.spec.ts (reduzido)
import "../../helpers/auth";
import "../../helpers/server";
import request from "supertest";
import { createTestApp } from "../../helpers/test-app";

it("should create a department", async () => {
    const response = await request(createTestApp())
        .post("/departments")
        .send({ name: "TI", managerId: manager.id });
    expect(response.status).toBe(201);
});
```

## Como escrever um novo teste

1. Crie `tests/integration/<modulo>/<acao>.spec.ts`.
2. Importe `../../helpers/auth` e `../../helpers/server`.
3. Monte o app com as rotas do módulo (estenda `createTestApp`).
4. Crie os dados via `TestDataSource.getRepository(...)` em `beforeEach`.
5. Valide status e corpo; para erros, o formato é o descrito em [Arquitetura-Middlewares-e-Tratamento-de-Erros](Arquitetura-Middlewares-e-Tratamento-de-Erros).

> **Atenção:** `requirePermission` consulta usuário e role no banco; testes de rotas protegidas precisam criar o usuário `id: 1` com role e policies correspondentes (ou mockar o middleware).

> **Dica:** a cobertura é mínima; cobrir `movement.service` e `purchase.service` (regras de saldo) é o ponto de maior retorno.

## Veja também
- [Contribuindo](Contribuindo)
- [Banco-de-Dados-Migrations-e-Seeds](Banco-de-Dados-Migrations-e-Seeds)
