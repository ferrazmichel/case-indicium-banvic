# Projeto dbt - Estrutura Conceitual
## Demonstração da Organização de Código para Transformação

Esta é a estrutura proposta para o projeto dbt que implementaria a camada de transformação:

```
banvic_dbt/
├── dbt_project.yml
├── models/
│   ├── staging/                    # Camada Silver
│   │   ├── _staging_models.yml     # Schema + testes
│   │   ├── stg_agencias.sql
│   │   ├── stg_clientes.sql
│   │   ├── stg_colaboradores.sql
│   │   ├── stg_contas.sql
│   │   ├── stg_propostas_credito.sql
│   │   └── stg_transacoes.sql
│   │
│   ├── intermediate/               # Joins e lógica intermediária
│   │   ├── int_cliente_conta.sql
│   │   └── int_colaborador_agencia.sql
│   │
│   └── marts/                      # Camada Gold
│       ├── core/
│       │   ├── dim_clientes.sql
│       │   ├── dim_agencias.sql
│       │   ├── dim_colaboradores.sql
│       │   ├── dim_tempo.sql
│       │   └── dim_tipo_transacao.sql
│       │
│       └── financeiro/
│           ├── fct_transacoes.sql
│           ├── fct_propostas_credito.sql
│           └── fct_saldos_diarios.sql
│
├── tests/                          # Testes customizados
│   └── assert_valor_transacao_nao_zero.sql
│
├── macros/                         # Funções reutilizáveis
│   └── calcular_faixa_etaria.sql
│
└── seeds/                          # Dados estáticos
    └── mapeamento_tipo_transacao.csv
```

---

## Exemplo: `stg_clientes.sql`

```sql
-- models/staging/stg_clientes.sql
WITH source AS (
    SELECT * FROM {{ source('raw_erp', 'clientes') }}
),

renamed AS (
    SELECT
        cod_cliente,
        TRIM(primeiro_nome) AS primeiro_nome,
        TRIM(ultimo_nome) AS ultimo_nome,
        CONCAT(TRIM(primeiro_nome), ' ', TRIM(ultimo_nome)) AS nome_completo,
        LOWER(TRIM(email)) AS email,
        tipo_cliente,
        CAST(data_inclusao AS TIMESTAMP) AS data_inclusao,
        cpfcnpj,
        CAST(data_nascimento AS DATE) AS data_nascimento,
        endereco,
        REGEXP_REPLACE(cep, '[^0-9]', '') AS cep
    FROM source
)

SELECT * FROM renamed
```

---

## Exemplo: `dim_clientes.sql`

```sql
-- models/marts/core/dim_clientes.sql
WITH stg_clientes AS (
    SELECT * FROM {{ ref('stg_clientes') }}
),

contas AS (
    SELECT * FROM {{ ref('stg_contas') }}
),

final AS (
    SELECT
        {{ dbt_utils.generate_surrogate_key(['stg_clientes.cod_cliente']) }} AS sk_cliente,
        stg_clientes.cod_cliente,
        stg_clientes.nome_completo,
        stg_clientes.tipo_cliente,
        stg_clientes.email,
        stg_clientes.data_inclusao,
        stg_clientes.data_nascimento,
        
        -- Faixa etária
        CASE
            WHEN DATE_DIFF(CURRENT_DATE(), data_nascimento, YEAR) < 25 THEN '< 25 anos'
            WHEN DATE_DIFF(CURRENT_DATE(), data_nascimento, YEAR) BETWEEN 25 AND 35 THEN '25-35 anos'
            WHEN DATE_DIFF(CURRENT_DATE(), data_nascimento, YEAR) BETWEEN 36 AND 45 THEN '36-45 anos'
            WHEN DATE_DIFF(CURRENT_DATE(), data_nascimento, YEAR) BETWEEN 46 AND 55 THEN '46-55 anos'
            ELSE '55+ anos'
        END AS faixa_etaria,
        
        -- Tempo como cliente
        DATE_DIFF(CURRENT_DATE(), stg_clientes.data_inclusao, MONTH) AS tempo_como_cliente_meses,
        
        -- Tem conta ativa?
        CASE WHEN contas.cod_cliente IS NOT NULL THEN TRUE ELSE FALSE END AS possui_conta
        
    FROM stg_clientes
    LEFT JOIN contas ON stg_clientes.cod_cliente = contas.cod_cliente
)

SELECT * FROM final
```

