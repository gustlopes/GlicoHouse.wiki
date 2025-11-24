# Instalação e Configuração – GlicoHouse

Guia completo para preparar, executar e testar todo o ecossistema do GlicoHouse (front-end, back-end em microserviços e dependências).

## 1. Pré-requisitos

| Ferramenta                | Versão mínima       |
|---------------------------|---------------------|
| Java                      | 21+                 |
| Maven                     | 3.8+                |
| Node.js                   | 18+                 |
| npm ou yarn               | versão atual        |
| Docker + Docker Compose   | versão estável      |
| Git                       | qualquer            |
| PostgreSQL                | 14+                 |

> O banco de dados utiliza PostgreSQL com migrações automáticas via Flyway.

## 2. Clonando os Repositórios

```bash
git clone https://github.com/gustlopes/GlicoHouse/tree/Front-end
git clone https://github.com/gustlopes/GlicoHouse/tree/Back-end
git clone https://github.com/gustlopes/GlicoHouse
```

## 3. Estrutura do Back-End

O back-end é composto pelos seguintes microserviços Spring Boot + Spring Cloud:

- auth-service
- product-service
- order-service
- currency-service
- email-service
- maps-service
- cart-service
- discovery-service (Eureka)
- gateway-service
- config-service
- greeting-service

## 4. Configuração do Banco de Dados (PostgreSQL)

Cada microserviço possui seu próprio banco/schema. Crie-os manualmente:

```sql
CREATE DATABASE auth_service;
CREATE DATABASE product_service;
CREATE DATABASE order_service;
CREATE DATABASE cart_service;
CREATE DATABASE email_service;
CREATE DATABASE maps_service;
CREATE DATABASE currency_service;
```

O Flyway cria automaticamente as tabelas na primeira inicialização.

## 5. Ordem Correta de Inicialização

Para evitar erros de conexão, inicie nesta sequência:

1. **config-service**
2. **discovery-service** (Eureka)
3. **gateway-service** (porta 8765)
4. Demais microserviços (ordem sugerida abaixo)

Ordem recomendada dos demais:
- auth-service
- product-service
- currency-service
- cart-service
- order-service
- maps-service
- email-service
- greeting-service

## 6. Execução com Docker (Recomendado)

```bash
# Subir tudo com rebuild
docker compose up --build

# Subir em background
docker compose up -d

# Parar e remover containers
docker compose down
```

## 7. Configuração e Execução do Front-End

```bash
cd GlicoHouse-Front
npm install    # ou yarn
npm run dev    # ou yarn dev
```

Acesso: http://localhost:3000

## 8. Testando a Autenticação (JWT)

1. Criar usuário  
   `POST http://localhost:8765/auth/signup`

2. Login  
   `POST http://localhost:8765/auth/signin`

   Resposta:
   ```json
   { "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
   ```

3. Usar token em endpoints protegidos  
   Header: `Authorization: Bearer <token>`

## 09. Testando os Serviços via Gateway

Todos os serviços são acessados pela porta **8765** (gateway-service).

| Serviço       | Método | Exemplo de chamada                                      |
|---------------|--------|----------------------------------------------------------|
| Produtos      | GET    | `http://localhost:8765/product/1/BRL`                   |
| Carrinho      | POST   | `http://localhost:8765/ws/cart/create`                  |
| Pedidos       | POST   | `http://localhost:8765/ws/orders/create/{cep}`          |
| Autenticação  | POST   | `http://localhost:8765/auth/signin`                     |

## 10. API ViaCEP (maps-service)

Endpoint interno:  
`GET http://localhost:8765/enderecos/{cep}`

Nenhuma configuração adicional necessária.

## 11. Configuração do Serviço de E-mail

Edite o `application.yml` do `email-service`:

```yaml
spring:
  mail:
    host: smtp.gmail.com
    port: 587
    username: seu-email@gmail.com
    password: sua-senha-de-app
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
```

> Para Gmail, utilize **senha de app**, não a senha normal.

## 12. Testes Básicos de Verificação

| Serviço            | Teste                                      | Resultado esperado                     |
|--------------------|--------------------------------------------|----------------------------------------|
| Config Service     | `http://localhost:8888/actuator/health`   | `UP`                                   |
| Discovery (Eureka) | `http://localhost:8761`                    | Painel com serviços listados           |
| Gateway            | `http://localhost:8765`                    | Gateway responde                       |
| Auth Service       | `/auth/signin`                             | Token JWT retornado                    |
| Product Service    | `/product/{id}/{currency}`                 | Produto com preço convertido           |
| Cart Service       | `/ws/cart/create`                          | Carrinho criado com sucesso            |
| Email Service      | `/email/teste@gmail.com`                   | Log de envio no console                |
| Maps Service       | `/enderecos/01001000`                      | Dados do ViaCEP retornados             |