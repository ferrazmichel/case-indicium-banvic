# README - Proposta de Solução de Dados BanVic
## Processo Seletivo Analytics Engineering - Indicium

---

## 📁 Estrutura dos Arquivos

```
apresentacao/
├── 00_apresentacao_completa.md    ← Apresentação principal (documento completo)
├── 01_modelo_dados.md             ← Diagrama ER + volumetria dos dados
├── 02_arquitetura_dados.md        ← Diagramas de arquitetura (Mermaid)
├── 03_analise_exploratoria.md     ← EDA: insights dos dados do BanVic
├── 04_dicionario_dados.md         ← Dicionário de dados do modelo proposto
├── 05_projeto_dbt_conceitual.md   ← Estrutura conceitual do projeto dbt
└── 06_governanca_qualidade.md     ← Framework de governança e qualidade
```

---

## 🎯 Como Usar Este Material

### Para a Apresentação
O arquivo principal é o **`00_apresentacao_completa.md`** — ele contém toda a proposta estruturada nos 5 requisitos do desafio, com diagramas Mermaid embutidos.

### Materiais de Apoio
Os arquivos 01-06 são materiais complementares que aprofundam cada aspecto da proposta e podem ser usados como referência durante a apresentação ou enviados como anexos.

### Visualização dos Diagramas
Os diagramas estão em formato **Mermaid** e podem ser visualizados:
- Diretamente no VS Code (extensão Mermaid)
- No GitHub (renderiza Mermaid nativamente)
- Em [mermaid.live](https://mermaid.live) para exportar como imagem
- Em ferramentas de apresentação como Reveal.js, Marp, ou Slidev

---

## 📋 Checklist de Requisitos Atendidos

- [x] **1. Entendimento do problema** — Dores mapeadas, limitações do modelo atual, riscos identificados
- [x] **2. Proposta de solução** — Organização dos dados (Medallion), preparação para análise (Star Schema), perguntas de negócio respondidas
- [x] **3. Arquitetura de dados** — Fluxo end-to-end, stack tecnológica, camadas, relacionamento entre áreas
- [x] **4. Consumo e análise** — Dashboards propostos, ferramentas de BI, canais por público
- [x] **5. Evolução e sustentabilidade** — Qualidade de dados, governança, roadmap pós-piloto

---

## 🛠️ Ferramentas para Converter em Slides

Se desejar converter para formato de apresentação:

```bash
# Usando Marp (Markdown → Slides)
npm install -g @marp-team/marp-cli
marp 00_apresentacao_completa.md --html --allow-local-files

# Usando Slidev (Vue-powered slides)
npm init slidev

# Usando reveal-md
npm install -g reveal-md
reveal-md 00_apresentacao_completa.md
```

---

## 📊 Dados Utilizados

Os dados em `banvic_data/` foram analisados para embasar a proposta:
- 10 agências (9 físicas + 1 digital)
- 998 clientes (PF)
- 100 colaboradores
- 999 contas (saldo médio R$ 26.543)
- 2.000 propostas de crédito (valor médio R$ 83.890)
- 71.999 transações (período 2010-2023)
