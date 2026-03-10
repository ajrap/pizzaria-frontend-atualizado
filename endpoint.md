# Endpoints - Backend Pizzaria

Lista completa dos endpoints disponíveis no backend, com método, caminho, autenticação, parâmetros e uma breve descrição.

**Usuário**
- **POST /users** — Autenticação: não — Admin: não
  - Body: `name` (string, min 3), `email` (email), `password` (string, min 6)
  - Controller: `CreateUserController`
  - Descrição: Cria um novo usuário.

- **POST /session** — Autenticação: não — Admin: não
  - Body: `email` (email), `password` (string)
  - Controller: `AuthUserController`
  - Descrição: Autentica usuário e retorna token de sessão.

- **GET /me** — Autenticação: sim
  - Query/Body: nenhum
  - Controller: `DetailUserController`
  - Descrição: Retorna os dados do usuário autenticado.

**Categoria**
- **POST /category** — Autenticação: sim — Admin: sim
  - Body: `name` (string, min 2)
  - Controller: `CreateCategoryController`
  - Descrição: Cria uma nova categoria de produto.

- **GET /category** — Autenticação: sim
  - Controller: `ListCategoryController`
  - Descrição: Lista todas as categorias.

**Produto**
- **POST /product** — Autenticação: sim — Admin: sim
  - Multipart (upload): `file` (opcional/arquivo)
  - Body: `name` (string), `price` (string), `description` (string), `category_id` (string)
  - Controller: `CreateProductController`
  - Descrição: Cria um produto (com upload de imagem opcional).

- **GET /category/product** — Autenticação: sim
  - Query: `category_id` (string)
  - Controller: `ListProductByCategoryController`
  - Descrição: Lista produtos filtrados por ID de categoria.

- **GET /products** — Autenticação: sim
  - Query: `disabled` (string, opcional)
  - Controller: `ListProductController`
  - Descrição: Lista produtos (suporta filtro por `disabled`).

- **DELETE /product** — Autenticação: sim — Admin: sim
  - Query: `product_id` (string)
  - Controller: `DeleteProductController`
  - Descrição: Remove (soft-delete/atualiza) um produto pelo ID.

**Pedido (Order)**
- **POST /order** — Autenticação: sim
  - Body: `table` (number, inteiro, positivo), `name` (string, opcional)
  - Controller: `CreateOrderController`
  - Descrição: Cria um novo pedido (mesa e nome opcional).

- **DELETE /order** — Autenticação: sim
  - Query: `order_id` (string)
  - Controller: `DeleteOrderController`
  - Descrição: Deleta um pedido pelo ID.

- **GET /orders** — Autenticação: sim
  - Query: `draft` (boolean, opcional; `false` retorna pedidos em produção)
  - Controller: `ListOrdersController`
  - Descrição: Lista pedidos (por padrão, apenas pedidos em produção).

- **POST /order/add** — Autenticação: sim
  - Body: `order_id` (string), `product_id` (string), `amount` (number inteiro positivo)
  - Controller: `AddItemController`
  - Descrição: Adiciona um item a um pedido.

- **DELETE /order/remove** — Autenticação: sim
  - Query: `item_id` (string)
  - Controller: `RemoveItemController`
  - Descrição: Remove um item do pedido pelo `item_id`.

- **GET /order/detail** — Autenticação: sim
  - Query: `order_id` (string)
  - Controller: `DetailOrderController`
  - Descrição: Recupera detalhes de um pedido (itens, status, etc.).

- **PUT /order/send** — Autenticação: sim
  - Body: `order_id` (string), `name` (string)
  - Controller: `SendOrderController`
  - Descrição: Marca o pedido como enviado/registrado para produção.

- **PUT /order/finish** — Autenticação: sim
  - Body: `order_id` (string)
  - Controller: `FinishOrderController`
  - Descrição: Marca o pedido como finalizado/entregue.


---

Referências rápidas (frontend):
- Base URL da API: `NEXT_PUBLIC_API_URL` (usado em `src/lib/api.ts`).
- Cliente HTTP: `src/lib/api.ts` (função `apiClient`).
- Autenticação / token: `src/lib/auth.ts`.
- Tipos de dados usados pelo frontend: `src/lib/types.ts`.
- Chamadas às APIs: `src/actions/*`

Se quiser, posso adicionar exemplos de requisição (JSON de body), exemplos de resposta e códigos HTTP.