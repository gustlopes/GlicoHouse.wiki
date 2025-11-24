# Arquitetura do Sistema

A arquitetura do GlicoHouse foi desenvolvida com foco em modularidade, escalabilidade e clareza estrutural. O objetivo é garantir que o sistema possa crescer de forma organizada, permitindo a adição de novas funcionalidades — como o chat com profissionais de saúde — sem comprometer as partes já implementadas.

Essa arquitetura segue o modelo baseado em camadas, no qual cada componente é responsável por um conjunto específico de funções, promovendo isolamento, fácil manutenção e maior segurança.

## Visão Geral da Arquitetura

O sistema é dividido em três camadas principais, além de módulos de integração futuros planejados para permitir evolução sem reestruturações profundas:

- **Frontend (Interface do Usuário)**
- **Backend (API e Lógica de Negócio)**
- **Banco de Dados (Persistência e Estrutura Relacional)**

Essa separação facilita a organização do código, melhora a comunicação entre equipes e reduz acoplamentos desnecessários.

## 1. Frontend

O frontend é responsável por toda a experiência visual e interativa do usuário. Ele foi projetado para oferecer uma navegação simples e intuitiva, com foco em usabilidade e acessibilidade.

### Principais características
- Componentização da interface, permitindo reutilização de elementos visuais.
- Consumo de dados via chamadas para a API backend.
- Controle de estados como carrinho, login e filtros de produtos.
- Layout responsivo que se adapta a dispositivos móveis e desktops.
- Validações de input antes de enviar informações ao servidor.

O frontend organiza o fluxo do usuário em telas claras (catálogo, carrinho, checkout e perfil), reduzindo a complexidade na etapa de compra e tornando o processo mais fluido.

## 2. Backend

O backend centraliza a lógica de negócio, regras de validação, cálculos e processamento de dados. Ele expõe uma API REST responsável por conectar o frontend ao sistema interno.

### Responsabilidades principais
- Gerenciamento de usuários e autenticação.
- Controle do catálogo de produtos.
- Cálculo de frete, aplicação de cupons e definição do subtotal e total do pedido.
- Processamento de pedidos e carrinho.
- Validação de campos essenciais para o checkout.
- Tratamento de erros e retornos padronizados para o frontend.

### Estrutura interna
O backend é dividido em módulos independentes, o que facilita tanto a manutenção quanto a evolução do sistema:
- Produtos
- Usuários e Autenticação
- Endereços
- Carrinho e Itens
- Pedidos
- Pagamento (mock ou serviço externo)

## 3. Banco de Dados

O banco de dados armazena todas as informações persistentes da aplicação. Ele utiliza um modelo relacional para garantir integridade, consistência e organização estruturada.

### Principais tabelas
- Usuários
- Produtos
- Categorias
- Marcas
- Carrinho
- Itens do Carrinho
- Pedidos
- Itens do Pedido
- Endereços
- Cupons

### Características do modelo
- Relacionamentos bem definidos entre entidades.
- Normalização adequada para eliminar redundâncias.
- Uso de chaves primárias e estrangeiras para integridade referencial.
- Planejamento para consultas rápidas no catálogo, especialmente em filtros de marca, categoria e ordem de preço.