# Análise de Churn de Clientes Bancários — Tech Challenge Fase 3

Projeto desenvolvido pelo **Grupo 51** na **Pós-Tech Data Analytics (FIAP)** com o objetivo de construir uma pipeline de dados em nuvem na **AWS** e responder a 10 perguntas analíticas sobre evasão (churn) de clientes bancários.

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
```

### Componentes AWS Utilizados

* **Amazon S3 (`fiap-postech-f3-churn-2026`):** armazenamento dos arquivos de entrada (`input/`), das camadas do pipeline (`output/bronze/` e `output/silver/`) e dos resultados de consultas (`athena-results/`).
* **AWS Glue Visual ETL (`etl-churn`):** ingestão do CSV para a camada Bronze, padronização de schema (`Change Schema`) e transformação via `SQL Query` para geração da camada Silver.
* **AWS Glue Data Catalog (`bank_churn_db`):** catalogação das tabelas `churn_bronze` e `churn_silver`.
* **AWS Glue Interactive Session Notebook (`Glue 6.0` / `PySpark`):** leitura da tabela Silver via `DynamicFrame`, tipagem, criação de faixas analíticas, diagnóstico de qualidade e valores extremos (IQR), consultas via Spark SQL e teste estatístico de independência.
* **Amazon Athena:** execução direta de consultas SQL sobre a camada Silver catalogada.

---

## Dependências e Ambiente

Este projeto foi desenvolvido para execução no **AWS Glue Studio (Interactive Sessions)** utilizando o kernel **Glue PySpark**:

* **Versão do Glue:** `6.0` (`%glue_version 6.0`)
* **Compute:** `G.1X` com `3` workers (`%number_of_workers 3`, `%idle_timeout 10`)
* **Bibliotecas utilizadas:**
  * `awsglue` e `pyspark` (`SparkContext`, `GlueContext`, `Job`, `F`, `IntegerType`, `DoubleType`, `LongType`)
  * `numpy` e `pandas`
  * `math` (biblioteca padrão do Python, usada em `math.erfc` para o teste Qui-Quadrado e V de Cramér sem necessidade de `scipy`, que não vem pré-instalado no Glue Notebook)
* **Recursos AWS necessários:**
  * Bucket **Amazon S3** `fiap-postech-f3-churn-2026` (`input/`, `output/bronze/`, `output/silver/` e `athena-results/`)
  * Job **AWS Glue ETL** `etl-churn` executado para gerar a camada Silver e atualizar o catálogo
  * Banco e tabela no **Glue Data Catalog**: `bank_churn_db.churn_silver`

---

## Como Executar

1. **Preparar os dados e o catálogo na AWS:**
   * Confirme que os arquivos de origem estão no bucket S3 e execute o job visual `etl-churn` no AWS Glue para gerar/atualizar a camada Silver e a tabela `bank_churn_db.churn_silver`.
2. **Abrir o notebook no AWS Glue Studio:**
   * Acesse o AWS Glue Studio, abra o notebook `Análise de Churn.ipynb` e conecte ao kernel **Glue PySpark**.
3. **Conferir os parâmetros:**
   * Na seção **2. Parâmetros Centralizados**, verifique `DATABASE_NAME = "bank_churn_db"`, `TABELA_SILVER = "churn_silver"` e `BUCKET = "fiap-postech-f3-churn-2026"`.
4. **Executar as células em ordem:**
   * Rode a configuração da sessão, a leitura via `DynamicFrame`, a conversão e tipagem (`df_analise`), o diagnóstico de qualidade/IQR, as consultas em Spark SQL e o cálculo estatístico de gênero.
5. **Encerrar a sessão ao terminar:**
   * Execute `%stop_session
