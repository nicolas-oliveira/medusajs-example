# Script CLI Personalizado

Um script CLI personalizado é uma função a ser executada por meio da ferramenta CLI do Medusa. Isso é útil ao criar ferramentas personalizadas do Medusa para serem executadas como uma ferramenta CLI.

> Saiba mais sobre scripts CLI personalizados nesta documentação (https://docs.medusajs.com/learn/fundamentals/custom-cli-scripts).

## Como criar um script CLI personalizado?

Para criar um script CLI personalizado, crie um arquivo TypeScript ou JavaScript no diretório `src/scripts`. O arquivo deve exportar uma função por padrão.

Por exemplo, crie o arquivo `src/scripts/my-script.ts` com o seguinte conteúdo:

```ts title="src/scripts/my-script.ts"
import { 
  ExecArgs,
} from "@medusajs/framework/types"

export default async function myScript ({
  container
}: ExecArgs) {
  const productModuleService = container.resolve("product")

  const [, count] = await productModuleService.listAndCountProducts()

  console.log(`You have ${count} product(s)`)
}
```


A função recebe como parâmetro um objeto com a propriedade `container`, que é uma instância do Contêiner Medusa. Use-o para resolver recursos em sua aplicação Medusa.

---

## Como executar um script CLI personalizado?

Para executar o script CLI personalizado, execute o comando `exec`:

```bash
npx medusa exec ./src/scripts/my-script.ts
```

---

## Argumentos do Script CLI Personalizado

Seu script pode aceitar argumentos da linha de comando. Os argumentos são passados para o parâmetro de objeto da função na propriedade `args`.

Por exemplo:

```ts
import { ExecArgs } from "@medusajs/framework/types"

export default async function myScript ({
  args
}: ExecArgs) {
  console.log(`The arguments you passed: ${args}`)
}
```

Em seguida, passe os argumentos no comando `exec` após o caminho do arquivo:

```bash
npx medusa exec ./src/scripts/my-script.ts arg1 arg2
```