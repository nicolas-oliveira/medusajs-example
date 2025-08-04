# Links de Módulo

Um link de módulo forma uma associação entre dois modelos de dados de módulos diferentes, mantendo o isolamento do módulo.

> Saiba mais sobre links nesta documentação.

Por exemplo:

```ts
import BlogModule from "../modules/blog"
import ProductModule from "@medusajs/medusa/product"
import { defineLink } from "@medusajs/framework/utils"

export default defineLink(
  ProductModule.linkable.product,
  BlogModule.linkable.post
)
```

Isso define um link entre o modelo de dados `product` do Módulo de Produto e o modelo de dados `post` do Módulo de Blog (módulo personalizado).

Em seguida, no aplicativo Medusa, execute o seguinte comando para sincronizar os links com o banco de dados:

```bash
npx medusa db:migrate
```