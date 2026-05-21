# Dashboard no Power BI: do dado bruto à decisão, um guia para analistas júnior

A maioria dos tutoriais de Power BI começa do lugar errado. Eles abrem uma planilha arrumada, conectam na ferramenta, arrastam alguns campos e mostram um gráfico. Parece simples. E você fica olhando achando que o seu problema é não saber usar a ferramenta.

Não é.

O dado real tem nulos onde não deveria ter. Tem datas em três formatos diferentes dependendo de qual sistema exportou. Tem colunas com nomes que só fazem sentido para quem trabalha na empresa há cinco anos. Tem duplicatas que parecem ser o mesmo registro mas são linhas distintas com motivo legítimo para existirem.

Este guia é sobre o que acontece antes do visual bonito, e por que isso determina se o seu dashboard vai ser usado ou ignorado.

## Antes de abrir o Power BI

A qualidade do dashboard é diretamente proporcional à qualidade do dado que alimenta ele.

Isso soa óbvio, mas a maioria dos problemas que vejo em trabalhos de analistas júnior não são problemas de visualização. São problemas de dado mal tratado que chegou até a ferramenta sem que ninguém percebesse. O gráfico está bonito, mas o número está errado.

Antes de conectar o Power BI em qualquer fonte, vale responder:

- De onde vem cada campo que você vai usar?
- Qual é a granularidade do dado? Uma linha por pedido? Por dia? Por cliente?
- Existem registros duplicados e, se sim, por quê?
- Quais campos podem ser nulos e o que isso significa para a análise?

Essas perguntas parecem chatas no começo. Ficam essenciais quando o seu gestor questiona um número no meio de uma reunião.

## O que o Power Query faz e o que não é responsabilidade dele

O Power Query, editor de transformações do Power BI, é poderoso para ajustes simples: renomear colunas, mudar tipos, remover linhas vazias, fazer merge entre tabelas.

Mas ele não é o lugar certo para regras de negócio complexas ou transformações pesadas. Se você tem dados que chegam de um sistema legado com lógica específica de cálculo, considere fazer essa transformação antes, no banco de dados ou num script Python, e entregar ao Power BI um dado já tratado.

Power Query que faz muita coisa vira uma fonte de problemas difíceis de rastrear.

## Modelagem: por que o modelo estrela existe

O modelo estrela é a base de qualquer Power BI bem feito. A ideia é simples: você tem uma tabela de fatos no centro (pedidos, vendas, transações) e tabelas de dimensão ao redor (clientes, produtos, datas, regiões).

Por que isso importa? Porque o Power BI calcula medidas sobre a tabela de fatos e usa as dimensões para filtrar e segmentar. Quando o modelo está certo, as medidas funcionam de forma consistente em qualquer visual.

O erro mais comum que vejo é colocar tudo numa tabela só. Funciona para análises simples, mas começa a dar problema quando você precisa filtros cruzados, comparações de período ou medidas que dependem de contexto de outra tabela.

Uma regra prática: se você está copiando o mesmo campo em várias tabelas, provavelmente está na hora de criar uma dimensão.

## DAX: o mínimo que você precisa saber

DAX é a linguagem de medidas do Power BI. Não precisa dominar tudo de uma vez, mas alguns conceitos mudam a qualidade do que você consegue construir.

**CALCULATE** é a função mais importante. Ela avalia uma expressão num contexto de filtro modificado. Quase toda medida útil passa por ela em algum momento.

**Contexto de filtro vs contexto de linha** é a distinção que confunde mais gente. Entender que uma medida é calculada dentro de um contexto (os filtros ativos naquele visual) é o que explica por que o mesmo campo somado em dois lugares diferentes pode dar resultados diferentes.

**Medidas vs colunas calculadas** têm propósitos distintos. Medidas são calculadas em tempo de execução, no contexto dos filtros. Colunas calculadas são materializadas no modelo e consomem memória. Para KPIs e agregações, use medidas.

## Quando o dado muda e o dashboard quebra

Acontece. Uma coluna é renomeada na fonte. Um sistema começa a gravar um valor que antes não existia. Um campo que era string vira número.

O dashboard quebra ou, pior, continua mostrando algo que parece correto mas não é.

Para reduzir esse risco:

Documente de onde cada campo vem e qual a transformação aplicada. Mesmo um comentário simples no Power Query já ajuda.

Teste os extremos: o que acontece se um campo vier nulo? Se uma tabela vier vazia? Se uma data vier no futuro?

Não confie que a fonte vai estar sempre no formato esperado. Valide na entrada.

## Checklist antes de publicar

Antes de publicar um dashboard, vale passar por estas perguntas:

- Os números batem com outra fonte conhecida?
- Os filtros funcionam corretamente em todos os visuais?
- O dashboard funciona bem em tela menor (celular, tablet)?
- Existe uma forma de saber quando os dados foram atualizados pela última vez?
- Se o gestor perguntar de onde vem um número, você consegue responder em menos de dois minutos?

Se a resposta a alguma dessas for "não sei", é melhor resolver antes de publicar do que depois de alguém questionar numa reunião.

## Conclusão

Power BI é uma ferramenta. O que determina se um dashboard é útil não é o domínio da ferramenta, é o entendimento do dado e do problema que você está tentando resolver.

Analistas júnior costumam focar muito no visual e pouco no modelo. Mudar essa ordem de prioridade faz mais diferença do que aprender qualquer função nova do DAX.
