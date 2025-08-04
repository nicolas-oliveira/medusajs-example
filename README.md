# 🎁 Exemplo Carrinho de Presentes - MedusaJS

Um exemplo completo de e-commerce especializado em carrinho de presentes, construído com MedusaJS e Next.js, demonstrando funcionalidades avançadas para gifting e personalização de produtos.

## 🏗️ Arquitetura do Projeto

```mermaid
graph TB
    subgraph "Frontend - Storefront"
        A[Next.js Storefront :3000]
        B[Componentes de UI]
        C[Páginas de Produto]
        D[Sistema de Carrinho]
    end

    subgraph "Backend - Medusa Server"
        E[Medusa API :9000]
        F[Admin Dashboard :7001]
        G[Plugins Customizados]
        H[Gift Cart Logic]
    end

    subgraph "Database"
        I[PostgreSQL/SQLite]
        J[Produtos]
        K[Pedidos]
        L[Gift Metadata]
    end

    subgraph "Integrações"
        M[Sistema de Pagamento]
        N[Email Service]
        O[Gift Card Provider]
    end

    A --> E
    F --> E
    E --> I
    E --> M
    E --> N
    E --> O
    G --> H

    style A fill:#0070f3
    style E fill:#7c3aed
    style I fill:#336791
    style H fill:#ff6b6b
```

## 🎯 Fluxo do Carrinho de Presentes

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Storefront
    participant M as Medusa API
    participant D as Database
    participant E as Email Service

    C->>S: Seleciona produto como presente
    S->>M: POST /gift-products
    M->>D: Salva informações do presente

    C->>S: Adiciona mensagem personalizada
    S->>M: PUT /cart/gift-message
    M->>D: Atualiza metadata do carrinho

    C->>S: Informa dados do destinatário
    S->>M: POST /gift-recipient
    M->>D: Salva dados do destinatário

    C->>S: Finaliza compra
    S->>M: POST /checkout/gift
    M->>D: Cria pedido com gift flag
    M->>E: Envia notificação para destinatário
    E-->>C: Confirmação de envio
```

## 🎁 Funcionalidades do Sistema de Presentes

```mermaid
mindmap
  root((Sistema de Presentes))
    Seleção de Produtos
      Catálogo de Presentes
      Filtros por Ocasião
      Produtos Recomendados
      Preços Especiais
    Personalização
      Mensagem Personalizada
      Embalagem Especial
      Data de Entrega
      Cartão Virtual
    Destinatário
      Dados do Presenteado
      Endereço de Entrega
      Notificação por Email
      Histórico de Presentes
    Checkout
      Pagamento Seguro
      Opções de Entrega
      Confirmação Visual
      Rastreamento
```

## 🔄 Estados do Carrinho de Presentes

```mermaid
stateDiagram-v2
    [*] --> Vazio: Novo Carrinho
    Vazio --> ComItens: Adicionar Produto
    ComItens --> Gift: Marcar como Presente

    state Gift {
        [*] --> SelecionandoProduto
        SelecionandoProduto --> PersonalizandoMensagem
        PersonalizandoMensagem --> InformandoDestinatario
        InformandoDestinatario --> EscolhendoEmbalagem
        EscolhendoEmbalagem --> DefinindoEntrega
    }

    Gift --> Checkout: Finalizar Presente
    ComItens --> Checkout: Checkout Normal

    state Checkout {
        [*] --> Pagamento
        Pagamento --> Processando
        Processando --> Confirmado
    }

    Confirmado --> EmailEnviado: Presente
    Confirmado --> Finalizado: Compra Normal
    EmailEnviado --> Finalizado
    Finalizado --> [*]
```

## 📁 Estrutura do Projeto

```
medusajs-example/
├── exemplo-carrinho-presentes/           # Backend Medusa
│   ├── src/
│   │   ├── api/                          # API Routes customizadas
│   │   ├── models/                       # Modelos de dados
│   │   ├── services/                     # Serviços personalizados
│   │   │   ├── gift-service.ts          # Lógica de presentes
│   │   │   └── email-service.ts         # Serviço de email
│   │   ├── subscribers/                  # Event listeners
│   │   └── migrations/                   # Migrations do banco
│   ├── medusa-config.js                 # Configuração do Medusa
│   └── package.json
│
└── exemplo-carrinho-presentes-storefront/ # Frontend Next.js
    ├── src/
    │   ├── app/                          # App Router Next.js
    │   ├── components/                   # Componentes React
    │   │   ├── gift/                    # Componentes de presente
    │   │   ├── cart/                    # Componentes do carrinho
    │   │   └── ui/                      # Componentes de UI
    │   ├── lib/                         # Utilitários
    │   │   ├── medusa-client.ts        # Cliente Medusa
    │   │   └── gift-utils.ts           # Utilitários de presente
    │   └── types/                       # Tipos TypeScript
    └── package.json
```

## 🚀 Instalação e Configuração

### Pré-requisitos

- Node.js 18+
- PostgreSQL ou SQLite
- Yarn ou npm

### 1. Backend (Medusa Server)

```bash
# Navegue para a pasta do backend
cd exemplo-carrinho-presentes

