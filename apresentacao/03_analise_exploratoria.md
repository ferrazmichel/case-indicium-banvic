# Análise Exploratória dos Dados - BanVic
## Material de Apoio à Apresentação

### Visão Geral dos Dados

| Tabela | Registros | Período | Descrição |
|--------|-----------|---------|-----------|
| `agencias` | 10 | 2010-2015 | 9 físicas + 1 digital |
| `clientes` | 998 | 2010-2023 | 100% Pessoa Física |
| `colaboradores` | 100 | - | Distribuídos em 10 agências |
| `contas` | 999 | 2010-2023 | Saldo médio R$ 26.543 |
| `propostas_credito` | 2.000 | 2010-2022 | Valor médio R$ 83.890 |
| `transacoes` | 71.999 | 2010-2023 | 15 tipos de transação |

---

### Crescimento de Transações (por ano)

| Ano | Transações | Crescimento |
|-----|-----------|-------------|
| 2010 | 93 | - |
| 2011 | 367 | +295% |
| 2012 | 734 | +100% |
| 2013 | 1.249 | +70% |
| 2014 | 1.503 | +20% |
| 2015 | 1.897 | +26% |
| 2016 | 2.604 | +37% |
| 2017 | 3.554 | +36% |
| 2018 | 3.945 | +11% |
| 2019 | 5.428 | +38% |
| 2020 | 5.783 | +7% |
| 2021 | 7.777 | +34% |
| 2022 | 36.506 | +369% |
| 2023 | 559 | (parcial) |

**Insight**: Crescimento exponencial, especialmente em 2022 (+369%) — provável impacto da adoção do Pix e digitalização.

---

### Distribuição de Transações por Tipo

| Tipo | Quantidade | % Total | Volume (R$) |
|------|-----------|---------|-------------|
| Compra Crédito | 24.977 | 34,7% | -R$ 1.326.534 |
| Compra Débito | 17.662 | 24,5% | -R$ 941.594 |
| Pix - Realizado | 13.164 | 18,3% | -R$ 6.756.866 |
| Pix - Recebido | 5.134 | 7,1% | +R$ 3.064.088 |
| Depósito em espécie | 4.866 | 6,8% | +R$ 441.166 |
| Saque | 2.879 | 4,0% | -R$ 761.840 |
| TED - Recebido | 1.005 | 1,4% | +R$ 24.383.836 |
| Pagamento de boleto | 452 | 0,6% | -R$ 515.913 |
| Transferência CC - Crédito | 441 | 0,6% | +R$ 258.544 |
| Estorno de Debito | 403 | 0,6% | +R$ 25.195 |
| DOC - Recebido | 402 | 0,6% | +R$ 13.750.175 |
| Transferência CC - Débito | 303 | 0,4% | -R$ 150.798 |
| TED - Realizado | 130 | 0,2% | -R$ 3.411.210 |
| DOC - Realizado | 91 | 0,1% | -R$ 2.326.490 |
| Pix Saque | 90 | 0,1% | -R$ 26.305 |

**Insights**:
- Compras (crédito + débito) representam 59% das transações
- Pix já é o 3º tipo mais frequente e movimenta o maior volume de saída
- TED recebido concentra o maior volume financeiro (R$ 24M)

---

### Análise de Propostas de Crédito

| Status | Quantidade | % | Valor Médio |
|--------|-----------|---|-------------|
| Enviada | 527 | 26,4% | - |
| Aprovada | 514 | 25,7% | - |
| Validação documentos | 491 | 24,5% | - |
| Em análise | 468 | 23,4% | - |

**Insights**:
- Distribuição quase uniforme entre status → indica possível **gargalo no funil** (muitas propostas paradas)
- Taxa de aprovação de apenas **25,7%** pode indicar critérios restritivos ou problemas de qualidade nas propostas
- **Valor médio de proposta: R$ 83.890** com taxa de 1,67% a.m.
- **Média de 61 parcelas** (≈ 5 anos)

---

### Concentração por Agência

| Agência | Contas | % Total |
|---------|--------|---------|
| Agência Digital (cod 7) | 460 | **46,0%** |
| Agência Matriz (cod 1) | 119 | 11,9% |
| Agência Tatuapé (cod 2) | 101 | 10,1% |
| Agência Campinas (cod 3) | 76 | 7,6% |
| Agência Osasco (cod 4) | 65 | 6,5% |
| Agência Porto Alegre (cod 5) | 61 | 6,1% |
| Agência Rio de Janeiro (cod 6) | 52 | 5,2% |
| Agência Jardins (cod 8) | 30 | 3,0% |
| Agência Florianópolis (cod 9) | 30 | 3,0% |
| Agência Recife (cod 10) | 5 | 0,5% |

**Insight crítico**: A Agência Digital concentra **46% de todas as contas** — o BanVic é, na prática, um banco digital com agências físicas de apoio. Isso reforça a necessidade urgente de uma estratégia de dados robusta para o canal digital.

---

### Oportunidades Identificadas nos Dados

1. **Otimização do funil de crédito**: 74% das propostas NÃO estão aprovadas — entender o bottleneck gera valor imediato
2. **Segmentação digital vs. físico**: com 46% dos clientes no digital, estratégias diferenciadas por canal são essenciais
3. **Previsão de fluxo de caixa**: com 72k+ transações históricas, modelos preditivos são viáveis
4. **Cross-sell**: clientes com alto saldo e poucas propostas de crédito são oportunidade comercial
5. **Detecção de anomalias**: volume transacional permite identificar padrões suspeitos

---

### Qualidade dos Dados Observada

| Aspecto | Status | Observação |
|---------|--------|------------|
| Completude | ⚠️ | Necessário verificar nulls em produção |
| Consistência de tipos | ⚠️ | Datas com formatos inconsistentes (microsegundos em 2022) |
| Unicidade | ✅ | PKs parecem únicas |
| Relacionamentos | ✅ | FKs consistentes entre tabelas |
| Atualidade | ⚠️ | Dados até jan/2023, verificar latência real |

---

*Este material complementa a apresentação principal e serve como evidência analítica da proposta.*
