# Da auditoria interna à análise de dados: como essa trajetória moldou minha visão sobre qualidade de dados

Quando conto que trabalhei com auditoria interna antes de entrar na área de dados, a reação costuma ser de estranhamento. As pessoas imaginam que são campos completamente diferentes. E em termos de ferramentas, são mesmo. Mas em termos de mentalidade, a sobreposição é maior do que parece.

Este texto é sobre o que a auditoria me ensinou que nenhum curso de Python ou SQL teria ensinado.

## O que auditoria é de verdade

Auditoria interna, na prática, é investigação. Você recebe um processo, um número, uma afirmação, e precisa responder: isso é verdade? De onde veio? Alguém poderia ter manipulado? O controle funciona como deveria?

Para responder a essas perguntas, você desenvolve um instinto para inconsistência. Quando um número não bate com outro, você não assume que é coincidência. Você investiga. Quando um processo tem uma etapa que ninguém documenta direito, você desconfia. Quando a evidência que te entregam é sempre a mesma, sempre limpa, sempre perfeita, você começa a achar estranho.

Esse instinto é exatamente o que falta em muitos pipelines de dados.

## Dado sem contexto não é dado

A pergunta que aprendi a fazer antes de usar qualquer número em auditoria foi: de onde veio isso?

Não o nome do sistema. O caminho completo: quem gerou, quando, com qual processo, passou por quais mãos antes de chegar até mim. Essa cadeia de custódia era o que separava uma evidência confiável de uma evidência perigosa.

Quando comecei a construir pipelines, essa pergunta voltou com força. Cada dado que entra no data lake tem uma origem, um horário de extração, uma versão do schema que estava ativa naquele momento. Se não estou registrando isso, não tenho como responder quando alguém perguntar "por que esse número mudou entre ontem e hoje?".

Por isso cada tabela que construo tem campos de metadados obrigatórios: data de ingestão, fonte dos dados, identificador da carga. Não é burocracia. É o mínimo para que o dado seja investigável.

## Quando o controle falha

Em auditoria, o pior cenário não é quando o controle falha e você percebe. É quando o controle falha e ninguém percebe.

Em dados, é a mesma coisa. Um pipeline que quebra e para é fácil de resolver. Um pipeline que continua rodando mas escreve dados errados é um desastre silencioso. As análises ficam erradas, as decisões ficam erradas, e quando alguém finalmente percebe, é difícil saber desde quando o problema existe.

Por isso passei a tratar monitoramento como parte do pipeline, não como opcional. Quantos registros foram extraídos? Esse número é compatível com o esperado? O schema recebido é o mesmo de ontem? Se não for, o pipeline para e gera alerta, não continua em silêncio.

## A diferença na prática

A mentalidade de auditoria se traduz em escolhas concretas:

**Rastreabilidade antes de performance.** Prefiro um pipeline um pouco mais lento que registra o que fez do que um pipeline rápido que não deixa rastro.

**Falha explícita antes de falha silenciosa.** Se o dado chegou com campos que não reconheço, prefiro que o processo pare com uma mensagem clara do que tente continuar e grave algo errado.

**Separação de responsabilidades.** Extração, transformação e carga ficam em etapas separadas porque, quando algo dá errado, preciso saber exatamente onde. Misturar tudo numa função grande economiza linhas de código e dificulta investigação.

**Histórico imutável.** A camada Bronze, com os dados brutos, nunca é sobrescrita. Se a transformação tiver um bug, o dado original ainda está lá. Isso é o equivalente de dados do "arquivo" em auditoria: você sempre pode voltar à fonte primária.

## O que mudou

Antes de trabalhar com dados, eu sabia verificar processos. Depois que entrei na área, aprendi as ferramentas. A combinação das duas coisas mudou como abordo cada projeto.

Quando alguém traz um dashboard com números que parecem estranhos, minha primeira reação não é ajustar o visual. É perguntar: de onde veio esse dado? Quando foi a última carga? Existe algum registro do que aconteceu no pipeline nessa data?

Na maioria das vezes, a resposta a pelo menos uma dessas perguntas é "não sei" ou "não existe". E é aí que começa o trabalho real.
