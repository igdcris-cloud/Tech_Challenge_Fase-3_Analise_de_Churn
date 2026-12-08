# Análise de Churn de Clientes Bancários — Tech Challenge Fase 3

Projeto desenvolvido pelo grupo na **Pós-Tech Data Analytics (FIAP)** com o objetivo de construir uma pipeline de dados em nuvem na **AWS** e responder a 10 perguntas analíticas sobre evasão (churn) de clientes bancários.

---

## Arquitetura da Solução

O fluxo segue a estruturação em camadas (**Bronze** e **Silver**) integrada ao catálogo de metadados e consultas SQL:

```text
[Dados Brutos CSV]
        │
        ▼
┌───────────────────┐
│    Amazon S3      │  Bucket: fiap-postech-f3-churn-2026
│  (input / output) │  Camadas: Bronze (bruto) e Silver (tratado)
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│   AWS Glue ETL    │  Job Visual: etl-churn
│  & Data Catalog   │  Banco: bank_churn_db (churn_bronze / churn_silver)
└─────────┬─────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
┌─────────┐ ┌───────────────────────────┐
│ Amazon  │ │    AWS Glue Notebook      │
│ Athena  │ │ (PySpark + Spark SQL)     │
└─────────┘ └───────────────────────────┘
