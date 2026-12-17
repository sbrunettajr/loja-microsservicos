# 🛒 Loja Microsserviços

Projeto de estudo para colocar em prática os conceitos do livro **Criando Microsserviços (2ª edição)**, de Sam Newman.

A ideia é começar com um **monólito modular** e evoluir aos poucos para uma arquitetura de **microsserviços**, aplicando cada capítulo do livro no código. O objetivo não é só "ter microsserviços": é entender, na prática, **quando** eles valem a pena e **quais custos** eles trazem.

> 📅 Período de estudo: 15/12/2026 a 31/01/2027

---

## 🎯 Objetivos

- Aprender a definir **fronteiras de serviços** usando Domain-Driven Design (bounded contexts).
- Migrar um monólito de forma **incremental**, sem reescrever tudo de uma vez.
- Experimentar comunicação **síncrona (REST)** e **assíncrona (eventos)** entre serviços.
- Aplicar práticas de **build, deploy, testes, observabilidade, segurança e resiliência**.
- Registrar cada decisão importante em **ADRs** (Architecture Decision Records).

---

## 🧩 Domínio

Uma loja online simplificada, dividida nos seguintes contextos:

| Contexto | Responsabilidade |
|---|---|
| **Catálogo** | Cadastro e consulta de produtos, preços e estoque |
| **Pedidos** | Criação e acompanhamento de pedidos |
| **Pagamentos** | Processamento (simulado) dos pagamentos |
| **Notificações** | Envio (simulado) de e-mails ao cliente |

### Fluxo principal: criar um pedido

1. O cliente consulta produtos no **Catálogo**.
2. O cliente cria um pedido em **Pedidos**.
3. **Pagamentos** processa o pagamento do pedido.
4. **Notificações** avisa o cliente sobre o resultado.

---

## 🗺️ Roteiro de evolução

- [ ] **Fase 1 – Monólito modular:** Catálogo e Pedidos no mesmo projeto, com banco único
- [ ] **Fase 2 – Modelagem:** mapa de bounded contexts e reorganização do código pelas fronteiras
- [ ] **Fase 3 – Primeiro serviço:** extrair o Catálogo; Pedidos passa a chamá-lo via REST
- [ ] **Fase 4 – Eventos:** banco próprio por serviço, mensageria e serviços de Notificações e Pagamentos (saga)
- [ ] **Fase 5 – Build e deploy:** containers, Docker Compose e pipeline de CI
- [ ] **Fase 6 – Testes:** testes unitários, de serviço e de contrato
- [ ] **Fase 7 – Observabilidade:** correlation ID, logs estruturados e tracing distribuído
- [ ] **Fase 8 – Segurança:** API Gateway e autenticação com JWT
- [ ] **Fase 9 – Resiliência:** timeouts, retries, circuit breaker e testes de caos

---

## 🛠️ Tecnologias

| Finalidade | Tecnologia |
|---|---|
| Linguagem / framework | _a definir_ |
| Banco de dados | _a definir_ |
| Mensageria | RabbitMQ |
| Containers | Docker e Docker Compose |
| CI | GitHub Actions |
| Testes de contrato | Pact |
| Observabilidade | OpenTelemetry + Jaeger |

---

## 📐 Princípios do projeto

1. **Comece simples.** Só separar um serviço quando houver um motivo claro.
2. **Cada serviço é dono dos seus dados.** Nenhum serviço acessa o banco de outro.
3. **Fronteiras pelo negócio,** não por camadas técnicas.
4. **Toda decisão relevante vira um ADR,** com contexto, alternativas e consequências.
5. **Falhas vão acontecer.** O sistema deve continuar útil quando uma parte cair.

---

## 📁 Estrutura do repositório

```
.
├── docs/
│   ├── adr/          # Registros de decisões de arquitetura
│   ├── fichas/       # Resumo de cada capítulo do livro
│   └── diagramas/    # Mapa de contextos e diagramas da arquitetura
├── servicos/         # Código de cada serviço (a partir da Fase 3)
└── README.md
```

---

## ▶️ Como executar

_Em construção. Esta seção será atualizada conforme o projeto evoluir._

---

## 📚 Aprendizados

Os resumos de cada capítulo ficam em [`docs/fichas`](docs/fichas). Cada ficha responde a quatro perguntas:

- Qual problema isso resolve?
- Qual é a solução proposta?
- Quais são os trade-offs?
- Quando eu **não** usaria isso?

---

## 📖 Referência

NEWMAN, Sam. *Criando Microsserviços: Projetando sistemas com componentes menores e mais especializados*. 2ª edição. O'Reilly, 2025.