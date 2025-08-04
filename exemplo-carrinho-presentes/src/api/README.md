# Rotas de API Personalizadas

Uma Rota de API é um endpoint de API REST.

Uma Rota de API é criada em um arquivo TypeScript ou JavaScript no diretório `/src/api` da sua aplicação Medusa. O nome do arquivo deve ser `route.ts` ou `route.js`.

> Saiba mais sobre Rotas de API nesta documentação.

Por exemplo, para criar uma Rota de API `GET` em `/store/hello-world`, crie o arquivo `src/api/store/hello-world/route.ts` com o seguinte conteúdo:

```ts
import type { MedusaRequest, MedusaResponse } from "@medusajs/framework/http";

export async function GET(req: MedusaRequest, res: MedusaResponse) {
  res.json({
    message: "Hello world!",
  });
}
```

## Métodos HTTP suportados

O roteamento baseado em arquivo suporta os seguintes métodos HTTP:

- GET
- POST
- PUT
- PATCH
- DELETE
- OPTIONS
- HEAD

Você pode definir um manipulador para cada um desses métodos exportando uma função com o nome do método no arquivo `route.ts` do path.

Por exemplo:

```ts
import type { MedusaRequest, MedusaResponse } from "@medusajs/framework/http";

export async function GET(req: MedusaRequest, res: MedusaResponse) {
// Lidar com requisições GET
}

export async function POST(req: MedusaRequest, res: MedusaResponse) {
// Lidar com requisições POST
}

export async function PUT(req: MedusaRequest, res: MedusaResponse) {
// Lidar com requisições PUT
}
```

## Parâmetros

Para criar uma rota de API que aceite um parâmetro de caminho, crie um diretório dentro do caminho da rota cujo nome esteja no formato `[param]`.

Por exemplo, se você quiser definir uma rota que aceite um parâmetro `productId`, crie um arquivo chamado `/api/products/[productId]/route.ts`:

```ts
import type {
MedusaRequest,
MedusaResponse,
} from "@medusajs/framework/http"

export async function GET(req: MedusaRequest, res: MedusaResponse) {
const { productId } = req.params;

res.json({
message: `Você está procurando o produto ${productId}`
})
}
```

Para criar uma rota de API que aceite vários parâmetros de caminho, crie, dentro do caminho do arquivo, vários diretórios cujos nomes estejam no formato `[param]`.

Por exemplo, se você quiser definir uma rota que aceite os parâmetros `productId` e `variantId`, crie um arquivo chamado `/api/products/[productId]/variants/[variantId]/route.ts`.

## Usando o contêiner

O contêiner Medusa está disponível em `req.scope`. Use-o para acessar os principais serviços dos módulos e outros recursos registrados:

```ts
import type {
  MedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"

export const GET = async (
  req: MedusaRequest,
  res: MedusaResponse
) => {
  const productModuleService = req.scope.resolve("product")

  const [, count] = await productModuleService.listAndCount()

  res.json({
    count,
  })
}
```

## Middleware

Você pode aplicar middleware às suas rotas criando um arquivo chamado `/api/middlewares.ts`. Este arquivo deve exportar um objeto de configuração com o middleware que você deseja aplicar a quais rotas.

Por exemplo, se você quiser aplicar uma função de middleware personalizada à rota `/store/custom`, pode fazer isso adicionando o seguinte ao seu arquivo `/api/middlewares.ts`:

```ts
import { defineMiddlewares } from "@medusajs/framework/http"
import type {
  MedusaRequest,
  MedusaResponse,
  MedusaNextFunction,
} from "@medusajs/framework/http";

async function logger(
  req: MedusaRequest,
  res: MedusaResponse,
  next: MedusaNextFunction
) {
  console.log("Request received");
  next();
}

export default defineMiddlewares({
  routes: [
    {
      matcher: "/store/custom",
      middlewares: [logger],
    },
  ],
})
```

A propriedade `matcher` pode ser uma string ou uma expressão regular. A propriedade `middlewares` aceita uma matriz de funções de middleware.