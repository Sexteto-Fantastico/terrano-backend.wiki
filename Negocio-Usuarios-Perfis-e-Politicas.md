# Negócio: Usuários, Perfis e Políticas

**Objetivo:** regras de usuários, roles e policies. Código: `user.service.ts`, `role.service.ts`, `policy.service.ts`, `auth.service.ts`.

## Usuários

- **Criação** (`USER:CREATE`): `username` e `email` únicos (`409`), role e departamento devem existir (`404`). CPF opcional: validado por dígitos verificadores e salvo formatado (`000.000.000-00`); inválido → `400 Invalid CPF.`. A senha é guardada com bcrypt. `requiresPasswordReset` (padrão `false`) obriga o usuário a definir nova senha no primeiro acesso.
- **Atualização:** conflito de username/e-mail → `409`; **não aceita senha** (`400 Use the dedicated password route...`). Troca de senha: `PUT /api/users/:id/password`.
- **Exclusão:** soft delete; usuário excluído não faz login. Restauração só se estiver excluído (`400 User is not deleted.`).
- **Avatar:** `PATCH /api/users/:id/avatar` (campo `avatar`, multipart); o caminho salvo é `/uploads/profiles/<hash>.<ext>`.
- **Listagem:** filtros `name`, `cpf`, `departmentId`, `roleId`; `activeOnly` (padrão `true`).

> **Atenção:** `updatedBy` é aceito no body em vários endpoints; ele não é derivado do token.

## Roles e policies

- `Role` tem nome único (`409` em duplicidade) e N:N com `Policy`.
- `POST /api/roles` aceita `policyIds` opcional; `PUT /api/roles/:id/policies` **substitui** o conjunto (mínimo 1; `404` se algum não existir).
- `GET /api/policies` lista as policies existentes. Policies são criadas só por seed.
- Tanto roles quanto policies usam o recurso `USER` para autorização.
- `GET /api/users/me/permissions` devolve as permissões do usuário logado (só exige autenticação).

## Senhas e primeiro acesso

Fluxos de login, `define-password`, `forgot-password` e `reset-password` em [Arquitetura-Autenticacao-e-Permissoes](Arquitetura-Autenticacao-e-Permissoes). `define-password` e `reset-password` limpam `requires_password_reset` e o token de reset.

## Veja também
- [API-Usuarios](API-Usuarios)
- [API-Perfis-e-Politicas](API-Perfis-e-Politicas)
