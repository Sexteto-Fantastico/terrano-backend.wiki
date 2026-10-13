# Arquitetura: Middlewares e Tratamento de Erros

**Objetivo:** documentar os middlewares, a ordem de execução, o catálogo de erros e o formato de resposta de erro.

## Middlewares

| Middleware | Arquivo | Escopo | Função |
|-----------|---------|--------|--------|
| `cors` | `server.ts` | Global | Origem `FRONTEND_URL`, `credentials: true`, expõe `X-Total-Count`, `X-Total-Pages`, `X-Page`, `X-Limit` |
| `express.json()` | `server.ts` | Global | Parse de JSON (sem limite customizado; padrão do Express) |
| `express.static` | `server.ts` | `/uploads` | Serve arquivos enviados, sem autenticação |
| `requestContextMiddleware` | `utils/request-context.ts` | Global | Cria `AsyncLocalStorage` com `userId` |
| `authMiddleware` | `middlewares/auth.middleware.ts` | Global após `/api/auth` | Valida `Authorization: Bearer`, define `req.user = { id }` |
| `requirePermission` | `middlewares/permission.middleware.ts` | Por rota | Checa `resource:action` nas policies da role |
| `validateRequest` | `middlewares/validate.middleware.ts` | Por rota | Valida `body`, `query`, `params` com Zod e substitui pelos valores parseados |
| `uploadAvatar` | `middlewares/upload.middleware.ts` | `PATCH /users/:id/avatar` | multer: JPEG/PNG/WebP, até 5 MB, nome = hash SHA-256 |
| `globalErrorMiddleware` | `middlewares/global-error.middleware.ts` | Global (último) | Converte erros em JSON e registra em `error_log` |

```ts
// src/middlewares/permission.middleware.ts
export function requirePermission(resource: string, action: string): RequestHandler {
    return async (req, _res, next) => {
        const authReq = req as AuthenticatedRequest;
        if (!authReq.user?.id) throw new ForbiddenError("User not authenticated");
        const user = await getUserWithPermissions(authReq.user.id);
        if (!user) throw new ForbiddenError("User not found");
        const hasPermission = user.role.policies.some(
            (policy) => policy.resource === resource && policy.action === action,
        );
        if (!hasPermission) throw new ForbiddenError(`Insufficient permissions: ${resource}:${action}`);
        next();
    };
}
```

## Ordem de execução

`cors` → `json` → `/uploads` → Swagger → `requestContext` → `/api/auth/*` → `authMiddleware` → routers `/api/*` (por rota: middlewares → permissão → validação → controller) → `globalErrorMiddleware`.

No Express 5, erros lançados em handlers `async` são propagados; os controllers são ainda envolvidos por `asyncHandler`.

## Catálogo de erros (`src/errors/app-error.ts`)

| Classe | HTTP | `isOperational` | Mensagem padrão |
|--------|------|-----------------|-----------------|
| `AppError` | 400 (padrão) | `true` | — |
| `BadRequestError` | 400 | true | `Bad request` |
| `UnauthorizedError` | 401 | true | `Unauthorized` |
| `ForbiddenError` | 403 | true | `Forbidden` |
| `NotFoundError` | 404 | true | `Resource not found` |
| `ConflictError` | 409 | true | `Resource already exists` |
| `UnprocessableEntityError` | 422 | true | `Unprocessable entity` |
| `InternalServerError` | 500 | false | `Internal server error` |
| `EmailConfigurationError` | 500 | false | `Email service configuration is missing or invalid` |
| `EmailSendError` | 502 | true | `Failed to send the email via SMTP server` |

Uso: `throw new NotFoundError("Product not found")` nos services.

## Formato da resposta de erro

```json
{
  "statusCode": 404,
  "message": "Product not found",
  "timestamp": "2026-01-15T12:00:00.000Z",
  "path": "/api/products/99"
}
```

Mapeamento no `globalErrorMiddleware`, em ordem:

1. **Erro de banco** reconhecido por `handleDatabaseError` → status do erro mapeado (409 duplicidade, 400 FK/null/valor, 503 deadlock). Nível `WARN`.
2. **`AppError`** → `statusCode` da classe. Nível `WARN` (operacional) ou `ERROR`.
3. **`SyntaxError` com `body`** → `400` `Invalid JSON in request body.`
4. **Qualquer outro** → `500` `An unexpected internal error occurred.` e `console.error`. Nível `FATAL`.

Erros de validação Zod viram `BadRequestError` com mensagem `Validation failed: campo: mensagem, ...` (HTTP 400).

> **Atenção:** `handleDatabaseError` só conhece códigos **MySQL**; o banco é SQLite (ver [PROBLEMAS](PROBLEMAS), P-08). Erros de multer (tipo de arquivo inválido, arquivo grande) não são `AppError` e acabam em `500`.

Todos os erros tratados são gravados na tabela `error_log` por `DatabaseLogger` (ver [Arquitetura-Auditoria-e-Logs](Arquitetura-Auditoria-e-Logs)).

## Veja também
- [API-Convencoes](API-Convencoes)
- [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes)
