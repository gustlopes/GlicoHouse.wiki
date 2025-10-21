# Requisitos Não Funcionais

---

## RNF01 – Performance

**Descrição:**
O sistema deve apresentar desempenho adequado durante o uso, garantindo que o tempo médio de resposta para qualquer requisição de usuário **não exceda 5 segundos**, mesmo em horários de pico.

**Justificativa:**
A performance é essencial para proporcionar uma boa experiência ao usuário, especialmente durante navegação em catálogos, consultas ao chat e finalização de pedidos.

**Critérios de Aceitação:**

* O tempo médio de resposta do servidor deve ser ≤ 5 segundos.
* As operações críticas (login, compra, carregamento do catálogo) devem ter latência mínima.
* O sistema deve utilizar cache e otimizações de banco de dados para reduzir atrasos.

---

## RNF02 – Segurança

**Descrição:**
O sistema deve garantir a **proteção dos dados pessoais e financeiros dos usuários**, impedindo acessos não autorizados, vazamentos ou modificações indevidas.

**Justificativa:**
O comércio lida com informações sensíveis de clientes e profissionais (dados de login, transações, chat), exigindo altos padrões de segurança e conformidade legal.

**Critérios de Aceitação:**

* Todas as senhas devem ser armazenadas com **hash seguro (bcrypt ou Argon2)**.
* A comunicação entre cliente e servidor deve usar **HTTPS/TLS 1.2+**.
* Implementação de **autenticação JWT** e controle de sessões.
* Proteção contra ataques comuns (SQL Injection, XSS, CSRF).
* Logs de segurança devem registrar tentativas de acesso indevido.

---

## RNF03 – Escalabilidade

**Descrição:**
O sistema deve ser projetado para suportar o aumento gradual de usuários e transações, podendo **operar com até 5.000 usuários simultâneos** sem degradação perceptível de desempenho.

**Justificativa:**
O crescimento da base de clientes e da quantidade de acessos simultâneos requer infraestrutura escalável para manter estabilidade e rapidez.

**Critérios de Aceitação:**

* Uso de arquitetura modular e componentes desacoplados.
* Suporte a balanceamento de carga (load balancing).
* Capacidade de expansão horizontal (replicação de servidores e banco de dados).
* Testes de estresse simulando ao menos 5.000 conexões simultâneas.

---

## RNF04 – Usabilidade

**Descrição:**
A interface deve ser **intuitiva, responsiva e acessível**, oferecendo uma experiência fluida em qualquer dispositivo (desktop, tablet, smartphone) e compatibilidade com **tecnologias assistivas**.

**Justificativa:**
O público do sistema inclui pessoas de diferentes idades e necessidades visuais, portanto a usabilidade é fator essencial para garantir inclusão e facilidade de uso.

**Critérios de Aceitação:**

* Layout responsivo e adaptativo (design mobile-first).
* Contraste adequado entre texto e fundo (padrão WCAG AA).
* Suporte a leitores de tela e navegação por teclado.
* Feedbacks visuais e textuais claros em todas as ações (ex: envio de formulário, erro, sucesso).
* Testes de usabilidade com usuários reais.

---

## RNF05 – Disponibilidade

**Descrição:**
O sistema deve manter **uptime mínimo de 99%**, garantindo funcionamento contínuo, com tolerância a falhas e recuperação rápida em caso de interrupções.

**Justificativa:**
Como plataforma de e-commerce, a disponibilidade é crítica para não comprometer vendas e atendimento ao cliente.

**Critérios de Aceitação:**

* Monitoramento contínuo do servidor e banco de dados.
* Backup automático diário.
* Redundância em componentes críticos (banco, API, autenticação).
* Recuperação do sistema em até 15 minutos após falha.

---

## RNF06 – Conformidade

**Descrição:**
O sistema deve estar em conformidade com a **Lei Geral de Proteção de Dados (LGPD)** e demais normas de privacidade aplicáveis, garantindo transparência e controle dos dados pelo usuário.

**Justificativa:**
Cumprir a legislação vigente é obrigatório para assegurar a confiança do usuário e evitar sanções legais.

**Critérios de Aceitação:**

* Termos de uso e política de privacidade disponíveis e atualizados.
* Consentimento explícito para coleta e uso de dados pessoais.
* Opção de exclusão de conta e dados do usuário.
* Registro de consentimento e histórico de alterações de privacidade.
* Tratamento de dados conforme princípios da minimização e finalidade.

---

> **Observação:** Estes requisitos não tratam de funcionalidades diretas, mas de **características de qualidade** que o sistema deve manter continuamente ao longo de seu ciclo de vida.