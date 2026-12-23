# personal-technote

This is a Next.js application generated with
[Create Fumadocs](https://github.com/fuma-nama/fumadocs).

Run development server:

```bash
npm run dev
# or
pnpm dev
# or
yarn dev
```

Open http://localhost:3000 with your browser to see the result.

## Explore

In the project, you can see:

- `lib/source.ts`: Code for content source adapter, [`loader()`](https://fumadocs.dev/docs/headless/source-api) provides the interface to access your content.
- `lib/layout.shared.tsx`: Shared options for layouts, optional but preferred to keep.

| Route                     | Description                                            |
| ------------------------- | ------------------------------------------------------ |
| `app/(home)`              | The route group for your landing page and other pages. |
| `app/docs`                | The documentation layout and pages.                    |
| `app/api/search/route.ts` | The Route Handler for search.                          |

### Fumadocs MDX

Collections are defined with the [Macro API](https://fumadocs.dev/docs/mdx/macro) in `lib/source.ts`.

Read the [Introduction](https://fumadocs.dev/docs/mdx) for further details.

## Learn More

To learn more about Next.js and Fumadocs, take a look at the following
resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js
  features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
- [Fumadocs](https://fumadocs.dev) - learn about Fumadocs





---

### Arquitetura: Agent Observability Platform

Com essas decisões, eu não construiria apenas um coletor de métricas para Devin. Construiria uma plataforma de observabilidade de agentes, capaz de acompanhar diferentes coding agents, frameworks, skills e sub-agents.

O objetivo é que Devin, AI-DLC, Claude Code ou qualquer outra ferramenta sejam apenas fontes de eventos. O restante da plataforma não deve precisar conhecer os detalhes internos de cada uma.

Minha proposta é um projeto chamado provisoriamente AgentScope.

A decisão arquitetural mais importante é esta:

> Não tente instrumentar todos os agentes da mesma maneira. Crie um modelo de eventos comum e implemente adaptadores específicos para cada ambiente.

Isso permite começar com uma integração simples, mesmo quando uma plataforma não oferece acesso completo aos seus dados, e evoluir sem reescrever o núcleo.

### 1\. Visão geral da arquitetura

01\. Agent Sources

Devin · Claude Code · AI-DLC · Cursor · Codex · Outros

02\. Collectors & Adapters

API Collector

APIs oficiais

File Collector

Logs e históricos

Hook Collector

Eventos de execução

OTLP Collector

OpenTelemetry

03\. Normalization Engine

Canonical Events · Identity Resolution · Cost Calculation · Deduplication

04\. Storage Layer

PostgreSQL · Event History · Aggregations

05\. Dashboard

Grafana / Web UI

06\. MCP Server

Consultas para agentes

Eu dividiria a solução em seis componentes, com responsabilidades independentes.

### 1.1. Agent Sources

Representa os ambientes que queremos monitorar.

Cada integração terá um adaptador próprio. Por exemplo, o adaptador do Devin consulta a API da plataforma, enquanto o AI-DLC pode utilizar hooks e arquivos de execução.

A interface interna seria algo semelhante a:

```go
type AgentAdapter interface {
    Name() string

    Discover(ctx context.Context) ([]Session, error)

    Collect(
        ctx context.Context,
        sessionID string,
    ) ([]Event, error)
}
```

O contrato não deve obrigar todos os agentes a fornecer todas as informações.

Um agente pode fornecer tokens e custos, outro somente duração e status, enquanto outro permite observar sub-agents e tool calls.

### 1.2. Collectors

Os collectors são responsáveis por buscar os dados e entregá-los ao sistema.

Eu criaria quatro mecanismos.

| Collector | Origem                    | Funcionamento            |
| --------- | ------------------------- | ------------------------ |
| API       | Devin, serviços externos  | Polling ou webhooks      |
| File      | Históricos locais         | Leitura incremental      |
| Hook      | Skills e frameworks       | Eventos durante execução |
| OTLP      | Aplicações instrumentadas | Recepção de traces       |

Essa separação é importante porque você não controla todos os ambientes.

No Devin, por exemplo, pode não ser possível instalar um hook dentro do processo de execução. Nesse caso, o collector precisa trabalhar com o que a API disponibiliza.

### 1.3. Normalization Engine

Este é o coração da arquitetura.

Cada agente possui sua própria representação de execução. O Devin possui sessões, o AI-DLC possui workflows e stages, enquanto outros frameworks podem possuir runs, tasks e spans.

Você precisa converter essas representações em um modelo comum.

Minha sugestão é trabalhar com três conceitos:

Session: representa uma execução completa solicitada pelo desenvolvedor.

Agent: representa uma unidade executora, seja um agente principal ou um sub-agent.

Event: representa qualquer acontecimento durante a execução.

Exemplo:

```text
Session: 123
│
├── Agent: Devin
│   ├── Event: session.started
│   ├── Event: llm.request
│   ├── Event: tool.called
│   │
│   ├── Agent: CodeReviewer
│   │   ├── Event: llm.request
│   │   └── Event: agent.completed
│   │
│   ├── Event: tool.called
│   └── Event: session.completed
│
└── Summary
    ├── Tokens: 45,000
    ├── Cost: $0.85
    └── Duration: 12m
```

Esse modelo permite reconstruir a árvore de execução e atribuir consumo aos agentes.

Uma decisão importante: não confunda hierarquia de agentes com hierarquia de traces. São relações relacionadas, mas podem ser diferentes. Uma delegação pode originar outra sessão ou trace, e não necessariamente um span filho.

### 2\. Modelo de dados

Eu utilizaria PostgreSQL no MVP.

Não começaria com Kafka, ClickHouse ou uma arquitetura distribuída. Primeiro precisamos validar a capacidade de obter dados de diferentes ambientes.

Uma estrutura inicial poderia ser:

### Entidades principais

sessions

`id`, `source`, `external_id`, `status`, `started_at`, `ended_at`, `metadata`

agents

`id`, `session_id`, `parent_agent_id`, `name`, `agent_type`

events

`id`, `session_id`, `agent_id`, `event_type`, `occurred_at`, `payload`

usage_records

`id`, `session_id`, `agent_id`, `model`, `input_tokens`, `output_tokens`, `cached_tokens`, `reasoning_tokens`, `cost`

collection_runs

`id`, `source`, `started_at`, `finished_at`, `status`, `error`

Algumas decisões de modelagem são fundamentais.

Primeiro, os identificadores externos precisam ser preservados. Não podemos assumir que o ID de uma sessão do Devin seja equivalente ao ID de uma sessão do Claude Code.

Segundo, eventos precisam ser idempotentes. O mesmo evento pode ser recebido várias vezes por polling, reprocessamento ou retry.

Terceiro, informações desconhecidas precisam ser representadas como desconhecidas, e não como zero.

Por exemplo, uma sessão pode ter:

```json
{
  "input_tokens": null,
  "output_tokens": null,
  "cost": 0.85,
  "cost_source": "provider_reported"
}
```

Isso significa que temos um custo conhecido, mas não temos os tokens.

### Contrato de eventos

Eu criaria um envelope comum para todos os eventos:

```go
type Event struct {
    ID            string
    Source        string
    SessionID     string
    AgentID       *string
    ParentAgentID *string

    Type          string
    OccurredAt    time.Time
    CollectedAt   time.Time

    Attributes    map[string]any
    Payload       json.RawMessage
}
```

O `Payload` preserva os dados originais do fornecedor. Os demais campos permitem consultas padronizadas.

Isso é importante para não perder informações específicas quando um fornecedor disponibilizar um recurso que ainda não foi incorporado ao nosso modelo.

### Padronização OpenTelemetry

Eu adotaria as convenções semânticas GenAI do OpenTelemetry para spans, operações de inferência, execução de ferramentas e utilização de tokens.

Um cuidado: as convenções GenAI para algumas operações, especialmente agentes e ferramentas, ainda estão em desenvolvimento. Portanto, precisamos versionar nosso contrato e não depender cegamente de campos experimentais. GitHub +2

### 3\. Como calcular consumo e custo

Essa parte merece atenção especial.

Eu separaria três categorias de informação:

| Categoria | Exemplo                                    | Confiabilidade                |
| --------- | ------------------------------------------ | ----------------------------- |
| Observed  | Tokens retornados pelo provider            | Alta                          |
| Reported  | ACUs ou custo informado pela plataforma    | Alta para a métrica reportada |
| Estimated | Tokens ou custo calculados por aproximação | Variável                      |

Não devemos misturar essas categorias em um único número.

Por exemplo, se o Devin informa 10 ACUs, não devemos converter isso em 50 mil tokens. São unidades diferentes.

Para o cálculo de tokens, o registro deve comportar:

```go
type TokenUsage struct {
    InputTokens      *int64
    OutputTokens     *int64
    CachedTokens     *int64
    ReasoningTokens  *int64

    MeasurementSource string
}
```

Para custos:

```go
type Cost struct {
    Amount   decimal.Decimal
    Currency string
    Source   string
}
```

Eu usaria decimal para valores monetários, evitando erros de precisão de ponto flutuante.

Também manteria uma tabela de preços por modelo, fornecedor e período de validade. Isso permite recalcular estimativas sem alterar os custos efetivamente reportados.

Atenção à dupla contagem: tokens em cache e tokens de raciocínio podem ser subconjuntos de totais reportados pelo provider. Precisamos normalizar as categorias de consumo antes de agregá-las. A própria documentação do Langfuse alerta para esse problema. Langfuse

### 4\. Integrações: como descobrir o que cada agente disponibiliza

Como você ainda não investigou o acesso aos dados, eu faria disso a primeira atividade técnica do projeto.

Não começaria implementando os collectors antes de mapear as fontes.

Criaria uma matriz de capacidades:

| Fonte                | API        | Hooks      | Arquivos   | Tokens            | Sub-agents        |
| -------------------- | ---------- | ---------- | ---------- | ----------------- | ----------------- |
| Devin                | Investigar | Investigar | Investigar | Investigar        | Investigar        |
| AI-DLC + Claude Code | Parcial    | Sim        | Sim        | Sim               | Investigar        |
| Claude Code          | Investigar | Sim        | Sim        | Conforme registro | Conforme registro |
| Cursor               | Investigar | Investigar | Investigar | Investigar        | Investigar        |
| Codex                | Investigar | Investigar | Investigar | Investigar        | Investigar        |

Essa matriz é deliberadamente conservadora. Não devemos considerar uma funcionalidade disponível só porque o agente a possui internamente.

### Primeiro adaptador: Devin

Eu começaria pela API oficial.

A investigação precisa responder:

* É possível listar sessões?

* É possível recuperar o histórico completo?

* Existe identificação dos sub-agents?

* Existe consumo por sessão?

* Existe informação de duração?

* Há identificação do modelo?

* Existe alguma informação sobre chamadas de ferramentas?

O objetivo é produzir um relatório de capacidades, não apenas implementar um cliente HTTP.

Documentação: [Devin API](https://docs.devin.ai/api-reference/overview?utm_source=chatgpt.com).

### Segundo adaptador: AI-DLC

Aqui temos uma oportunidade mais concreta.

O AI-DLC possui hooks e mecanismos de rastreamento de consumo por estágio, com ledger local e possibilidade de emissão de métricas para um collector externo.

Entretanto, a documentação atual deixa claro que o tracking local e o statusline dependem do Claude Code. Em outros harnesses, não devemos presumir que esses mecanismos funcionem. AI-DLC Workflows

Eu exploraria os hooks de início e conclusão de estágio, além dos registros de consumo.

### Terceiro adaptador: Claude Code

O Claude Code seria uma integração separada do AI-DLC.

Isso é importante porque o mesmo agente pode ser utilizado com diferentes frameworks e skills.

O adaptador deve identificar informações como execução, ferramentas, delegações, consumo e resultados, quando disponíveis nos registros ou eventos do ambiente.

Assim, se você utilizar uma skill fora do AI-DLC, ainda conseguirá monitorá-la.

### 5\. Dashboard

Para a primeira versão, eu usaria Grafana.

Não criaria uma interface própria antes de validar quais indicadores realmente serão úteis.

O dashboard teria quatro áreas.

### AgentScope · Overview

Exemplo ilustrativo de layout, sem dados reais.

Execuções

### 128

Custo acumulado

### US$ 42,80

Tokens observados

### 8,4M

Sub-agents

### 94

Consumo por agente

Execuções por status

Concluídas

82

Falhas

18

Em execução

28

Além do overview, eu criaria uma página de detalhes por sessão, contendo a árvore de agentes, timeline de eventos, ferramentas executadas, modelos utilizados e consumo individual.

Uma funcionalidade particularmente útil seria conseguir identificar qual sub-agent consumiu mais recursos e em qual etapa isso ocorreu.

### 6\. MCP Server

O MCP seria a interface de consulta para os agentes.

Eu manteria o servidor independente dos collectors e do dashboard.

A arquitetura seria:

```text
                  AgentScope
                      |
          +-----------+-----------+
          |                       |
      Dashboard                MCP Server
                                  |
                         Query Application
                                  |
                         Domain Services
                                  |
                           PostgreSQL
```

Não permitiria que o MCP consultasse diretamente as tabelas do banco. Ele deveria consumir serviços de aplicação, com regras de autorização, agregação e validação.

### Tools do MVP

Eu começaria com seis tools:

| Tool                   | Entrada                 | Retorno              |
| ---------------------- | ----------------------- | -------------------- |
| list_sessions          | Período, agente, status | Lista de execuções   |
| get_session_details    | Session ID              | Detalhes da execução |
| get_session_cost       | Session ID              | Custos e unidades    |
| get_token_usage        | Session ID              | Consumo por modelo   |
| get_execution_tree     | Session ID              | Árvore de agentes    |
| get_execution_timeline | Session ID              | Eventos ordenados    |

Depois acrescentaria `compare_sessions`, `get_tool_calls` e `get_skill_usage`.

Exemplo de interação:

```text
Developer:
Quanto custou minha última execução?

LLM:
  -> list_sessions(limit=1)
  -> get_session_cost(session_id="123")

Response:
  Execution: 123
  Platform: Devin
  ACUs: 4.2
  Provider cost: unavailable
  Tokens: unavailable

  Token/cost attribution:
  Not exposed by the current source.
```

Esse último detalhe é importante. A ferramenta precisa conseguir responder que uma informação não está disponível, em vez de induzir a LLM a inventar uma estimativa.

### 7\. Stack tecnológica

Considerando que você trabalha com Go e já tem experiência com MCP, eu adotaria esta composição:

| Componente      | Tecnologia     | Justificativa          |
| --------------- | -------------- | ---------------------- |
| Backend         | Go             | Core da aplicação      |
| MCP             | Go SDK         | Integração com LLMs    |
| Instrumentação  | OpenTelemetry  | Padrão de telemetria   |
| API             | Go + Chi       | API REST               |
| Persistência    | PostgreSQL     | Eventos e consultas    |
| Dashboard       | Grafana        | Visualização           |
| Migrations      | Goose          | Versionamento do banco |
| Configuração    | Viper ou env   | Configurações          |
| Containerização | Docker Compose | Ambiente local         |

### E o Langfuse?

Eu manteria o Langfuse como componente opcional, não como núcleo da plataforma.

Ele é muito bom para inspecionar gerações de LLM, traces e custos por modelo. Porém, sua ingestão OTLP documentada é focada em traces. Logs e métricas precisam de outra solução. Langfuse +1

Se posteriormente você quiser uma observabilidade mais completa, poderá adicionar ClickHouse e ClickStack para análise de eventos, métricas e traces.

Documentação: [ClickStack](https://clickhouse.com/docs/use-cases/observability/clickstack?utm_source=chatgpt.com).

### 8\. Organização do projeto Go

Eu evitaria um monólito organizado por fornecedor. Separaria as responsabilidades por domínio.

```text
agentscope/
│
├── cmd/
│   ├── api/
│   ├── collector/
│   └── mcp/
│
├── internal/
│   ├── domain/
│   │   ├── session/
│   │   ├── agent/
│   │   ├── event/
│   │   ├── usage/
│   │   └── cost/
│   │
│   ├── application/
│   │   ├── sessions/
│   │   ├── collection/
│   │   ├── analytics/
│   │   └── agents/
│   │
│   ├── adapters/
│   │   ├── devin/
│   │   ├── claude/
│   │   ├── aidlc/
│   │   └── codex/
│   │
│   ├── ingestion/
│   │   ├── api/
│   │   ├── filesystem/
│   │   ├── hooks/
│   │   └── otlp/
│   │
│   ├── infrastructure/
│   │   ├── postgres/
│   │   ├── telemetry/
│   │   └── pricing/
│   │
│   └── mcp/
│       ├── tools/
│       └── resources/
│
├── migrations/
├── deployments/
├── docs/
└── docker-compose.yml
```

Uma decisão importante: os adaptadores não devem depender do PostgreSQL, do MCP ou do Grafana. Eles apenas descobrem e transformam dados para o contrato interno.

Isso facilita testes e permite trocar a infraestrutura sem modificar as integrações.

### 9\. MVP: o que realmente implementar

Eu dividiria o desenvolvimento em quatro entregas.

MVP 1.0

Prioridade

### 4 entregas

Entrega 1: Source Discovery

Objetivo: descobrir as fontes reais de informação.

Investigar Devin, Claude Code e AI-DLC.

Resultado: matriz de capacidades, exemplos de payloads e limitações documentadas.

Entrega 2: Core + Collectors

Objetivo: coletar e normalizar os dados.

Implementar modelo de eventos, adaptadores iniciais, persistência, deduplicação e cálculo de custos.

Entrega 3: Dashboard

Objetivo: tornar os dados visíveis.

Implementar overview, consumo por agente, detalhes de sessões, árvore de sub-agents e timeline.

Entrega 4: MCP

Objetivo: permitir consultas por linguagem natural.

Implementar as seis tools propostas e conectar ao Devin ou outro cliente MCP.

### Critérios de conclusão

O MVP estará funcional quando você conseguir:

* Consultar execuções de pelo menos dois ambientes diferentes.

* Visualizar sessões e seus respectivos agentes.

* Identificar tokens observados e custos reportados.

* Diferenciar dados observados de estimativas.

* Identificar informações indisponíveis.

* Visualizar a árvore de execução quando a fonte disponibilizar essa relação.

* Consultar tudo isso pelo MCP.

* Comparar o consumo de duas execuções.

Não colocaria alertas, analytics avançados, avaliação de qualidade das respostas ou armazenamento distribuído na primeira versão.

### 10\. Decisões arquiteturais que eu fecharia agora

| Decisão              | Escolha proposta                           |
| -------------------- | ------------------------------------------ |
| Arquitetura          | Modular Monolith                           |
| Linguagem            | Go                                         |
| Contrato             | Canonical Event Model                      |
| Telemetria           | OpenTelemetry                              |
| Persistência inicial | PostgreSQL                                 |
| Dashboard            | Grafana                                    |
| Interface para LLM   | MCP                                        |
| Coleta               | API + Hooks + Filesystem + OTLP            |
| Processamento        | Assíncrono e idempotente                   |
| Custo                | Reported / Calculated / Estimated          |
| Escalabilidade       | Evolução para ClickHouse quando necessário |

Uma preocupação adicional: prompts, respostas, argumentos de ferramentas e logs podem conter código-fonte, credenciais ou dados corporativos. Eu armazenaria metadados por padrão e deixaria conteúdo bruto desabilitado, com redaction e políticas de retenção configuráveis.

### 11\. Uma decisão que considero especialmente importante

Eu não faria o AgentScope depender do Langfuse nem do OpenTelemetry para representar toda a execução.

O OpenTelemetry seria o padrão de transporte e instrumentação. O modelo canônico seria o contrato de domínio. O PostgreSQL seria a fonte de verdade da plataforma.

Isso evita três problemas:

* Agentes que não suportam OpenTelemetry continuam podendo ser monitorados por adaptadores.

* Informações específicas de cada fornecedor não se perdem.

* O MCP não fica acoplado a uma ferramenta de observabilidade.

Minha recomendação final: comece pelo Source Discovery e pelo modelo canônico de eventos. Não comece pelo dashboard nem pelo MCP. Se a coleta e a normalização estiverem corretas, ambos serão relativamente simples de construir.

### Próximo passo: definir o contrato de eventos

Eu seguiria agora para uma especificação técnica do `AgentScope`, começando pelo modelo canônico.

A primeira versão deveria definir formalmente `Session`, `Agent`, `Event`, `Trace`, `Span`, `TokenUsage`, `Cost` e `ToolCall`, incluindo seus relacionamentos, cardinalidades, ciclo de vida, versionamento e regras de consistência.

Esse contrato será a fundação para todos os adaptadores e para as seis tools do MCP.

