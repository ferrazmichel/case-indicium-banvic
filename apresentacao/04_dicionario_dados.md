# Dicionário de Dados - BanVic
## Proposta de Documentação para Governança

---

## Tabela: `dim_clientes`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_cliente | INT | Surrogate key | Auto-incremento |
| cod_cliente | INT | Chave natural (ERP) | Identificador único do cliente no ERP |
| nome_completo | VARCHAR | Nome completo | Concatenação de primeiro_nome + ultimo_nome |
| tipo_cliente | VARCHAR | PF ou PJ | Classificação da pessoa |
| faixa_etaria | VARCHAR | Faixa de idade | Calculado: <25, 25-35, 36-45, 46-55, 55+ |
| regiao | VARCHAR | Região do endereço | Extraído do CEP |
| data_inclusao | TIMESTAMP | Data de cadastro | Data original do ERP |
| tempo_como_cliente_meses | INT | Meses desde inclusão | DATEDIFF(meses, data_inclusao, CURRENT_DATE) |

---

## Tabela: `dim_agencias`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_agencia | INT | Surrogate key | Auto-incremento |
| cod_agencia | INT | Código da agência | Identificador único |
| nome_agencia | VARCHAR | Nome comercial | Ex: "Agência Digital" |
| cidade | VARCHAR | Cidade sede | - |
| uf | VARCHAR(2) | UF | Sigla do estado |
| tipo_agencia | VARCHAR | Física ou Digital | Classificação do canal |
| data_abertura | DATE | Data de inauguração | - |

---

## Tabela: `dim_colaboradores`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_colaborador | INT | Surrogate key | Auto-incremento |
| cod_colaborador | INT | Código do colaborador | Identificador único |
| nome_completo | VARCHAR | Nome completo | Concatenação |
| agencia_lotacao | VARCHAR | Agência de trabalho | Join com colaborador_agencia |

---

## Tabela: `dim_tempo`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_tempo | INT | Surrogate key | YYYYMMDD |
| data | DATE | Data completa | - |
| ano | INT | Ano | EXTRACT(YEAR) |
| mes | INT | Mês (1-12) | EXTRACT(MONTH) |
| trimestre | INT | Trimestre (1-4) | CEIL(mes/3) |
| nome_mes | VARCHAR | Nome do mês | "Janeiro", "Fevereiro"... |
| dia_semana | VARCHAR | Dia da semana | "Segunda", "Terça"... |
| eh_dia_util | BOOLEAN | É dia útil? | Exclui sábados, domingos e feriados |

---

## Tabela: `dim_tipo_transacao`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_tipo_transacao | INT | Surrogate key | Auto-incremento |
| nome_transacao | VARCHAR | Nome original | Ex: "Pix - Realizado" |
| categoria | VARCHAR | Agrupamento | "Transferência", "Compra", "Saque", "Depósito" |
| direcao | VARCHAR | Entrada ou Saída | Baseado no sinal do valor |

---

## Tabela: `fct_transacoes`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_transacao | INT | Surrogate key | Auto-incremento |
| sk_cliente | INT | FK dim_clientes | Via num_conta → contas → cliente |
| sk_agencia | INT | FK dim_agencias | Via num_conta → contas → agencia |
| sk_tempo | INT | FK dim_tempo | Extraído de data_transacao |
| sk_tipo_transacao | INT | FK dim_tipo_transacao | Mapeamento nome_transacao |
| num_conta | INT | Número da conta | Referência direta |
| valor_transacao | DECIMAL(15,2) | Valor em R$ | Positivo = entrada, Negativo = saída |

**Granularidade**: Uma linha por transação individual.

---

## Tabela: `fct_propostas_credito`
| Coluna | Tipo | Descrição | Regra de Negócio |
|--------|------|-----------|------------------|
| sk_proposta | INT | Surrogate key | Auto-incremento |
| sk_cliente | INT | FK dim_clientes | cod_cliente |
| sk_colaborador | INT | FK dim_colaboradores | cod_colaborador (analista) |
| sk_tempo | INT | FK dim_tempo | data_entrada_proposta |
| valor_proposta | DECIMAL(15,2) | Valor solicitado | - |
| valor_financiamento | DECIMAL(15,2) | Valor total financiado | Inclui juros |
| valor_entrada | DECIMAL(15,2) | Entrada paga | valor_financiamento - valor_proposta |
| taxa_juros_mensal | DECIMAL(6,4) | Taxa a.m. | Em formato decimal (0.0167 = 1.67%) |
| quantidade_parcelas | INT | Nº de parcelas | - |
| status_proposta | VARCHAR | Status atual | "Enviada", "Validação documentos", "Em análise", "Aprovada" |
| dias_em_analise | INT | Dias desde entrada | DATEDIFF(CURRENT_DATE, data_entrada) se não aprovada |

**Granularidade**: Uma linha por proposta de crédito.

---

## Métricas de Negócio (Definições Centralizadas)

| Métrica | Fórmula | Descrição |
|---------|---------|-----------|
| **Taxa de Aprovação** | COUNT(Aprovadas) / COUNT(Total) | % de propostas aprovadas sobre total |
| **Ticket Médio Crédito** | AVG(valor_proposta) WHERE status = 'Aprovada' | Valor médio das propostas aprovadas |
| **Volume Transacional** | SUM(ABS(valor_transacao)) | Soma absoluta de todas as transações |
| **Saldo Médio por Agência** | AVG(saldo_total) GROUP BY agencia | Média de saldos por agência |
| **Mix Digital** | COUNT(contas digital) / COUNT(total contas) | % de contas na agência digital |
| **Tempo Médio Análise** | AVG(dias_em_analise) | Dias médios para processar proposta |

---

*Este dicionário de dados serve como contrato entre produtores e consumidores, garantindo uma única definição para cada métrica e campo.*
