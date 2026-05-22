# Arquitetura de Dados Proposta - BanVic

## Fluxo de Dados End-to-End

```mermaid
flowchart LR
    subgraph FONTES["🏦 Fontes de Dados"]
        ERP["ERP\n(Contas, Transações)"]
        CRM["CRM\n(Clientes, Propostas)"]
        MKT["Plataforma\nMarketing"]
    end

    subgraph INGESTAO["⚙️ Ingestão"]
        EXTRACT["Extração\n(Airbyte / Fivetran)"]
        SCHEDULE["Orquestração\n(Airflow / Dagster)"]
    end

    subgraph DW["🗄️ Data Warehouse"]
        subgraph BRONZE["Camada Bronze (Raw)"]
            RAW_ERP["raw_erp.*"]
            RAW_CRM["raw_crm.*"]
            RAW_MKT["raw_mkt.*"]
        end
        subgraph SILVER["Camada Silver (Staging)"]
            STG_CLIENTES["stg_clientes"]
            STG_CONTAS["stg_contas"]
            STG_TRANSACOES["stg_transacoes"]
            STG_PROPOSTAS["stg_propostas"]
            STG_COLAB["stg_colaboradores"]
            STG_AGENCIAS["stg_agencias"]
        end
        subgraph GOLD["Camada Gold (Marts)"]
            DIM_CLIENTE["dim_clientes"]
            DIM_AGENCIA["dim_agencias"]
            DIM_COLAB["dim_colaboradores"]
            DIM_TEMPO["dim_tempo"]
            FACT_TRANS["fct_transacoes"]
            FACT_CRED["fct_propostas_credito"]
            FACT_SALDO["fct_saldos"]
        end
    end

    subgraph CONSUMO["📊 Consumo"]
        BI["Dashboards\n(Power BI / Metabase)"]
        ADHOC["Análises Ad-hoc\n(SQL / Python)"]
        REPORT["Relatórios\nRegulamentares"]
    end

    FONTES --> INGESTAO
    INGESTAO --> BRONZE
    BRONZE --> SILVER
    SILVER --> GOLD
    GOLD --> CONSUMO
```

## Arquitetura Medallion (Bronze → Silver → Gold)

```mermaid
flowchart TD
    subgraph BRONZE["🥉 BRONZE - Dados Brutos"]
        direction LR
        B1["Cópia fiel das fontes"]
        B2["Sem transformação"]
        B3["Histórico completo"]
        B4["Append-only"]
    end

    subgraph SILVER["🥈 SILVER - Dados Limpos"]
        direction LR
        S1["Tipagem correta"]
        S2["Deduplicação"]
        S3["Padronização nomes"]
        S4["Validações de qualidade"]
        S5["Joins básicos"]
    end

    subgraph GOLD["🥇 GOLD - Modelos Analíticos"]
        direction LR
        G1["Dimensional Modeling"]
        G2["Métricas de negócio"]
        G3["Agregações prontas"]
        G4["SLA de atualização"]
    end

    BRONZE --> |"dbt / SQL"| SILVER
    SILVER --> |"dbt / SQL"| GOLD
```

## Stack Tecnológica Recomendada

```mermaid
graph TD
    subgraph FERRAMENTAS["Stack de Ferramentas"]
        A["Armazenamento\nBigQuery / Snowflake / PostgreSQL"]
        B["Transformação\ndbt (data build tool)"]
        C["Orquestração\nAirflow / Dagster"]
        D["Ingestão\nAirbyte / Fivetran"]
        E["Qualidade de Dados\ndbt tests / Great Expectations"]
        F["Visualização\nPower BI / Metabase / Looker"]
        G["Versionamento\nGit / GitHub"]
        H["Documentação\ndbt docs / Data Catalog"]
    end
```

## Governança e Acessos por Área

```mermaid
flowchart LR
    subgraph AREAS["Áreas do BanVic"]
        TEC["Tecnologia\n(Admin)"]
        COM["Comercial\n(Leitura Gold)"]
        CRE["Crédito\n(Leitura Gold)"]
        FIN["Financeiro\n(Leitura Gold)"]
        CEO["Diretoria\n(Dashboards)"]
    end

    subgraph ACESSO["Níveis de Acesso"]
        FULL["Full Access\n(Bronze+Silver+Gold)"]
        ANALYTICS["Analytics Access\n(Gold only)"]
        VIEW["Viewer Access\n(Dashboards only)"]
    end

    TEC --> FULL
    COM --> ANALYTICS
    CRE --> ANALYTICS
    FIN --> ANALYTICS
    CEO --> VIEW
```
