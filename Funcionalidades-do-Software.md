# Funcionalidades do Software

As funcionalidades do GlicoHouse foram definidas para proporcionar uma experiência de compra simples, segura e direcionada ao público diabético. O sistema abrange desde a navegação no catálogo até o processo completo de checkout, oferecendo recursos organizados em módulos independentes, mas integrados entre si. A seguir estão descritas todas as funcionalidades implementadas e planejadas para as próximas versões.

## 1. Home e Navegação Inicial

A página inicial apresenta ao usuário uma visão geral do conteúdo disponível na plataforma.

### Funcionalidades
- Exibição de banners informativos.
- Cards de categorias (ex.: alimentos, equipamentos, acessórios).
- Seção de destaques e promoções.
- Acesso rápido ao catálogo completo.
- Barra de navegação para acesso direto às principais áreas do sistema.

## 2. Catálogo de Produtos

O catálogo é responsável por listar todos os produtos disponíveis para compra, permitindo que o usuário explore o estoque de forma organizada.

### Funcionalidades
- Listagem completa de produtos com imagem, nome, marca e preço.
- Filtros avançados por:
  - Marca
  - Preço
  - Categoria
- Ordenação por relevância, menor preço, maior preço, etc.
- Barra de busca para localizar produtos rapidamente.
- Acesso ao botão “Adicionar ao Carrinho”.

## 3. Página de Detalhes do Produto

Apresenta uma visão aprofundada de cada item do catálogo.

### Funcionalidades
- Exibição de:
  - Nome do produto
  - Marca
  - Preço
  - Descrição detalhada
  - Informações nutricionais (quando aplicável)
- Botão para adicionar ou ajustar a quantidade no carrinho.
- Sugestões de produtos relacionados.

## 4. Carrinho de Compras

O carrinho permite que o usuário revise e ajuste sua compra antes do checkout.

### Funcionalidades
- Visualização dos itens adicionados:
  - Nome
  - Marca
  - Quantidade
  - Preço unitário
  - Preço total
- Botões de aumentar/diminuir quantidade.
- Botão de remover item.
- Campo para inserir cupom de desconto.
- Cálculo automático de:
  - Subtotal
  - Descontos aplicados
  - Frete
  - Informativo sobre quanto falta para atingir frete grátis.
- Ações:
  - Continuar comprando
  - Finalizar compra

## 5. Tela de Endereço (Etapa 1 do Checkout)

É a primeira etapa do fluxo de checkout, onde o usuário informa seus dados de entrega.

### Funcionalidades
- Campos de cadastro de endereço:
  - CEP
  - Rua
  - Número
  - Complemento
  - Bairro
  - Cidade
  - Estado
- Validação dos campos obrigatórios.
- Preenchimento automático de endereço via CEP (quando aplicável).
- Progresso do checkout exibido no topo: `Endereço → Pagamento → Confirmação`

## 6. Tela de Pagamento (Etapa 2 do Checkout)

Etapa que reúne as opções de pagamento disponíveis no sistema.

### Funcionalidades
- Métodos de pagamento aceitos:
  - Cartão de crédito
  - Cartão de débito
  - PIX
- Campos completos para cadastro de cartões:
  - Número do cartão
  - Nome do titular
  - Validade
  - CVV
- Parcelamento de valor total (para cartão de crédito)
- Exibição automática de juros ao escolher mais parcelas.
- Campo para inserir código promocional (caso não tenha sido aplicado no carrinho).
- Resumo da compra ao lado, com:
  - Itens adicionados
  - Subtotal
  - Valor do frete
  - Total final

## 7. Confirmação do Pedido (Etapa 3 do Checkout)

Última etapa antes de finalizar a compra.

### Funcionalidades
- Resumo completo do pedido, com:
  - Endereço de entrega
  - Forma de pagamento escolhida
  - Itens do pedido
  - Valores consolidados
- Botão “Confirmar Pedido”.
- Geração do registro do pedido no sistema (mock ou integração futura com gateway de pagamento real).

## 8. Área do Usuário (Conta)

Permite que o usuário gerencie informações pessoais e acompanhe suas compras.

### Funcionalidades implementadas
- Login e autenticação de usuários.
- Exibição de dados básicos do perfil.
- Histórico completo de pedidos.
- Acesso aos detalhes de pedidos anteriores.
- Opção de logout.
- Opção de login quando o usuário está deslogado.

### Funcionalidades planejadas
- Consulta especializada com profissionais de saúde (integração futura).

## 9. Módulo de Cupons e Descontos

Sistema responsável pela aplicação de promoções e descontos no fluxo de compra.

### Funcionalidades
- Validação de código de cupons informados pelo usuário.
- Cálculo automático do desconto aplicado ao valor total.
- Retorno de mensagens claras ao usuário (autorização ou rejeição do cupom).