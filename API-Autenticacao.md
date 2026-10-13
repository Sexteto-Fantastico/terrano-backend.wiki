# API: Autenticação

**Objetivo:** referência dos endpoints de `/api/auth`. Fonte: `src/routes/auth.routes.ts`, `auth.controller.ts`, `auth.service.ts`, `auth.dto.ts`.

| Método | Caminho | Auth | Descrição |
|--------|---------|------|-----------|
| POST | `/api/auth/login` | Pública | Login com e-mail e senha |
| POST | `/api/auth/forgot-password` | Pública | Envia link de redefinição |
| POST | `/api/auth/reset-password` | Pública | Define nova senha com token |
| POST | `/api/auth/define-password` | Bearer | Define senha do usuário logado |
| GET | `/api/auth/me` | Bearer | Perfil do usuário logado |

## POST /api/auth/login

Valida credenciais e emite um JWT de 1 dia.

- **Auth:** nenhuma.
- **Body:**

| Campo | Tipo | Obrigatório | Validação |
|-------|------|-------------|-----------|
| `email` | string | sim | e-mail válido |
| `password` | string | sim | mínimo 1 caractere |

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"usuario@exemplo.com","password":"senha-ficticia"}'
```

**Respostas**

| Status | Quando |
|--------|--------|
| 200 | Credenciais válidas |
| 400 | Body inválido |
| 401 | `Invalid credentials.` (usuário inexistente, excluído ou senha errada) |

```json
{ "token": "<jwt>", "expiresAt": "2026-01-16T12:00:00.000Z", "mustResetPassword": false }
```

Observações: `expiresAt` é calculado como agora + 24h (independente do JWT). Se `mustResetPassword` for `true`, o cliente deve chamar `define-password`.

Origem: `auth.routes.ts` → `login` (`auth.controller.ts`) → `login` (`auth.service.ts`).

## POST /api/auth/forgot-password

Gera um token de 1h e envia o e-mail com link `FRONTEND_URL/defina-sua-senha?token=...`.

- **Body:** `{ "email": "usuario@exemplo.com" }`
- **Resposta:** `200` sempre (inclusive se o e-mail não existir, para não revelar contas). Falha no SMTP → `502`/`500`.

## POST /api/auth/reset-password

- **Body:** `{ "token": "<token do e-mail>", "password": "nova-senha" }`
- **Respostas:** `200` sucesso; `400 Invalid or expired reset token.`
- Efeitos: grava novo hash, zera token e `requires_password_reset`.

## POST /api/auth/define-password

- **Auth:** Bearer (sem checagem de permissão).
- **Body:** `{ "password": "nova-senha" }`
- **Respostas:** `200`; `401`; `404 User not found.`

## GET /api/auth/me

- **Auth:** Bearer.
- **200:**

```json
{
  "id": 1, "name": "Fulano", "email": "usuario@exemplo.com", "username": "fulano",
  "role": { "id": 1, "name": "ADMIN" }, "department": { "id": 1, "name": "Compras" },
  "isActive": true, "requiresPasswordReset": false
}
```

Campos opcionais: `phone`, `cpf`.

## Veja também
- [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes)
- [API-Usuarios](API-Usuarios)
