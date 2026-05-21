# Google Cloud Platform para quem está começando: o que aprendi no primeiro ano usando BigQuery

Quando comecei a usar o BigQuery de verdade, não o tutorial, mas de verdade, com dados de produção e custos reais, cometi erros que eu gostaria que alguém tivesse me contado antes.

Este texto não é um resumo da documentação. É o que aprendi no campo, errando, pagando algumas faturas desnecessárias e entendendo por que certas coisas que funcionam bem no PostgreSQL se comportam de forma completamente diferente aqui.

## BigQuery não é um banco de dados relacional

Esse foi o primeiro ajuste mental que precisei fazer, e demorou mais do que deveria.

BigQuery é um data warehouse colunar. Isso muda como você escreve queries, como você modela os dados e como você pensa em custo. Em um banco relacional, você normaliza para evitar redundância. No BigQuery, você frequentemente desnormaliza, usando campos repetidos, arrays e structs, porque o custo de joins em tabelas muito grandes pode ser alto e porque o armazenamento colunar lida bem com campos aninhados.

A primeira vez que rodei um `SELECT *` numa tabela grande sem perceber o que estava fazendo, a fatura do dia foi um susto. Aprendi na hora que no BigQuery você paga pelo volume de dados lido, não pelo tempo de execução.

## O modelo de custo na prática

Essa é a coisa mais importante sobre BigQuery que ninguém fala logo no começo: **você paga pelos bytes lidos**, não pelo tempo que a query demora.

Isso tem implicações concretas:

Selecionar só os campos que você precisa não é só boa prática, é economia direta. Um `SELECT campo_a, campo_b` numa tabela com 50 colunas pode custar dezenas de vezes menos do que `SELECT *`.

Filtros funcionam para reduzir custo, mas só quando aplicados em colunas de partição ou cluster. Um `WHERE status = 'ativo'` numa coluna sem particionamento ainda vai ler a tabela inteira.

Queries em tabelas de preview no console do BigQuery também consomem cota. Aquele "Visualizar" que parece inofensivo está rodando uma query.

## Particionamento e clustering

Particionar por data é o básico. Se a sua tabela tem um campo de data e as queries sempre filtram por período, essa tabela deveria ser particionada. O BigQuery vai ler apenas as partições que o filtro cobre.

```sql
CREATE TABLE projeto.dataset.pedidos
PARTITION BY DATE(data_pedido)
AS SELECT * FROM fonte_original;
```

Clustering vai um nível além. Você define uma ou mais colunas para ordenar os dados dentro de cada partição. Quando a query filtra por essas colunas, o BigQuery pula blocos que não correspondem ao filtro.

Na prática: se você sempre filtra por `id_cartorio` além da data, clustere por `id_cartorio`. O ganho pode ser expressivo em tabelas grandes.

## Permissões e projetos

O GCP organiza tudo em projetos. Cada projeto tem seu próprio conjunto de recursos, permissões e faturamento.

Uma coisa que aprendi: é importante separar o projeto de desenvolvimento do projeto de produção. Não só por segurança, mas porque queries de teste e exploração em produção aparecem na fatura de produção. Com projetos separados, você consegue ver exatamente o que cada ambiente está custando.

Permissões no BigQuery são granulares: você pode dar acesso a um dataset específico, a uma tabela específica, ou só para leitura. Usar `roles/bigquery.dataViewer` para analistas que só precisam consultar é mais seguro do que dar acesso de editor no projeto inteiro.

## A integração com o resto do GCP

O BigQuery não existe isolado. Parte do valor dele está em como se conecta ao resto da plataforma.

**Cloud Storage** é onde os dados brutos ficam antes de entrar no BigQuery. O padrão que uso é salvar os arquivos Parquet no GCS e carregar no BigQuery via `LOAD DATA` ou via tabelas externas. Isso mantém um backup acessível dos dados brutos independente do BigQuery.

**Dataflow** processa os dados antes de chegarem ao BigQuery quando o volume é alto ou quando a transformação é complexa demais para fazer direto no SQL.

**Cloud Scheduler + Cloud Functions** substitui com folga um cron job simples. Para pipelines leves que precisam rodar em horário fixo, essa combinação é mais simples do que subir um Airflow inteiro.

**IAM (Identity and Access Management)** controla quem acessa o quê. Entender o modelo de permissões do GCP cedo evita dor de cabeça depois. O princípio de menor privilégio funciona bem aqui: cada serviço e cada usuário tem acesso só ao que precisa.

## O que eu faria diferente se começasse hoje

Ativaria o **BigQuery BI Engine** desde o início para dashboards com acesso frequente. Reduz latência e pode reduzir custo em workloads de leitura intensiva.

Configuraria **alertas de custo** no primeiro dia, não depois do primeiro susto com a fatura.

Leria a documentação de **slots** e **reservations** antes de assumir que o modelo on-demand é sempre a melhor opção para workloads previsíveis.

E documentaria os datasets desde o início. Metadados no BigQuery são fáceis de adicionar e fazem muita diferença quando o time cresce e outras pessoas precisam entender o que cada tabela contém.

## Conclusão

O GCP tem uma curva de aprendizado real, mas é menos íngreme do que parece quando você entende o modelo mental por trás. BigQuery não é um banco de dados relacional mais rápido. É uma ferramenta diferente, com forças diferentes, e entender isso cedo muda a qualidade do que você consegue construir com ela.
