# Governança e Qualidade de Dados - BanVic
## Framework de Sustentabilidade da Solução

---

## Modelo de Governança Proposto

```mermaid
flowchart TD
    subgraph GOV["Governança de Dados"]
        direction TB
        
        subgraph PESSOAS["👥 Pessoas"]
            DO["Data Owner\n(Área de Negócio)"]
            DS["Data Steward\n(Analytics Engineer)"]
            DC["Data Consumer\n(Analistas/Gestores)"]
        end
        
        subgraph PROCESSOS["⚙️ Processos"]
            CR["Code Review\n(toda mudança)"]
            CI["CI/CD\n(testes automáticos)"]
            DOC["Documentação\n(dbt docs)"]
            SLA["SLAs de\nAtualização"]
        end
        
        subgraph TECNOLOGIA["🔧 Tecnologia"]
            GIT["Git\n(versionamento)"]
            TEST["dbt tests\n(qualidade)"]
            MON["Monitoramento\n(alertas)"]
            RBAC["RBAC\n(controle acesso)"]
        end
    end
```

---

## Matriz RACI - Responsabilidades

| Atividade | Eng. Dados | Analytics Eng. | Negócio | Diretoria |
|-----------|:----------:|:--------------:|:-------:|:---------:|
| Definir métricas de negócio | C | A | R | I |
| Criar/manter pipelines de ingestão | R | C | I | I |
| Desenvolver modelos dbt | C | R | C | I |
| Validar dados e regras | I | A | R | I |
| Monitorar qualidade | R | A | I | I |
| Aprovar acessos | C | I | C | R |
| Documentar dicionário de dados | I | R | C | I |
| Responder incidentes de dados | R | A | I | I |

**R** = Responsável | **A** = Aprovador | **C** = Consultado | **I** = Informado

---

## Framework de Qualidade de Dados

### Dimensões de Qualidade Monitoradas

```mermaid
graph LR
    subgraph DQ["Data Quality Dimensions"]
        COMP["Completude\n(% campos preenchidos)"]
        UNIQ["Unicidade\n(sem duplicatas)"]
        VALID["Validade\n(formatos corretos)"]
        FRESH["Freshness\n(atualização no prazo)"]
        CONS["Consistência\n(regras entre tabelas)"]
        ACUR["Acurácia\n(valores realistas)"]
    end
```

### Testes Automatizados por Camada

| Camada | Tipo de Teste | Exemplo | Frequência |
|--------|---------------|---------|------------|
| Bronze → Silver | Schema | Colunas esperadas existem? | A cada execução |
| Silver | Not null | `cod_cliente IS NOT NULL` | A cada execução |
| Silver | Unique | `cod_transacao` sem duplicatas | A cada execução |
| Silver | Relationships | FK existe na tabela pai | A cada execução |
| Silver | Accepted values | `status IN ('Aprovada', 'Enviada'...)` | A cada execução |
| Gold | Business rules | `saldo_disponivel <= saldo_total` | A cada execução |
| Gold | Volume | Nº de registros dentro do esperado | Diário |
| Gold | Freshness | Último dado < 24h | Contínuo |

---

## Política de Controle de Acesso (RBAC)

| Role | Camada Bronze | Camada Silver | Camada Gold | Dashboards |
|------|:---:|:---:|:---:|:---:|
| **Admin** (Engenharia) | ✅ R/W | ✅ R/W | ✅ R/W | ✅ |
| **Analytics Engineer** | ✅ Read | ✅ R/W | ✅ R/W | ✅ |
| **Analista de Dados** | ❌ | ✅ Read | ✅ Read | ✅ |
| **Gestor/Negócio** | ❌ | ❌ | ✅ Read | ✅ |
| **Executivo** | ❌ | ❌ | ❌ | ✅ |

### Dados Sensíveis (LGPD)

| Dado | Classificação | Tratamento |
|------|--------------|------------|
| CPF/CNPJ | PII - Crítico | Mascaramento (apenas últimos 4 dígitos) |
| Email | PII | Acesso restrito a roles específicas |
| Endereço | PII | Disponível apenas como CEP/Região nas dimensões |
| Nome completo | PII | Disponível para roles com justificativa |
| Transações | Financeiro - Sensível | Agregado nas camadas Gold; detalhe com controle |

---

## SLAs de Dados

| Dataset | Frequência de Atualização | SLA | Alerta |
|---------|--------------------------|-----|--------|
| Transações | Diária (batch noturno) | Dados D-1 disponíveis até 08:00 | Slack + Email |
| Saldos | Diária | Atualizado até 07:00 | Slack + Email |
| Propostas de crédito | Diária | Dados D-1 até 09:00 | Slack |
| Clientes (dimensão) | Semanal (full refresh) | Domingo 06:00 | Email |
| Agências (dimensão) | Mensal | 1º dia útil do mês | - |

---

## Plano de Resposta a Incidentes

```mermaid
flowchart TD
    A["🚨 Alerta disparado"] --> B{Tipo de falha?}
    B -->|Freshness| C["Pipeline atrasado"]
    B -->|Volume| D["Dados faltantes ou excesso"]
    B -->|Schema| E["Estrutura mudou na fonte"]
    B -->|Teste falhou| F["Regra de negócio violada"]
    
    C --> G["Verificar orquestrador\n(Dagster/Airflow)"]
    D --> H["Comparar com baseline\n(últimos 7 dias)"]
    E --> I["Verificar fonte\n(ERP mudou schema?)"]
    F --> J["Investigar dados\n(anomalia real ou regra errada?)"]
    
    G --> K["Correção + Re-run"]
    H --> K
    I --> L["Adaptar staging model"]
    J --> M["Ajustar teste ou escalar para negócio"]
    
    K --> N["✅ Validar + Comunicar stakeholders"]
    L --> N
    M --> N
```

---

## Métricas de Saúde da Plataforma

| Indicador | Meta | Como Medir |
|-----------|------|-----------|
| % de testes passando | > 99% | dbt test results |
| SLA de freshness atingido | > 95% | Monitoramento Elementary |
| Tempo médio de resolução de incidentes | < 2h | Tracking no Jira/Linear |
| Cobertura de documentação | 100% dos models Gold | dbt docs coverage |
| Adoção (queries no DW) | Crescimento MoM | Query logs |

---

*Este framework garante que a solução de dados permaneça confiável, governada e sustentável ao longo do tempo.*