# Instale as dependências
yarn install

# Configure o banco de dados
yarn build
yarn seed

# Inicie o servidor
yarn dev
```

O servidor estará disponível em:

- **API**: http://localhost:9000
- **Admin**: http://localhost:7001

### 2. Frontend (Storefront)

```bash
# Navegue para a pasta do frontend
cd exemplo-carrinho-presentes-storefront

# Instale as dependências
yarn install

# Configure as variáveis de ambiente
cp .env.template .env.local

# Inicie o desenvolvimento
yarn dev
```

O storefront estará disponível em: http://localhost:3000

### 3. Variáveis de Ambiente

#### Backend (.env)

```env
DATABASE_URL=postgres://username:password@localhost:5432/medusa_gift_store
MEDUSA_ADMIN_ONBOARDING_TYPE=default
STORE_CORS=http://localhost:8000,http://localhost:3000
ADMIN_CORS=http://localhost:3000,http://localhost:7001

# Email Configuration
SENDGRID_API_KEY=your_sendgrid_api_key
SENDGRID_FROM=your_email@domain.com

# Payment
STRIPE_API_KEY=sk_test_your_stripe_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret
```

#### Frontend (.env.local)

```env
NEXT_PUBLIC_MEDUSA_BACKEND_URL=http://localhost:9000
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_key
NEXT_PUBLIC_DEFAULT_REGION=us
```

## 🎁 Funcionalidades Específicas de Presentes

### Backend Features

- **Gift Service**: Gerenciamento de lógica de presentes
- **Email Notifications**: Notificações automáticas para destinatários
- **Gift Metadata**: Armazenamento de informações personalizadas
- **Special Pricing**: Preços especiais para produtos presente
- **Gift Wrapping**: Sistema de embalagens especiais

### Frontend Features

- **Gift Product Selection**: Interface para seleção de presentes
- **Custom Gift Messages**: Editor de mensagens personalizadas
- **Recipient Management**: Gerenciamento de dados do destinatário
- **Gift Preview**: Visualização prévia do presente
- **Delivery Scheduling**: Agendamento de entrega

## 🛒 Como Usar o Sistema de Presentes

### 1. Selecionando um Presente

```typescript
// Exemplo de uso da API
const giftProduct = await medusa.products.retrieve(productId, {
  expand: "gift_options,variants"
});

const addToCartAsGift = await medusa.carts.lineItems.create(cartId, {
  variant_id: variantId,
  quantity: 1,
  metadata: {
    is_gift: true,
    gift_message: "Feliz Aniversário!",
    recipient_name: "João Silva",
    recipient_email: "joao@email.com"
  }
});
```

### 2. Configurando a Entrega

```typescript
// Configurar entrega do presente
const updateGiftDelivery = await medusa.carts.update(cartId, {
  shipping_address: recipientAddress,
  metadata: {
    delivery_date: "2024-12-25",
    delivery_instructions: "Entregar pela manhã",
    gift_wrap: "christmas_theme"
  }
});
```

## 🎨 Personalização

### Adicionando Novos Tipos de Presente

1. **Modelo de Dados**:

```typescript
// src/models/gift-type.ts
export class GiftType extends BaseEntity {
  @Column()
  name: string;

  @Column()
  description: string;

  @Column()
  wrap_style: string;
}
```

2. **Serviço Personalizado**:

```typescript
// src/services/gift-service.ts
class GiftService extends TransactionBaseService {
  async createGiftOrder(giftData: GiftOrderData) {
    // Lógica personalizada para presentes
  }
}
```

## 🔧 Scripts Disponíveis

### Backend

```bash
yarn dev          # Inicia servidor em desenvolvimento
yarn build        # Build para produção
yarn start        # Inicia servidor em produção
yarn seed         # Popula banco com dados de teste
yarn migration    # Executa migrations
```

### Frontend

```bash
yarn dev          # Inicia desenvolvimento
yarn build        # Build para produção
yarn start        # Inicia produção
yarn lint         # Executa linting
yarn type-check   # Verificação de tipos
```

## 🧪 Testes

```bash
# Backend
cd exemplo-carrinho-presentes
yarn test

# Frontend
cd exemplo-carrinho-presentes-storefront
yarn test
```

## 📦 Principais Dependências

### Backend

- `@medusajs/medusa` - Core do Medusa
- `@medusajs/admin` - Interface administrativa
- `medusa-plugin-sendgrid` - Integração de email
- `@medusajs/stripe` - Pagamentos Stripe

### Frontend

- `next` - Framework React
- `@medusajs/medusa-js` - Cliente JavaScript
- `@medusajs/nextjs-starter-ui` - Componentes UI
- `tailwindcss` - Framework CSS

## 🤝 Contribuição

1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## 📚 Recursos Adicionais

- [Documentação MedusaJS](https://docs.medusajs.com)
- [Next.js Documentation](https://nextjs.org/docs)
- [Medusa Discord Community](https://discord.gg/medusajs)
- [Exemplos MedusaJS](https://github.com/medusajs/examples)

## 📄 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo LICENSE para detalhes.

---

**Desenvolvido com ❤️ usando MedusaJS e Next.js**
