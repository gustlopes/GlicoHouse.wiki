# Qualidade & Testes

## Estratégia de Testes

* **Níveis:** unidade (domínio/utils), integração (APIs/DB), contrato (OpenAPI), E2E (busca→checkout, chat), regressão e smoke por release.
* **Dados de teste:** catálogos com variações (alto/baixo carbo), alergênicos, cupons (válido/expirado), meios de pagamento, perfis DM1/DM2.

## Automação

* **Backend:** testes unit/integração com mocks dos gateways de pagamento/logística; testes de contrato (ex.: Pact) e cobertura mínima.
* **Frontend/E2E:** Cypress/Playwright para jornadas críticas; ambientes dedicados; seed/reset de dados.
* **Performance:** carga para catálogo/checkout; teste de latência do chat; metas P95.

## Critérios de Aceite (exemplos)

* **Filtros por tipo de diabetes** retornam apenas itens compatíveis e exibem alertas nutricionais corretos.
* **Checkout (Pix/cartão)** conclui com status “pago” e gera pedido com rastreio.
* **Chat** disponível com **primeira resposta ≤ 60s** quando profissional online.

## Qualidade & Conformidade

* **Segurança:** TLS, gestão de segredos, SAST/DAST, OWASP ASVS (nível 1 no MVP), varredura de dependências.
* **LGPD:** consentimento para dados sensíveis, minimização, retenção mínima, opt‑out, registro de incidentes.
* **Acessibilidade:** WCAG 2.1 AA; validação com axe/Lighthouse e testes manuais (leitor de tela/teclado).

## Ambientes & Observabilidade

* **Ambientes:** Dev/Stage/Prod, dados sanitizados; feature‑flags para lançamentos graduais.
* **Observabilidade:** logs estruturados, tracing distribuído, métricas (latência, erro/endpoint), dashboards e alertas.

## Métricas & KPIs

* Conversão de checkout; AOV; churn/retensão.
* Tempo médio de primeira resposta no chat; SLA de atendimento.
* Erros 5xx/4xx por 1k req; P95/P99 de checkout e de busca.

## Checklist de Release (MVP)

* [ ] Cobertura ≥ 70% nas partes críticas.
* [ ] P95 checkout < 800 ms; P95 busca < 300 ms (com cache).
* [ ] Plano de rollback + feature‑flag.
* [ ] Política de privacidade e termos publicados.
* [ ] Playbook de incidentes e contatos (DPO/Segurança).
