# Guia de Uso – GlicoHouse

Este guia apresenta de forma simples e objetiva como utilizar o sistema **GlicoHouse**, desde a navegação inicial até a finalização de um pedido.

---

## 1. Acessando o Sistema

Ao acessar o site, o usuário é direcionado à página inicial (**Home**), onde encontra:

- Destaques de produtos  
- Banners informativos  
- Botão de acesso rápido ao catálogo  
- Campo de busca  
- Ícones de navegação:
  - Conta  
  - Carrinho  
  - Categorias  

---

## 2. Navegação pelo Catálogo

O catálogo reúne todos os produtos disponíveis.

### Filtros e Ordenações

O usuário pode:

- Filtrar por **marca**  
- Filtrar por **faixa de preço**  
- Ordenar por:
  - Menor preço  
  - Maior preço  
  - Mais vendidos  

### Ações na listagem

Na listagem de produtos é possível:

- Visualizar imagem e especificações básicas  
- Acessar a página de **detalhes do produto**  
- Adicionar o item ao **carrinho** diretamente  

---

## 3. Página de Detalhes do Produto

Nesta tela o usuário encontra informações completas, como:

- Nome, marca e descrição  
- Preço e variações  
- Composição e informações nutricionais (quando aplicável)  
- Botão **“Adicionar ao Carrinho”**  
- Recomendações de **produtos relacionados**  

---

## 4. Carrinho de Compras

Ao acessar o carrinho, o usuário visualiza:

### Itens adicionados

- Nome  
- Marca  
- Preço  
- Quantidade (com botões para aumentar/diminuir)  
- Opção de **remover** o item  

### Cupom de desconto

- Campo para inserir **código promocional**  
- Validação automática  
- Atualização do **valor total**  

### Resumo do pedido

- Subtotal  
- Frete  
- Informativo de **“quanto falta para frete grátis”**  

### Botões

- **Finalizar compra**  
- **Continuar comprando**  

---

## 5. Conta do Usuário

A seção **“Conta”** apresenta funcionalidades de gerenciamento.

### Quando deslogado

- Botão **“Fazer Login”**  
- Página de autenticação com campos de:
  - E-mail  
  - Senha  

### Quando logado

- Histórico de pedidos  
- Dados pessoais  
- Acompanhamento de **status do pedido**  
- Opção de **logout**  

> Obs.: O chat com profissionais será integrado futuramente.

---

## 6. Processo de Checkout

O checkout acontece em **três etapas**:

### 6.1 Endereço

O usuário deve preencher ou confirmar:

- CEP  
- Rua  
- Número  
- Complemento  
- Bairro  
- Cidade  
- Estado  

O sistema pode preencher automaticamente alguns campos através da **API de CEP**.

---

### 6.2 Pagamento

O sistema suporta:

- Cartão de crédito  
- Cartão de débito  
- Pix  

Os campos exibidos variam conforme a escolha.

#### Para Cartão (crédito/débito)

- Nome impresso  
- Número do cartão  
- Validade  
- CVV  
- Número de parcelas (quando **crédito**)  

Em caso de parcelamento, o sistema exibe:

- Taxa de juros aplicada  
- Valor final da compra com a taxa inclusa  

#### Para Pix

- Geração de **QR Code**  
- Código **copia e cola**  
- Timer de validade do pagamento (opcional)  

#### Cupom adicional

- Campo para inserir **código promocional** também nesta etapa.

---

### 6.3 Confirmar Pedido

A última etapa apresenta:

- Resumo final dos itens  
- Endereço de entrega  
- Método de pagamento escolhido  
- Total com frete e descontos  
- Botão **“Confirmar Pedido”**  

Após a confirmação:

- O pedido é salvo no sistema  
- O usuário é redirecionado para a **tela de sucesso**  
- O status pode ser acompanhado na **área do usuário**  

---

## 7. Acompanhamento de Pedidos

O usuário autenticado pode visualizar:

- Lista de pedidos anteriores  
- Status:
  - Pendente  
  - Aprovado  
  - Enviado  
  - Entregue  
- Detalhamento completo de cada pedido 