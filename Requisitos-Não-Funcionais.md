

# Requisitos Não Funcionais – GlicoHouse

Os requisitos não funcionais do GlicoHouse definem padrões de desempenho, segurança, escalabilidade, usabilidade e confiabilidade necessários para garantir uma experiência fluida, segura e acessível ao público diabético que utiliza a plataforma para compras de produtos especializados.

---

## Performance

### Tempo de Resposta

- **Operações comuns** (exibição de catálogo, busca de produtos, abertura do carrinho, aplicação de cupons): **≤ 2 segundos**
- **Renderização da Home** (incluindo banners e categorias): **≤ 1,5 segundo** em conexões móveis

### Tempo Máximo de Operações Críticas

- **Regras de checkout** (cálculo de frete, cupom e total final): **≤ 2 segundos**
- **Finalização do pedido** e geração do registro: **≤ 3 segundos**

### Testes e Benchmarks

- **Ferramentas utilizadas**: JMeter ou Postman
- **Carga suportada**: 300 requisições simultâneas sem degradação perceptível

### Indicadores de Desempenho

| Métrica | Valor Esperado | Ferramenta |
|---------|----------------|------------|
| **Tempo médio das requisições REST** | ≤ 2s | JMeter |
| **Tempo de autenticação/login** | ≤ 1,5s | Postman |
| **Taxa de erro HTTP 5xx** | ≤ 0,1% | Logs da API |
| **Tempo de cálculo de frete + cupom** | ≤ 2s | Testes integrados |
| **Disponibilidade mensal** | ≥ 99,5% | Monitoramento de uptime |

---

## Segurança

### Autenticação e Autorização

- **Autenticação baseada em JWT** com renovação segura de token
- **Controle de permissões** para usuários autenticados (conta, histórico de pedidos)
- **Expiração de sessões** após 30 minutos de inatividade

### Criptografia e Proteção de Dados

- **Senhas**: armazenadas utilizando criptografia

### Proteção contra Ameaças

- **Prevenção ativa** de SQL Injection, XSS, CSRF
- **Validação de entrada** em todas as APIs
- **Logs de auditoria** para ações de risco:
  - Atualização de dados de usuário
  - Reutilização de cupons

### Backup e Recuperação

- **Backup automático diário** do banco de dados
- **Retenção**: 30 dias
- **Restauração rápida** em caso de falhas ou perda de dados

---

## Escalabilidade

### Arquitetura

- **Estrutura modular** com serviços separados:
  - Catálogo
  - Carrinho
  - Checkout
  - Cupons
  - Usuários

### Deploy e Conteinerização

- **Docker**: aplicações empacotadas
- **Orquestração**: Kubernetes ou Docker Compose

### Escalabilidade Horizontal

- **Instâncias múltiplas** de serviços de catálogo ou checkout
- **Suporte ao aumento do tráfego**

### Banco de Dados (PostgreSQL)

- **Índices otimizados** para busca rápida por marca, preço e categoria
- **Replicação para leitura**
- **Capacidade inicial**: até 5.000 usuários registrados e 500 acessos simultâneos

---

## Usabilidade

### Design e Interface

- **Interface limpa** e organizada
- **Destaque** para informações nutricionais relevantes ao público diabético
- **Cores e elementos visuais suaves** para reduzir fadiga ocular
- **Identificação clara** de promoções, cupons e valores nutricionais

### Experiência do Usuário (UX)

#### Fluxo de Navegação Simples
```
Home → Catálogo → Detalhes → Carrinho → Checkout
```

#### Mensagens Claras para:
- Campo inválido
- Cupom aplicado ou recusado
- Falta de itens no estoque
- **Feedback visual e sonoro mínimo** para evitar distrações e preservar acessibilidade

### Acessibilidade

- **Layout totalmente responsivo** e adaptado para dispositivos móveis
- **Contrastes adequados** para pessoas com leve deficiência visual
- **Campos e botões grandes** facilitando toque em smartphones
- **Ícones e fontes legíveis**

### Compatibilidade

#### Navegadores Suportados
- Chrome
- Firefox
- Edge

#### Dispositivos
- **Android** (via Expo ou aplicação mobile dedicada)

---

## Confiabilidade e Disponibilidade

### Disponibilidade

- **Disponibilidade mínima**: 99,5% por mês
- **Manutenção**: janelas programadas fora do horário comercial

### Monitoramento

- **Monitoramento contínuo** do uptime
- **Logs unificados** para:
  - Erros
  - Navegação
  - Eventos críticos (checkout, cupons, pagamento)

### Tolerância a Falhas

#### Mecanismos de Retry para:
- Cálculo de frete
- Validação de cupons
- Criação de pedidos

#### Scripts Automáticos
- Reinicialização em caso de falhas

### Integridade de Dados

#### Garantia de Consistência no Checkout
- **Carrinho sempre sincronizado**
- **Regras de cupom não duplicadas**
- **Valores recalculados automaticamente**

---

## Manutenibilidade

- **Código modular** independente:
  - Catálogo
  - Carrinho
  - Checkout
  - Usuário
  - Cupons
- **Documentação das APIs** atualizada via Swagger/OpenAPI

### Testes

- **Testes unitários** e integrados
- **Cobertura do fluxo de compra**:
  - Cálculo de frete
  - Cupons
  - Autenticação

### Extensibilidade

#### Arquitetura Preparada para Adicionar:
- **Recomendação nutricional**
- **Integração com nutricionistas** e profissionais de saúde (futuro)
- **Novos meios de pagamento**