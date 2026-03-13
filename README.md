# Case Técnico --- Ingestão Natureza Jurídica (CNPJ / Receita Federal) --- Apache Airflow ---

Este projeto implementa uma DAG no Apache Airflow para ingestão do
dataset **Natureza Jurídica (CNPJ)** disponibilizado pela Receita
Federal via WebDAV.
Olar
------------------------------------------------------------------------

##  Objetivo

Desenvolver uma DAG que:

1.  Realize o download do arquivo `Naturezas.zip` referente ao mês
    **2025-12**
2.  Extraia o conteúdo do arquivo compactado
3.  Gere um arquivo **CSV separado por ponto-e-vírgula (;)**, contendo
    header sem caracteres especiais

------------------------------------------------------------------------

##  Output Gerado

Arquivo final:

    output/natureza_juridica/2025-12/natureza_juridica.csv

### Estrutura do CSV

  Coluna               Descrição
  -------------------- --------------------------------
  codigo               Código da Natureza Jurídica
  descricao            Descrição da Natureza Jurídica
  arquivo_ano_mes      Ano-mês do dataset ingerido
  ingestao_timestamp   Timestamp UTC da execução

### Observações Técnicas

-   Encoding: UTF-8
-   Delimitador: `;`
-   Header sem caracteres especiais
-   Arquivo particionado por ano-mês
-   Timestamp único por execução

------------------------------------------------------------------------

##  Arquitetura da DAG

A DAG executa as seguintes etapas:

1.  Download resiliente via `curl` (com retry e validação de integridade
    do arquivo)
2.  Extração do arquivo ZIP
3.  Transformação do arquivo original para CSV padronizado
4.  Escrita do output particionado por `ano_mes`

Configurações principais:

-   `max_active_runs = 1`
-   `catchup = False`
-   Parametrização via Airflow Variables
-   Reprocessamento controlado por mês

------------------------------------------------------------------------

##  Configuração de Variáveis (Airflow → Admin → Variables)

### Obrigatória

-   `RFB_CNPJ_WEBDAV_TOKEN`\
    Token do WebDAV utilizado para autenticação (Basic Auth --- usuário
    = token; senha vazia).

### Opcionais (com valor default no código)

-   `RFB_CNPJ_ANO_MES`\
    Default: `2025-12`

-   `RFB_CNPJ_BASE_URL`\
    Default:\
    `https://arquivos.receitafederal.gov.br/public.php/webdav`

Caso não sejam definidas, os valores padrão serão utilizados.

------------------------------------------------------------------------

##  Como Executar

Na raiz do projeto:

    docker compose up -d

Acessar Airflow:

    http://localhost:8080

Ativar a DAG:

    ingestao_natureza_juridica

Executar manualmente via botão **Trigger DAG**.

------------------------------------------------------------------------

##  Estrutura do Projeto

    case-airflow-natureza-juridica/
    │
    ├── dags/
    │   └── ingestao_natureza_juridica.py
    ├── data/
    ├── output/
    │   └── natureza_juridica/
    ├── docker-compose.yaml
    ├── print_dag.png
    └── README.md

------------------------------------------------------------------------

##  Evidência de Execução

O arquivo `print_dag.png` contém o print da execução bem-sucedida da DAG
no Airflow.

------------------------------------------------------------------------

##  Considerações Técnicas

-   Pipeline parametrizado via Airflow Variables
-   Output particionado por ano-mês
-   CSV padronizado em UTF-8
-   Header sanitizado
-   Controle de retries no download
-   Estrutura preparada para reprocessamento mensal

------------------------------------------------------------------------

##  Conclusão

A solução atende aos critérios solicitados no case técnico, garantindo
ingestão controlada, padronização do output e organização do ambiente
para futuras execuções.
