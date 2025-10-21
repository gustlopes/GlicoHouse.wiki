# Descrição Detalhada das Funcionalidades

* Catálogo de Produtos: Visualização e busca por categoria, marca ou restrição alimentar.
* Carrinho e Pagamento: Adição de produtos, cálculo automático de frete e pagamento seguro.
* Chat com Profissionais: Comunicação direta e privada com nutricionistas e especialistas.
* Área do Usuário: Histórico de compras, favoritos e controle de perfil.
* Sistema Administrativo: Cadastro de produtos, gerenciamento de estoque e suporte.


# Requisitos Funcionais

## RF01 – O sistema deve permitir cadastro e login de usuários

**Descrição:**
O sistema deve permitir que novos usuários se cadastrem informando dados como nome, e-mail, senha e tipo de perfil (cliente ou profissional da saúde).
Usuários cadastrados poderão acessar o sistema mediante autenticação por e-mail e senha.

**Justificativa:**
Garantir acesso controlado às funcionalidades personalizadas do sistema, como histórico de pedidos e chat com profissionais.

**Entradas:**

* Nome completo
* E-mail
* Senha
* Confirmação de senha
* Tipo de usuário (cliente / profissional)

**Saídas:**

* Confirmação de cadastro
* Mensagem de sucesso ou erro (ex: “E-mail já cadastrado”)
* Token de autenticação (JWT) em caso de login bem-sucedido

**Pré-condição:**
O usuário deve possuir um e-mail válido e não estar cadastrado anteriormente.

**Pós-condição:**
O usuário passa a ter acesso à sua área restrita (perfil, compras, chat etc.).

**Exceções:**

* E-mail já existente
* Senha fraca ou inválida
* Falha de conexão com o servidor

---

## RF02 – O sistema deve disponibilizar um catálogo de produtos com filtros personalizados

**Descrição:**
O sistema deve apresentar um catálogo de produtos voltados ao público diabético, permitindo filtrar por categorias, tipo de diabetes, faixa de preço, valor nutricional e marca.

**Justificativa:**
Facilitar a busca e compra de produtos adequados, reduzindo o tempo de navegação e garantindo relevância dos resultados.

**Entradas:**

* Critérios de busca e filtros (ex: “baixo teor de açúcar”, “diabetes tipo 2”)

**Saídas:**

* Lista de produtos compatíveis com o filtro aplicado
* Exibição de detalhes do produto (descrição, preço, foto, valor nutricional)

**Pré-condição:**
O banco de dados deve conter produtos cadastrados e categorizados.

**Pós-condição:**
O usuário visualiza apenas produtos relevantes à sua busca.

**Exceções:**

* Falha na comunicação com o banco de dados
* Filtros inválidos ou sem resultados

---

## RF03 – O sistema deve oferecer chat em tempo real com profissionais

**Descrição:**
O sistema deve permitir comunicação direta entre usuários e profissionais da saúde (nutricionistas, endocrinologistas etc.) via chat em tempo real.
Mensagens devem ser trocadas instantaneamente e armazenadas para histórico de consultas.

**Justificativa:**
Oferecer suporte rápido e confiável, aumentando o valor agregado da plataforma e promovendo bem-estar ao público diabético.

**Entradas:**

* Mensagem de texto enviada pelo usuário
* Mensagem de texto enviada pelo profissional

**Saídas:**

* Exibição em tempo real das mensagens trocadas
* Histórico de conversas disponível no perfil do usuário

**Pré-condição:**
O usuário deve estar autenticado e o profissional deve estar disponível no sistema.

**Pós-condição:**
A conversa é registrada e associada às contas do usuário e do profissional.

**Exceções:**

* Profissional indisponível
* Perda de conexão
* Erro no servidor WebSocket

---

## RF04 – O sistema deve registrar pedidos e pagamentos

**Descrição:**
O sistema deve permitir ao usuário finalizar a compra dos produtos selecionados, gerar o pedido e processar o pagamento via integração com um gateway (ex: Stripe ou PagSeguro).
O status do pedido deve ser atualizado (pendente, pago, enviado, entregue).

**Justificativa:**
Permitir o funcionamento comercial da plataforma, registrando vendas e controlando o fluxo de pedidos.

**Entradas:**

* Itens do carrinho
* Dados de entrega
* Forma de pagamento

**Saídas:**

* Confirmação do pedido
* Recibo digital ou e-mail de confirmação
* Atualização no histórico de compras

**Pré-condição:**
O usuário deve estar logado e possuir produtos no carrinho.

**Pós-condição:**
O pedido é registrado e o pagamento processado com sucesso.

**Exceções:**

* Pagamento recusado
* Falha de comunicação com o gateway
* Estoque insuficiente

---

## RF05 – O sistema deve gerar relatórios de vendas e uso

**Descrição:**
O sistema deve permitir que administradores acessem relatórios de desempenho contendo informações sobre volume de vendas, produtos mais vendidos, horários de pico e uso do chat.

**Justificativa:**
Auxiliar na tomada de decisões estratégicas, controle de estoque e avaliação de desempenho da plataforma.

**Entradas:**

* Parâmetros de filtro (período, tipo de produto, profissional etc.)

**Saídas:**

* Relatórios em formato visual (gráficos, tabelas)
* Possibilidade de exportação em PDF/CSV

**Pré-condição:**
Existência de dados registrados de vendas e interações no sistema.

**Pós-condição:**
O administrador visualiza e exporta relatórios conforme critérios definidos.

**Exceções:**

* Falha de geração ou exportação
* Período sem registros
* Permissão insuficiente do usuário


# Diagrama de Caso de Uso

> EM CONSTRUÇÃO