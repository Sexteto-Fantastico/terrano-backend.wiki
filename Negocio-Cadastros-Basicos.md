# Negócio: Cadastros Básicos

**Objetivo:** regras dos cadastros de apoio: produtos, marcas, categorias, unidades, departamentos, locais de estoque e fornecedores.

Todos usam soft delete (`DELETE` inativa, `PATCH /:id/restore` reativa), listagem paginada com `activeOnly` e, na maioria, histórico em `GET /:id/logs`.

| Cadastro | Regras principais (código) |
|----------|----------------------------|
| **Produto** (`product.service.ts`) | `code` único (`409 Product code already exists`); categoria, marca e unidade de medida devem existir (`404`); `minStock`/`maxStock` opcionais, usados na posição de estoque. Restaurar produto ativo → `400` |
| **Marca** (`product-brand`) | `name` único; campo `is_active` |
| **Categoria** (`product-category`) | Hierárquica via `parent_id` |
| **Unidade de medida** (`measurement-unit`) | `name` único; símbolo e tipo são enums (ver [Banco-de-Dados-Modelo](Banco-de-Dados-Modelo)) |
| **Departamento** (`department.service.ts`) | `managerId` obrigatório na criação (usuário deve existir: `404 Manager not found`); opcional na atualização |
| **Local de estoque** (`stock-location.service.ts`) | Pode ter `address` (criado junto) |
| **Fornecedor** (`supplier.service.ts`) | `cnpj` e `email` únicos — duplicidade devolve **`400`** com mensagem em português (`Já existe um fornecedor cadastrado com este e-mail.`), e não `409`. Endereço opcional (1:1) |

> **Atenção:** as mensagens de erro não são padronizadas em idioma (inglês na maioria; português em fornecedores e em uma regra de entradas).

## Veja também
- [API-Cadastros-Basicos](API-Cadastros-Basicos)
- [Banco-de-Dados-Modelo](Banco-de-Dados-Modelo)
