# Logs e Monitoramento – GlicoHouse

Esta seção descreve como o sistema registra erros, onde esses registros podem ser consultados e quais práticas são utilizadas para monitoramento dos microserviços.

---

## 1. Registro de Logs

O sistema utiliza logs gerados tanto pelo **Backend** quanto pelo **Frontend**, acessíveis:

- Pelo **console local**  
- Pelos **contêineres Docker**  

Esses logs são fundamentais para:

- Diagnosticar falhas  
- Identificar comportamentos inesperados  
- Acompanhar o funcionamento da aplicação  

---

### 1.1 Tipos Comuns de Erros Registrados

A seguir, alguns exemplos de situações frequentemente identificadas nos logs:

#### Falhas em Endpoints Protegidos

Quando um usuário sem permissão tenta acessar rotas restritas (ex.: rotas administrativas), o sistema retorna **401 Unauthorized**.  

O log geralmente informa:

- Serviço afetado  
- Endpoint acessado  
- Tipo de falha: autenticação ou autorização  

---

#### Erros de Registro no Discovery Service

Se o **Discovery Service (Eureka)** não estiver ativo, os demais microserviços não conseguem se registrar.

Os logs mostram:

- Tentativas repetidas de conexão  
- Mensagens indicando **falha no registro do serviço**  

---

#### Rotas Inexistentes ou Não Mapeadas

Ao chamar uma rota que não existe ou que não foi configurada no **Gateway**, o microserviço retorna um erro de rota não encontrada.

O console normalmente apresenta:

- Caminho requisitado  
- Detalhes sobre a ausência de mapeamento  

---

#### Conflitos de Porta

Caso alguma porta definida em `application.properties` esteja ocupada, o microserviço não consegue iniciar.

O log indica:

- Porta em conflito  
- Serviço afetado  
- *Stack trace* da falha ao inicializar o servidor  

---

### 1.2 Estrutura dos Logs

Os logs seguem um padrão que facilita a identificação rápida do problema.  
Geralmente incluem:

- Nome do serviço  
- Biblioteca ou módulo responsável pelo erro  
- Descrição da falha  
- *Stack trace* (quando aplicável)  

Essas informações são, em geral, suficientes para diagnosticar e corrigir a maioria dos problemas.

---

## 2. Monitoramento dos Microserviços

A arquitetura do sistema permite várias formas de acompanhamento do estado e funcionamento das APIs.

---

### 2.1 Monitoramento via Discovery Service (Eureka)

O **Eureka** fornece uma interface visual onde é possível verificar:

- Quais serviços estão registrados  
- Quais estão ativos  
- Status de cada instância  
- Tentativas falhas de registro  

Isso facilita:

- Identificar quedas isoladas de microserviços  
- Detectar problemas de comunicação entre serviços  

---

### 2.2 Monitoramento via Actuator

Cada microserviço expõe endpoints do **Spring Boot Actuator**, incluindo:

- `/actuator/health`  

Este endpoint oferece informações como:

- Disponibilidade do serviço  
- Status dos componentes internos  
- Eventos de falha  
- Métricas básicas de funcionamento  

Outros endpoints podem ser habilitados conforme necessidade, por exemplo:

- `/actuator/metrics`  
- `/actuator/loggers`  
- `/actuator/env`  

Esses recursos ampliam a capacidade de monitoramento e diagnóstico em produção.

---

Em caso de necessidade de suporte, manda e-mail para: glicohousebr@gmail.com