---

## Exemplo: `fct_propostas_credito.sql`

```sql
-- models/marts/financeiro/fct_propostas_credito.sql
WITH propostas AS (
    SELECT * FROM {{ ref('stg_propostas_credito') }}
),

dim_clientes AS (
    SELECT * FROM {{ ref('dim_clientes') }}
),

dim_colaboradores AS (
    SELECT * FROM {{ ref('dim_colaboradores') }}
),

dim_tempo AS (
    SELECT * FROM {{ ref('dim_tempo') }}
),

final AS (
    SELECT
        {{ dbt_utils.generate_surrogate_key(['propostas.cod_proposta']) }} AS sk_proposta,
        dim_clientes.sk_cliente,
        dim_colaboradores.sk_colaborador,
        dim_tempo.sk_tempo,
        propostas.valor_proposta,
        propostas.valor_financiamento,
        propostas.valor_entrada,
        propostas.taxa_juros_mensal,
        propostas.valor_prestacao,
        propostas.quantidade_parcelas,
        propostas.carencia,
        propostas.status_proposta,
        
        -- Métricas derivadas
        propostas.valor_financiamento - propostas.valor_proposta AS valor_juros_total,
        DATE_DIFF(CURRENT_DATE(), propostas.data_entrada_proposta, DAY) AS dias_desde_entrada
        
    FROM propostas
    LEFT JOIN dim_clientes ON propostas.cod_cliente = dim_clientes.cod_cliente
    LEFT JOIN dim_colaboradores ON propostas.cod_colaborador = dim_colaboradores.cod_colaborador
    LEFT JOIN dim_tempo ON CAST(propostas.data_entrada_proposta AS DATE) = dim_tempo.data
)

SELECT * FROM final
```

---

## Exemplo: Schema com Testes (`_staging_models.yml`)

```yaml
version: 2

models:
  - name: stg_clientes
    description: "Clientes do BanVic com dados limpos e padronizados"
    columns:
      - name: cod_cliente
        description: "Identificador único do cliente"
        tests:
          - unique
          - not_null
      - name: email
        tests:
          - not_null
      - name: tipo_cliente
        tests:
          - accepted_values:
              values: ['PF', 'PJ']

  - name: stg_propostas_credito
    description: "Propostas de crédito padronizadas"
    columns:
      - name: cod_proposta
        tests:
          - unique
          - not_null
      - name: cod_cliente
        tests:
          - not_null
          - relationships:
              to: ref('stg_clientes')
              field: cod_cliente
      - name: status_proposta
        tests:
          - accepted_values:
              values: ['Enviada', 'Validação documentos', 'Em análise', 'Aprovada']
      - name: valor_proposta
        tests:
          - not_null

  - name: stg_transacoes
    description: "Transações financeiras padronizadas"
    columns:
      - name: cod_transacao
        tests:
          - unique
          - not_null
      - name: num_conta
        tests:
          - not_null
          - relationships:
              to: ref('stg_contas')
              field: num_conta

sources:
  - name: raw_erp
    description: "Dados brutos do ERP BanVic"
    tables:
      - name: agencias
        loaded_at_field: data_abertura
      - name: clientes
        loaded_at_field: data_inclusao
      - name: colaboradores
      - name: colaborador_agencia
      - name: contas
        loaded_at_field: data_abertura
      - name: propostas_credito
        loaded_at_field: data_entrada_proposta
        freshness:
          warn_after: {count: 24, period: hour}
          error_after: {count: 48, period: hour}
      - name: transacoes
        loaded_at_field: data_transacao
        freshness:
          warn_after: {count: 12, period: hour}
          error_after: {count: 24, period: hour}
```

---

*Esta estrutura demonstra como o dbt organizaria as transformações com testes, documentação e lineage automáticos.*
