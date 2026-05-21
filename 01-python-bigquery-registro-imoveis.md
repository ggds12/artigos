# Como uso Python e BigQuery para automatizar análises no setor de registro de imóveis

O setor de registro de imóveis gera uma quantidade enorme de dados. Pedidos de certidão, escrituras, matrículas, movimentações financeiras de cartórios em todo o país. O problema é que esses dados chegam de fontes completamente diferentes: sistemas legados, APIs, planilhas, bancos relacionais com décadas de histórico.

Quando comecei a trabalhar com engenharia de dados na ONR, uma das primeiras coisas que percebi foi que a maioria das análises que os times precisavam fazer era manual. Alguém exportava um relatório, abria outro sistema, cruzava os dados na mão, e no dia seguinte o número já estava desatualizado. Não por falta de interesse em automatizar, mas porque nunca tinha existido uma camada centralizada que reunisse tudo num lugar.

Esse texto é sobre como resolvi esse problema usando Python e BigQuery.

## O ponto de partida

Antes de escrever qualquer código, precisei entender o que existia. Havia dados em SQL Server, dados em MySQL, dados em APIs REST e dados no Google Datastore. Cada fonte tinha seu esquema, sua cadência de atualização e suas peculiaridades.

A primeira decisão foi simples: tudo iria para o BigQuery, em três camadas.

A camada **Bronze** recebe os dados brutos, sem transformação, exatamente como vieram da fonte. Isso existe por um motivo prático: se a transformação tiver um bug, você ainda tem o dado original.

A camada **Silver** tem os dados limpos e transformados. Tipos corretos, nulos tratados, campos padronizados. É aqui que o dado começa a ter forma.

A camada **Gold** é o que os analistas usam. Tabelas agregadas, métricas calculadas, visões prontas para consumo no Power BI ou direto no BigQuery.

## Como o pipeline funciona

Para cada fonte de dados, existe um pipeline em Python que segue a mesma estrutura:

```python
def extract(reference_date: date) -> list[dict]:
    # lê da fonte original
    ...

def transform(records: list[dict], reference_date: date) -> list[dict]:
    # aplica regras de negócio e padronização
    ...

def load(records: list[dict], table: str, project: str) -> None:
    # escreve no BigQuery
    client = bigquery.Client(project=project)
    errors = client.insert_rows_json(table, records)
    if errors:
        raise RuntimeError(f"Erros ao inserir: {errors}")
```

Essa separação parece óbvia, mas faz diferença quando você precisa depurar. Se a análise está errada, você sabe exatamente onde olhar: o extract retornou o dado certo? A transform aplicou a regra correta? O load escreveu no lugar certo?

## Particionamento e por que ele importa

Uma coisa que aprendi cedo é que no BigQuery você paga pelo volume de dados lido. Um `SELECT *` numa tabela de 50 bilhões de linhas custa caro. Por isso todas as tabelas são particionadas por data de referência.

Na prática, isso significa que a query:

```sql
SELECT
  id_cartorio,
  SUM(valor_pedido) AS total
FROM `projeto.silver.pedidos`
WHERE DATE(reference_date) = '2024-01-15'
GROUP BY 1
```

vai ler apenas a partição daquele dia, não a tabela inteira. Em tabelas grandes, isso reduz custo e tempo de execução de forma significativa.

## O que automatizamos

Com essa estrutura em funcionamento, alguns processos que antes eram manuais viraram rotinas automáticas:

**Monitoramento de volume por cartório:** antes era feito na mão, comparando relatórios de meses diferentes. Agora é uma query agendada que compara o volume do dia com a média dos últimos 30 dias e sinaliza quando há desvio relevante.

**Atualização de indicadores nacionais:** dados que vinham de APIs externas com atraso de semanas agora chegam com um dia de defasagem.

**Auditoria de carga:** cada execução registra quantos registros foram extraídos, transformados e carregados, com timestamp e status. Se algo deu errado, existe um histórico de quando parou de funcionar.

## O que ainda é difícil

Automatizar a extração é a parte fácil. O que ainda exige atenção manual são as mudanças de esquema na fonte. Quando um sistema legado adiciona ou remove uma coluna sem aviso, o pipeline quebra e alguém precisa investigar e ajustar.

A solução que estou desenvolvendo é validar o esquema antes de transformar, comparando os campos recebidos com os campos esperados, e falhar de forma explicativa quando algo muda. Melhor o pipeline quebrar com uma mensagem clara do que silenciosamente gravar dados errados.

## Conclusão

Python e BigQuery resolveram um problema real aqui: dados que antes existiam em silos e chegavam com dias ou semanas de atraso agora estão centralizados, atualizados e acessíveis. O ganho não foi só técnico. Os times passaram a confiar mais nos números porque sabem de onde eles vêm e quando foram atualizados.

Esse contexto de confiança no dado é o que separa um dashboard que as pessoas usam de um dashboard que as pessoas ignoram.
