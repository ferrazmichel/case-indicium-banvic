---
marp: true
theme: default
paginate: true
header: "BanVic | Proposta de Dados"
footer: "Analytics Engineering — Indicium"
style: |
  section { font-size: 24px; }
  h1 { color: #1a365d; }
  h2 { color: #2c5282; }
  table { font-size: 20px; }
---

# 🏦 Proposta de Solução de Dados — BanVic
### Desafio Analytics Engineering | Processo Seletivo Indicium

---

## Agenda

1. Entendimento do Problema
2. Proposta de Solução
3. Arquitetura de Dados
4. Consumo e Análise
5. Evolução e Sustentabilidade

---

## 1. Entendimento do Problema

### 1.1 Principais Dores do BanVic

| Dor | Impacto |
|-----|---------|
| **Dados fragmentados** entre ERP, CRM e Marketing | Visão inconsistente do cliente e das operações |
| **Análises manuais** em planilhas | Lentidão, erros humanos, impossibilidade de escalar |
| **Sem arquitetura de dados** definida | Cada área cria seus próprios números |
| **Ausência de BI estruturado** | Decisões baseadas em intuição, não em evidências |
| **Múltiplas fontes de verdade** | Divergência em métricas críticas (inadimplência, rentabilidade) |

### 1.2 Por Que o Modelo Atual é Limitado?

- **Não escala**: com 72.000+ transações e crescimento exponencial (93 em 2010 → 36.506 em 2022), planilhas não suportam o volume
- **Não é auditável**: sem histórico de transformações, não há rastreabilidade
- **Não é reprodutível**: cada analista pode chegar a números diferentes
- **Não é governado**: sem controle de acesso, qualquer pessoa modifica dados
- **Latência alta**: tempo entre o dado ser gerado e estar disponível para decisão é muito grande

### 1.3 Riscos de Continuar no Modelo Atual

```mermaid
graph TD
    A["Manter modelo atual"] --> B["Decisões de crédito baseadas em dados desatualizados"]
    A --> C["Risco regulatório: BACEN exige rastreabilidade"]
    A --> D["Perda de competitividade: concorrentes usam dados em tempo real"]
    A --> E["Ineficiência operacional crescente"]
    A --> F["Impossibilidade de escalar a operação digital"]
    B --> G["💰 Aumento da inadimplência"]
    C --> H["⚖️ Multas e sanções"]
    D --> I["📉 Perda de market share"]
```

---

## 2. Proposta de Solução

### 2.1 Como Organizar os Dados

Proposta de **Modelagem Dimensional** com abordagem **Medallion Architecture** (Bronze → Silver → Gold):

| Camada | Função | Exemplos |
|--------|--------|----------|
| **Bronze (Raw)** | Cópia fiel das fontes, sem transformação | `raw_erp.transacoes`, `raw_crm.clientes` |
| **Silver (Staging)** | Limpeza, tipagem, deduplicação, padronização | `stg_clientes`, `stg_transacoes`, `stg_propostas` |
| **Gold (Marts)** | Modelos dimensionais prontos para consumo | `dim_clientes`, `fct_transacoes`, `fct_propostas_credito` |

### 2.2 Modelo Dimensional Proposto (Star Schema)

```mermaid
erDiagram
    DIM_CLIENTES {
        int sk_cliente PK
        int cod_cliente NK
        string nome_completo
        string tipo_cliente
        string faixa_etaria
        string regiao
        date data_inclusao
        int tempo_como_cliente_meses
    }

    DIM_AGENCIAS {
        int sk_agencia PK
        int cod_agencia NK
        string nome_agencia
        string cidade
        string uf
        string tipo_agencia
        date data_abertura
    }

    DIM_COLABORADORES {
        int sk_colaborador PK
        int cod_colaborador NK
        string nome_completo
        string agencia_lotacao
        string cargo
    }

    DIM_TEMPO {
        int sk_tempo PK
        date data
        int ano
        int mes
        int trimestre
        string nome_mes
        string dia_semana
        boolean eh_dia_util
    }

    DIM_TIPO_TRANSACAO {
        int sk_tipo_transacao PK
        string nome_transacao
        string categoria
        string direcao
    }

    FCT_TRANSACOES {
        int sk_transacao PK
        int sk_cliente FK
        int sk_agencia FK
        int sk_tempo FK
        int sk_tipo_transacao FK
        int num_conta
        float valor_transacao
    }

    FCT_PROPOSTAS_CREDITO {
        int sk_proposta PK
        int sk_cliente FK
        int sk_colaborador FK
        int sk_tempo FK
        float valor_proposta
        float valor_financiamento
        float valor_entrada
        float taxa_juros_mensal
        int quantidade_parcelas
        string status_proposta
        int dias_em_analise
    }

    FCT_SALDOS_DIARIOS {
        int sk_cliente FK
        int sk_agencia FK
        int sk_tempo FK
        float saldo_total
        float saldo_disponivel
    }

    DIM_CLIENTES ||--o{ FCT_TRANSACOES : ""
    DIM_AGENCIAS ||--o{ FCT_TRANSACOES : ""
    DIM_TEMPO ||--o{ FCT_TRANSACOES : ""
    DIM_TIPO_TRANSACAO ||--o{ FCT_TRANSACOES : ""
    DIM_CLIENTES ||--o{ FCT_PROPOSTAS_CREDITO : ""
    DIM_COLABORADORES ||--o{ FCT_PROPOSTAS_CREDITO : ""
    DIM_TEMPO ||--o{ FCT_PROPOSTAS_CREDITO : ""
    DIM_CLIENTES ||--o{ FCT_SALDOS_DIARIOS : ""
    DIM_AGENCIAS ||--o{ FCT_SALDOS_DIARIOS : ""
    DIM_TEMPO ||--o{ FCT_SALDOS_DIARIOS : ""
```

### 2.3 Perguntas de Negócio que a Solução Responde

#### Para a Diretoria (CEO Sofia):
- Qual o volume financeiro movimentado por mês/trimestre/ano?
- Qual a taxa de aprovação de crédito e tempo médio de análise?
- Quais agências são mais rentáveis?

#### Para Comercial (Camila Diniz):
- Qual o perfil dos clientes que mais transacionam?
- Quais clientes têm potencial para cross-sell de crédito?
- Como está a migração de clientes para o canal digital?

#### Para Crédito (Lucas Johnson):
- Qual a taxa de conversão das propostas por status?
- Qual o ticket médio de crédito por faixa de renda/idade?
- Quais colaboradores têm melhor taxa de aprovação?

#### Para Tecnologia (André Tech):
- Qual o volume de transações por hora? (dimensionamento)
- Há anomalias ou padrões suspeitos nas transações?
- Como está a saúde dos dados (completude, consistência)?

---

## 3. Arquitetura de Dados

### 3.1 Fluxo de Dados (End-to-End)

```mermaid
flowchart LR
    subgraph FONTES["1️⃣ FONTES"]
        ERP["ERP"]
        CRM["CRM"]
        MKT["Marketing"]
    end

    subgraph INGESTAO["2️⃣ INGESTÃO"]
        AIR["Airbyte\n(EL - Extract & Load)"]
        ORCH["Dagster/Airflow\n(Orquestração)"]
    end

    subgraph TRANSFORM["3️⃣ TRANSFORMAÇÃO"]
        DBT["dbt\n(SQL + testes + docs)"]
    end

    subgraph STORAGE["4️⃣ ARMAZENAMENTO"]
        DW["Data Warehouse\n(BigQuery/Snowflake)"]
    end

    subgraph CONSUMO["5️⃣ CONSUMO"]
        BI["Power BI / Metabase"]
        SQL["SQL ad-hoc"]
        API["APIs internas"]
    end

    FONTES -->|"CDC / Batch"| INGESTAO
    INGESTAO -->|"Raw data"| STORAGE
    STORAGE -->|"Bronze → Silver → Gold"| TRANSFORM
    TRANSFORM -->|"Marts prontos"| STORAGE
    STORAGE --> CONSUMO
```

### 3.2 Stack Tecnológica Recomendada

| Etapa | Ferramenta | Justificativa |
|-------|------------|---------------|
| **Ingestão** | Airbyte (open-source) | +300 conectores, baixo custo, comunidade ativa |
| **Orquestração** | Dagster | Observabilidade nativa, tipagem de assets, ideal para dados |
| **Armazenamento** | BigQuery ou PostgreSQL | BigQuery para escala; PostgreSQL para MVP de baixo custo |
| **Transformação** | dbt (data build tool) | SQL-first, testes integrados, documentação automática, lineage |
| **Qualidade** | dbt tests + Elementary | Testes de schema, freshness, volume, anomalias |
| **Visualização** | Metabase (open-source) ou Power BI | Self-service BI, SQL nativo, dashboards interativos |
| **Versionamento** | Git + GitHub | CI/CD, code review, rastreabilidade total |
| **Catálogo** | dbt docs | Documentação automática do lineage e dicionário de dados |

### 3.3 Camadas da Arquitetura

```mermaid
graph TD
    subgraph LAYER1["Camada de Ingestão"]
        I1["Extração incremental (CDC)"]
        I2["Schedule: diário (transações) / horário (saldos)"]
        I3["Full refresh semanal (dimensões)"]
    end

    subgraph LAYER2["Camada de Armazenamento"]
        L2A["Schema: raw (Bronze)"]
        L2B["Schema: staging (Silver)"]
        L2C["Schema: marts (Gold)"]
    end

    subgraph LAYER3["Camada de Transformação"]
        T1["dbt models: staging (limpeza)"]
        T2["dbt models: intermediate (joins)"]
        T3["dbt models: marts (star schema)"]
        T4["dbt tests + freshness checks"]
    end

    subgraph LAYER4["Camada de Consumo"]
        C1["Dashboards operacionais"]
        C2["Relatórios gerenciais"]
        C3["Análises exploratórias"]
        C4["Alertas automatizados"]
    end

    LAYER1 --> LAYER2
    LAYER2 --> LAYER3
    LAYER3 --> LAYER4
```

### 3.4 Como Diferentes Áreas se Relacionam

```mermaid
flowchart TD
    subgraph ENGENHARIA["Engenharia de Dados"]
        ENG1["Mantém pipelines"]
        ENG2["Garante SLA de dados"]
        ENG3["Monitora qualidade"]
    end

    subgraph ANALYTICS["Analytics"]
        ANA1["Cria modelos no dbt"]
        ANA2["Define métricas"]
        ANA3["Valida com negócio"]
    end

    subgraph NEGOCIO["Áreas de Negócio"]
        NEG1["Consome dashboards"]
        NEG2["Solicita novas métricas"]
        NEG3["Valida regras"]
    end

    ENGENHARIA -->|"Dados disponíveis e confiáveis"| ANALYTICS
    ANALYTICS -->|"Modelos documentados e testados"| NEGOCIO
    NEGOCIO -->|"Feedback e novas demandas"| ANALYTICS
    ANALYTICS -->|"Novos requisitos técnicos"| ENGENHARIA
```

---

## 4. Consumo e Análise

### 4.1 Como os Dados Seriam Consumidos

| Público | Canal | Frequência | Exemplo |
|---------|-------|------------|---------|
| **Diretoria** | Dashboard executivo | Diário | KPIs: volume transacional, taxa aprovação crédito, AUM |
| **Gerentes de Agência** | Dashboard operacional | Tempo real | Saldos, metas, propostas pendentes |
| **Analistas** | SQL + Notebooks | Ad-hoc | Segmentação de clientes, análise de churn |
| **Compliance** | Relatórios automatizados | Mensal | Relatórios BACEN, anti-fraude |
| **Marketing** | Dashboard de campanhas | Semanal | Performance, base elegível, conversão |

### 4.2 Dashboards Propostos

#### Dashboard 1: Visão Executiva
- Volume financeiro total (entradas vs. saídas)
- Evolução da base de clientes
- Taxa de aprovação de crédito
- Saldo médio por agência
- Top 10 clientes por movimentação

#### Dashboard 2: Operação de Crédito (Projeto Piloto)
- Funil de propostas: Enviada → Validação → Análise → Aprovada
- Tempo médio em cada etapa
- Valor médio x taxa de juros x parcelas
- Performance por colaborador
- Segmentação de clientes que solicitam crédito

#### Dashboard 3: Operacional por Agência
- Transações por tipo (Pix, TED, DOC, etc.)
- Evolução de saldos
- Migração digital (% transações no canal digital)
- Comparativo entre agências

### 4.3 Ferramentas para Área de Negócio

| Ferramenta | Uso | Público |
|------------|-----|---------|
| **Metabase / Power BI** | Dashboards self-service | Gestores e analistas |
| **dbt docs** | Dicionário de dados e lineage | Analistas e tech |
| **Jupyter/Colab** | Análises exploratórias | Analistas de dados |
| **Alertas (Slack/Email)** | Notificações de anomalias | Todos |

---

## 5. Evolução e Sustentabilidade

### 5.1 Como Garantir Dados Confiáveis

```mermaid
graph TD
    subgraph QUALIDADE["Pilares de Qualidade"]
        Q1["✅ Testes Automatizados\n(not_null, unique, relationships, accepted_values)"]
        Q2["📊 Monitoramento de Freshness\n(dados atualizados no SLA)"]
        Q3["🔍 Anomaly Detection\n(volume, distribuição, schema changes)"]
        Q4["📝 Documentação Viva\n(dbt docs gerado automaticamente)"]
        Q5["🔒 Controle de Acesso\n(RBAC por camada e área)"]
    end
```

**Estratégias concretas:**
- **dbt tests** em cada model: `not_null`, `unique`, `relationships`, `accepted_values`
- **Freshness checks**: alertas quando dados não atualizam no prazo
- **CI/CD**: toda alteração passa por code review + testes antes de ir a produção
- **Data contracts**: acordos formais entre produtores e consumidores de dados
- **Observabilidade**: Elementary ou Monte Carlo para monitorar saúde dos dados

### 5.2 Como Evitar Divergências

| Problema | Solução |
|----------|---------|
| Cada área calcula receita diferente | **Métricas centralizadas** no dbt (single source of truth) |
| Dados duplicados | **Deduplicação** na camada Silver + testes de unicidade |
| Definições ambíguas | **Dicionário de dados** mantido no dbt docs |
| Alterações não controladas | **Git + CI/CD**: nenhuma mudança sem aprovação |
| Dados desatualizados | **SLAs definidos** + alertas automáticos |

### 5.3 Próximos Passos Após o Projeto Piloto

```mermaid
gantt
    title Roadmap de Dados BanVic
    dateFormat  YYYY-MM
    axisFormat %b/%Y

    section Fase 1 - Piloto Crédito
    Setup infraestrutura (DW + dbt)     :2025-01, 2025-02
    Ingestão dados de crédito           :2025-02, 2025-03
    Modelos dimensionais crédito        :2025-03, 2025-04
    Dashboard de crédito                :2025-04, 2025-05
    Validação com negócio               :2025-05, 2025-05

    section Fase 2 - Expansão
    Ingestão transações + contas        :2025-05, 2025-06
    Modelos transacionais               :2025-06, 2025-07
    Dashboard operacional               :2025-07, 2025-08
    Self-service BI                     :2025-08, 2025-09

    section Fase 3 - Maturidade
    Data Quality automatizado           :2025-09, 2025-10
    Alertas e anomalias                 :2025-10, 2025-11
    Catálogo de dados                   :2025-11, 2025-12
    Governança formal                   :2025-12, 2026-01

    section Fase 4 - Avançado
    Machine Learning (score crédito)    :2026-01, 2026-03
    Real-time streaming                 :2026-03, 2026-05
    Data Mesh (domínios)                :2026-05, 2026-07
```

### 5.4 Critérios de Sucesso do Projeto Piloto

| Métrica | Meta |
|---------|------|
| Tempo de geração de relatório de crédito | De 2 dias → 5 minutos |
| Divergência entre áreas | Zero (fonte única de verdade) |
| Cobertura de testes de dados | > 90% dos models |
| SLA de atualização | Dados do dia anterior disponíveis às 8h |
| Adoção pelo negócio | > 3 áreas consumindo dashboards ativamente |

---

## Resumo da Proposta

| Requisito | Entrega |
|-----------|---------|
| Entendimento do problema | Mapeamento de 5 dores críticas + riscos quantificados |
| Proposta de solução | Medallion Architecture + Star Schema dimensional |
| Arquitetura de dados | Pipeline completo: Airbyte → DW → dbt → BI |
| Consumo e análise | 3 dashboards + self-service + alertas |
| Evolução | Roadmap de 4 fases (18 meses) com critérios de sucesso |

---

*Proposta elaborada para o processo seletivo de Analytics Engineering — Indicium*
