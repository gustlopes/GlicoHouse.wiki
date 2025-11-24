# Requisitos Não Funcionais

Os requisitos não funcionais estabelecem padrões de qualidade, desempenho, segurança e usabilidade que o sistema **GlicoHouse** deve atender para garantir uma experiência confiável, eficiente e segura ao usuário.

---

## RNF01 – Desempenho

### Descrição
O sistema deve garantir tempos de resposta adequados e capacidade de atender múltiplos usuários simultaneamente.

### Requisitos
- O sistema deve carregar as páginas principais (Home, Catálogo e Carrinho) em até **3 segundos** em condições normais de rede
- As requisições à API devem responder em até **800 ms** em média
- O sistema deve ser capaz de atender, simultaneamente, no mínimo **200 usuários** sem perda perceptível de desempenho

### Métricas
| Métrica | Valor Esperado |
|---------|----------------|
| Tempo de carregamento de páginas | ≤ 3 segundos |
| Tempo de resposta da API | ≤ 800 ms |
| Usuários simultâneos | ≥ 200 |

---

## RNF02 – Segurança

### Descrição
O sistema deve implementar mecanismos robustos de proteção de dados e controle de acesso.

### Requisitos
- Dados sensíveis (senhas, tokens, informações de pagamento) devem ser armazenados de forma **criptografada**
- Deve existir controle de sessão e **expiração automática** após período de inatividade
- A aplicação deve bloquear **tentativas de login por força bruta** após tentativas excessivas
- Apenas usuários **autenticados** podem acessar o histórico de pedidos e informações pessoais

### Medidas de Proteção
- ✅ Criptografia em repouso (senhas, dados sensíveis)
- ✅ Autenticação e autorização
- ✅ Proteção contra força bruta
- ✅ Controle de sessão

---

## RNF03 – Usabilidade

### Descrição
O sistema deve proporcionar uma experiência de usuário intuitiva e acessível.

### Requisitos
- A interface deve ser **intuitiva**, com navegação clara e consistente entre as telas
- O fluxo de compra deve ser **simples e direto**, exigindo o mínimo de passos possível
- O sistema deve utilizar **tipografia legível**, contraste adequado e feedback visual em todas as ações do usuário
- O usuário deve receber **mensagens claras** em casos de erro, validação e sucesso

### Princípios de UX
- 🎯 Navegação intuitiva
- 🎯 Fluxo de compra simplificado
- 🎯 Feedback visual constante
- 🎯 Mensagens claras e objetivas

---

## RNF04 – Escalabilidade

### Descrição
O sistema deve ser capaz de crescer em funcionalidades e capacidade sem comprometer sua estrutura.

### Requisitos
- A arquitetura deve permitir **expansão de funcionalidades** sem necessidade de reestruturação total do código
- O sistema deve suportar **aumento gradual** de usuários e produtos no catálogo
- A API e o banco de dados devem ser capazes de receber otimizações de **cache** ou **distribuição de carga**

### Capacidades
- 📈 Expansão horizontal (mais usuários)
- 📈 Expansão vertical (mais funcionalidades)
- 📈 Otimização de cache
- 📈 Distribuição de carga

---

## RNF05 – Confiabilidade e Disponibilidade

### Descrição
O sistema deve manter-se operacional e recuperar-se rapidamente de eventuais falhas.

### Requisitos
- O sistema deve manter disponibilidade mínima de **99%** durante o período de operação
- Deve ser capaz de se **recuperar rapidamente** de falhas, evitando perda de informações críticas
- Os processos de checkout e pagamento devem possuir **tratamento de erro** para evitar transações duplicadas

### Indicadores
| Indicador | Meta |
|-----------|------|
| Disponibilidade (uptime) | ≥ 99% |
| Tempo de recuperação (MTTR) | Mínimo possível |
| Perda de dados críticos | 0% |

---

## RNF06 – Manutenibilidade

### Descrição
O código deve ser organizado de forma a facilitar manutenção e evolução.

### Requisitos
- O código deve ser **modular**, bem organizado e comentado quando necessário
- A estrutura deve seguir **boas práticas de arquitetura** (componentização, separação de responsabilidades)
- Atualizações e correções devem ser possíveis **sem interromper** todo o funcionamento do sistema

### Boas Práticas
- 🔧 Código modular
- 🔧 Componentização
- 🔧 Separação de responsabilidades
- 🔧 Documentação adequada
- 🔧 Versionamento de código

---

## RNF07 – Portabilidade

### Descrição
O sistema deve ser facilmente transportável entre diferentes ambientes de execução.

### Requisitos
- O sistema deve ser facilmente implantado em diferentes ambientes (**local**, **cloud**, **containers**)
- O banco de dados deve permitir **migração** entre máquinas ou serviços sem reconfiguração extensiva

### Ambientes Suportados
- 🐳 Docker/Containers