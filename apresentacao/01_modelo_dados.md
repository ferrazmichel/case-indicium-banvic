# Modelo de Dados - BanVic (Diagrama ER)

## Diagrama Entidade-Relacionamento (Modelo Atual)

```mermaid
erDiagram
    AGENCIAS {
        int cod_agencia PK
        string nome
        string endereco
        string cidade
        string uf
        date data_abertura
        string tipo_agencia
    }

    CLIENTES {
        int cod_cliente PK
        string primeiro_nome
        string ultimo_nome
        string email
        string tipo_cliente
        datetime data_inclusao
        string cpfcnpj
        date data_nascimento
        string endereco
        string cep
    }

    COLABORADORES {
        int cod_colaborador PK
        string primeiro_nome
        string ultimo_nome
        string email
        string cpf
        date data_nascimento
        string endereco
        string cep
    }

    COLABORADOR_AGENCIA {
        int cod_colaborador FK
        int cod_agencia FK
    }

    CONTAS {
        int num_conta PK
        int cod_cliente FK
        int cod_agencia FK
        int cod_colaborador FK
        string tipo_conta
        datetime data_abertura
        float saldo_total
        float saldo_disponivel
        datetime data_ultimo_lancamento
    }

    PROPOSTAS_CREDITO {
        int cod_proposta PK
        int cod_cliente FK
        int cod_colaborador FK
        datetime data_entrada_proposta
        float taxa_juros_mensal
        float valor_proposta
        float valor_financiamento
        float valor_entrada
        float valor_prestacao
        int quantidade_parcelas
        int carencia
        string status_proposta
    }

    TRANSACOES {
        int cod_transacao PK
        int num_conta FK
        datetime data_transacao
        string nome_transacao
        float valor_transacao
    }

    AGENCIAS ||--o{ COLABORADOR_AGENCIA : "lotação"
    COLABORADORES ||--o{ COLABORADOR_AGENCIA : "trabalha em"
    CLIENTES ||--o{ CONTAS : "possui"
    AGENCIAS ||--o{ CONTAS : "vinculada a"
    COLABORADORES ||--o{ CONTAS : "gerencia"
    CONTAS ||--o{ TRANSACOES : "movimenta"
    CLIENTES ||--o{ PROPOSTAS_CREDITO : "solicita"
    COLABORADORES ||--o{ PROPOSTAS_CREDITO : "analisa"
```

## Volumetria dos Dados

| Tabela | Registros | Observações |
|--------|-----------|-------------|
| Agências | 10 | 9 físicas + 1 digital |
| Clientes | 998 | 100% PF |
| Colaboradores | 100 | ~10 por agência |
| Colaborador↔Agência | 100 | Relação N:N |
| Contas | 999 | Saldo médio R$ 26.543 |
| Propostas de Crédito | 2.000 | Valor médio R$ 83.890 |
| Transações | 71.999 | Período: 2010-2023 |

## Indicadores-Chave Identificados nos Dados

- **460 contas (46%)** estão na agência Digital (cod 7) — indica forte migração digital
- **Crescimento exponencial** de transações: de 93 em 2010 para 36.506 em 2022
- **Propostas de crédito**: apenas 25,7% aprovadas, 23,4% em análise, 26,4% enviadas, 24,5% em validação
- **Taxa de juros média**: 1,67% a.m.
- **Pix domina** transações de saída (13.164 operações) — segunda maior categoria
