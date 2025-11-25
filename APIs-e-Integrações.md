# APIs e Integrações

Esta seção descreve todas as APIs disponibilizadas pelo sistema, os serviços externos utilizados e a forma como eles se integram ao **GlicoHouse**. As integrações foram projetadas para garantir segurança, padronização e flexibilidade para futuras expansões.

---

## Arquitetura da API

A API do GlicoHouse segue o padrão **REST**, fornecendo endpoints organizados por recursos.

### Características Principais

| Característica | Descrição |
|----------------|-----------|
| **Formato de Resposta** | JSON |
| **Autenticação** | JWT (Bearer Token) |
| **Versão Atual** | v1 |

---
# Exemplos de Uso das APIs via Gateway

Todas as APIs do sistema possuem suas próprias portas internas. Porém, por motivos de segurança e padronização, todas as chamadas externas devem ser feitas exclusivamente pela porta 8765, através do Gateway.

Abaixo estão exemplos reais de uso das rotas principais:
| **Manipulação de Erros** | Padronizada |
| **Proteção de Rotas** | Middleware de autenticação |

---

## Endpoints Principais

Abaixo está um resumo das rotas mais importantes. Para uma documentação mais detalhada, recomenda-se criar uma página por recurso na Wiki.

### Autenticação

| Método | Endpoint | Função |
|--------|----------|---------|
| `POST` | `/api/v1/auth/register` | Cadastro de usuários |
| `POST` | `/api/v1/auth/login` | Login e geração de JWT |
| `GET` | `/api/v1/auth/me` | Validação de sessão |

### Produtos

| Método | Endpoint | Função |
|--------|----------|---------|
| `GET` | `/api/v1/products` | Consulta ao catálogo |
| `GET` | `/api/v1/products/{id}` | Detalhes do produto |
| `POST` | `/api/v1/products` | Cadastro (apenas admin) |
| `PUT` | `/api/v1/products/{id}` | Edição (apenas admin) |
| `DELETE` | `/api/v1/products/{id}` | Remoção (apenas admin) |

### Carrinho

| Método | Endpoint | Função |
|--------|----------|---------|
| `POST` | `/api/v1/cart/add` | Adicionar produtos |
| `PUT` | `/api/v1/cart/update` | Atualizar quantidade |
| `DELETE` | `/api/v1/cart/remove` | Remover produtos |
| `GET` | `/api/v1/cart` | Visualizar carrinho |

### Checkout

| Método | Endpoint | Função |
|--------|----------|---------|
| `POST` | `/api/v1/checkout/address` | Salvamento do endereço |
| `POST` | `/api/v1/checkout/payment` | Processamento de pagamento |
| `POST` | `/api/v1/checkout/confirm` | Finalização do pedido |

### Pedidos

| Método | Endpoint | Função |
|--------|----------|---------|
| `GET` | `/api/v1/orders` | Histórico do usuário |
| `GET` | `/api/v1/orders/{id}` | Detalhamento do pedido |

### Administração (Restrito)

| Método | Endpoint | Função |
|--------|----------|---------|
| `GET` | `/api/v1/admin/users` | Monitoramento de usuários |
| `GET` | `/api/v1/admin/orders` | Gestão de pedidos |

---

## Integrações Externas

O GlicoHouse utiliza integrações com serviços externos para garantir confiabilidade e segurança, especialmente nas etapas de pagamento e validação.

### API de Pagamentos

**Serviços Compatíveis:** Stripe, Mercado Pago, Pagar.me

| Funcionalidade | Descrição |
|----------------|-----------|
| **Cartão de Crédito** | Pagamento parcelado com juros |
| **Cartão de Débito** | Pagamento à vista |
| **PIX** | Pagamento instantâneo |
| **Tokenização** | Segurança PCI Compliance |

**Responsabilidades:**
- Tokenização dos cartões
- Segurança PCI Compliance
- Confirmação e validação da transação
- Retorno do status (`approved`, `pending`, `failed`)

### API de CEP / Endereço

**Serviços:** ViaCEP, BrasilAPI

| Funcionalidade | Descrição |
|----------------|-----------|
| **Autopreenchimento** | Rua, bairro, cidade e estado |
| **Validação de CEP** | Verificação de existência |
| **Cache Local** | Otimização de performance |

### Integração Futura: Chat com Especialistas

**Status:** Planejado (não implementado)

| Característica | Descrição |
|----------------|-----------|
| **Tecnologia** | WebSockets |
| **Tempo Real** | Troca de mensagens instantâneas |
| **Profissionais** | Perfil verificado e autenticado |
| **Histórico** | Conversas vinculadas ao usuário |

---

## Segurança das Integrações

Todas as integrações seguem as práticas de segurança abaixo:

### Medidas de Segurança

| Medida | Implementação |
|--------|---------------|
| **Comunicação** | Exclusivamente por HTTPS |
| **Tokens API** | Armazenados em variáveis de ambiente |
| **Validação** | Origem e rotas autenticadas |
| **Monitoramento** | Logs e tracking de falhas |


Com certeza! Para formatar o seu texto com a mesma estrutura e estilo visual da imagem que você enviou (com os blocos de código escuros e bem definidos), você precisa organizar o conteúdo de forma separada para cada endpoint e usar a sintaxe Markdown corretamente.

A chave é usar blocos de código cercados (com ```) e especificar a linguagem (`bash` para comandos cURL e `json` para os corpos de requisição/resposta).

Abaixo está o texto formatado. Você pode copiar e colar isso diretamente na sua página da Wiki do GitHub.

---

# Exemplos de Uso

Aqui estão exemplos práticos de como interagir com os principais endpoints da API.

---

## 🔐 Autenticação de Usuário

Este endpoint é usado para autenticar um usuário e obter um token de acesso.

**Método:** `POST`  
**Endpoint:** `/auth/signin`  
**URL Completa:** `http://localhost:8765/auth/signin`

### Exemplo de Requisição

**Body (corpo):**
```json
{
  "email": "1254@gmail.com",
  "password": "ola"
}
```

### Retorno (200 OK)

Em caso de sucesso, a API retorna os dados do usuário e o token JWT.

```json
{
  "user": {
    "id": 28,
    "name": "Gemas",
    "email": "1254@gmail.com",
    "type": "Common",
    "username": "1254@gmail.com",
    "enabled": true,
    "credentialsNonExpired": true,
    "accountNonExpired": true,
    "accountNonLocked": true
  },
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MjgsInR5cGUiOiJ... (token reduzido)"
}
```

---

## 📍 Consulta de Endereço por CEP

Este endpoint busca as informações de um endereço a partir de um CEP.

**Método:** `GET`  
**Endpoint:** `/enderecos/{cep}`

### Exemplo de Requisição (cURL)

A requisição é feita diretamente na URL, passando o CEP desejado.

```bash
curl -X GET http://localhost:8765/enderecos/99070000
```

### Retorno (200 OK)

A API retorna os detalhes do endereço correspondente ao CEP.

```json
{
  "cep": "99070-000",
  "logradouro": "Avenida Presidente Vargas",
  "bairro": "Vila Rodrigues",
  "cidade": "Passo Fundo",
  "uf": "RS"
}
```