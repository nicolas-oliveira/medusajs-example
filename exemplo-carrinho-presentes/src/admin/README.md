# Personalizações do Administrador

Você pode estender o Administrador do Medusa para adicionar widgets e novas páginas. Suas personalizações interagem com as rotas da API para fornecer aos comerciantes funcionalidades personalizadas.

> Saiba mais sobre Extensões do Administrador nesta documentação (https://docs.medusajs.com/learn/fundamentals/admin).

## Exemplo: Criar um Widget

Um widget é um componente React que pode ser inserido em uma página existente no painel do administrador.

Por exemplo, crie o arquivo `src/admin/widgets/product-widget.tsx` com o seguinte conteúdo:

```tsx title="src/admin/widgets/product-widget.tsx"
import { defineWidgetConfig } from "@medusajs/admin-sdk"

// O widget
const ProductWidget = () => {
return (
		<div>
			<h2>Widget do Produto</h2>
		</div>
)
}

// As configurações do widget
export const config = defineWidgetConfig({
zone: "product.details.after",
})

export default ProductWidget
```

Isso insere um widget com o texto “Widget do Produto” no final da página de detalhes do produto.