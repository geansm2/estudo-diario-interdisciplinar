---
sessao: 20
data: 2026-12-06
titulo: "Estimandos causais, diagramas acíclicos direcionados e limites da identificação"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada e desembrulhado do JSON bruto (skip_notification); fórmulas reconstruídas em LaTeX; links de citação sem URL, DOIs preservados no texto."
---

# Sessão de estudo 20

## Tema

Estimandos causais, diagramas acíclicos direcionados e limites da identificação

Campo principal: fundamentos do conhecimento, método científico e estatística.

Conexões: decisão sob incerteza, psicologia social, desenho experimental e filosofia da ciência.

## 1. Artigo para leitura

### Referência

Título: Elucidating some common biases in randomized controlled trials using directed acyclic graphs

Autores: Erin E. Gabriel, Alex Ocampo e Arvid Sjölander

Periódico: European Journal of Epidemiology

Publicação: recebido em 27 de dezembro de 2024, aceito em 14 de agosto de 2025. Publicação de 2025, com versão modificada em 2026.

Texto integral em acesso aberto: PubMed Central

DOI: 10.1007/s10654-025-01298-7

O texto integral está disponível legalmente em acesso aberto no PubMed Central. Trata-se de um artigo metodológico revisado por pares. [PubMed Central (PMC)]

### Problema de pesquisa

Ensaios clínicos randomizados são frequentemente tratados como fonte superior de evidência causal. Na prática, ensaios reais podem apresentar não adesão ao tratamento, ausência de cegamento e perda de participantes durante o acompanhamento.

Essas imperfeições não produzem necessariamente o mesmo tipo de viés. O efeito depende da pergunta causal formulada. O artigo analisa como diagramas acíclicos direcionados, conhecidos pela sigla DAG, ajudam a distinguir três estimandos:

1. efeito da atribuição ao tratamento, ou ITT
2. efeito do tratamento efetivamente recebido
3. efeito fisiológico, separado de efeitos comportamentais e psicológicos

### Método

Os autores constroem DAGs para diferentes configurações de ensaios clínicos. As variáveis incluem:

- $Z$: tratamento atribuído aleatoriamente
- $X$: tratamento efetivamente recebido
- $Y$: desfecho
- $U$: fatores não observados
- $S$: estado intermediário de saúde
- $X_{\text{self}}$: tratamento que o participante acredita ter recebido
- $X_{\text{cln}}$: tratamento que o profissional acredita que o participante recebeu

A análise é baseada em relações causais, caminhos de associação, bloqueio de caminhos e condições de identificação. O artigo compara cenários com cegamento, não adesão e perda de participantes. [PubMed Central (PMC)]

### Resultados e argumento central

O artigo mostra que o efeito da atribuição aleatória ao tratamento pode permanecer identificável mesmo quando existe não adesão, desde que certas condições sejam mantidas.

O efeito do tratamento efetivamente recebido é mais difícil de identificar porque o comportamento de tomar ou não tomar o tratamento pode depender de características que também afetam o desfecho.

O efeito fisiológico, definido como efeito direto que não passa pelas crenças do participante ou do clínico, geralmente não é identificável apenas com os dados do ensaio. Mesmo um ensaio randomizado e cego pode não fornecer informação suficiente para separar todos os caminhos fisiológicos, comportamentais e psicológicos.

Na presença de perda de participantes, os autores mostram que nenhum dos estimandos analisados é automaticamente identificável sem hipóteses adicionais. [PubMed Central (PMC)]

### Limitações

O artigo trabalha com modelos causais idealizados. As variáveis são simplificadas e alguns processos complexos são representados por relações binárias.

A identificação depende das setas incluídas ou excluídas no DAG. Um diagrama mal especificado pode produzir uma conclusão incorreta mesmo quando a matemática posterior é correta.

Os autores não oferecem uma solução universal para perdas, não adesão ou ausência de cegamento. Em vários casos, recomendam análise de sensibilidade ou obtenção de limites em vez de uma estimativa pontual.

O artigo é metodológico. Ele não apresenta um novo ensaio clínico nem estima um efeito causal específico em uma população clínica.

### Classificação epistemológica

Evidência metodológica: sob um conjunto explícito de relações causais, determinados estimandos são identificáveis e outros não são.

Hipótese: as relações entre atribuição, tratamento recebido, crenças, estado de saúde e desfecho podem ser representadas adequadamente por um DAG especificado.

Modelo: um grafo causal acíclico com variáveis observadas e não observadas.

Interpretação filosófica: uma conclusão causal depende da pergunta formulada e das condições que tornam essa pergunta respondível pelos dados disponíveis.

## 2. Aula: o que significa identificar um efeito causal

### Objetivo de aprendizagem

Ao final da sessão, você deverá ser capaz de:

1. diferenciar associação, intervenção e estimando causal
2. explicar o papel de um DAG na análise de vieses
3. distinguir ITT, efeito do tratamento recebido e efeito fisiológico
4. identificar por que não adesão e perda de participantes alteram a interpretação de um experimento
5. reconhecer situações em que os dados não permitem uma estimativa causal sem hipóteses adicionais

## 3. Pré-requisitos

São úteis os seguintes conceitos:

- probabilidade condicional
- variáveis aleatórias
- regressão em nível introdutório
- noção de variável de confusão
- diferença entre correlação e causalidade

Não é necessário dominar cálculo avançado para acompanhar a aula.

## 4. Associação não é intervenção

Considere duas variáveis $X$ e $Y$.

A associação observacional pode ser escrita como:

$$
P(Y \mid X=x)
$$

Essa expressão informa a distribuição de $Y$ entre as pessoas ou unidades que apresentam $X=x$.

Uma pergunta causal é diferente:

$$
P(Y \mid do(X=x))
$$

A notação $do(X=x)$ representa uma intervenção que força $X$ a assumir o valor $x$, removendo as causas que normalmente determinariam $X$.

A diferença central é:

$$
P(Y \mid X=x) \neq P(Y \mid do(X=x))
$$

em geral.

A primeira expressão observa grupos. A segunda compara mundos contrafactuais sob uma intervenção.

## 5. O que é um DAG

Um DAG, ou grafo acíclico direcionado, representa variáveis como nós e relações causais como setas.

Exemplo simples:

$$
U \rightarrow X \rightarrow Y
$$
$$
U \rightarrow Y
$$

Nesse caso, $U$ é uma causa comum de $X$ e $Y$. O caminho:

$$
X \leftarrow U \rightarrow Y
$$

é um caminho não causal que produz associação entre $X$ e $Y$.

Se $U$ for observado, pode-se tentar bloquear esse caminho por ajuste estatístico. Se $U$ não for observado, a associação entre $X$ e $Y$ pode permanecer confundida.

O DAG não é uma fotografia neutra dos dados. Ele incorpora uma teoria sobre as relações causais.

## 6. Caminhos, confusão e colisores

### 6.1 Caminho de confusão

Considere:

$$
X \leftarrow U \rightarrow Y
$$

Esse caminho conecta $X$ e $Y$ sem que $X$ cause $Y$ por esse trajeto.

Ajustar por $U$, quando apropriado, pode bloquear a associação espúria.

### 6.2 Caminho causal

Considere:

$$
X \rightarrow M \rightarrow Y
$$

Aqui, $M$ é um mediador. O efeito de $X$ sobre $Y$ passa por $M$.

Ajustar por $M$ pode remover parte do efeito total que se deseja estimar.

### 6.3 Colisor

Considere:

$$
X \rightarrow C \leftarrow Y
$$

$C$ é um colisor porque duas setas chegam a ele.

O caminho é naturalmente bloqueado. Condicionar em $C$, ou selecionar apenas casos com determinado valor de $C$, pode abrir o caminho e criar uma associação artificial entre $X$ e $Y$.

Essa é uma das razões pelas quais incluir mais variáveis em uma regressão não é sempre uma forma de reduzir viés.

## 7. Três estimandos importantes

### 7.1 Efeito da atribuição, ou ITT

Se $Z$ representa a atribuição aleatória ao tratamento, o efeito ITT pode ser escrito como:

$$
\theta_{\text{ITT}} = E[Y(z=1)] - E[Y(z=0)]
$$

Ele responde:

> Qual é o efeito de ser designado para o grupo de tratamento em comparação com ser designado para o grupo de controle?

Esse estimando inclui não adesão, desistência parcial e efeitos comportamentais produzidos pela própria atribuição.

### 7.2 Efeito do tratamento recebido

Se $X$ representa o tratamento efetivamente recebido:

$$
\theta_{\text{trt}} = E[Y(x=1)] - E[Y(x=0)]
$$

Ele responde:

> Qual seria a diferença no desfecho se todos recebessem o tratamento em comparação com se todos não recebessem?

Esse efeito é mais difícil de estimar porque $X$ pode estar relacionado a fatores que também afetam $Y$.

### 7.3 Efeito fisiológico

Os autores definem o efeito fisiológico como uma forma de efeito direto que exclui caminhos mediados pelas crenças do participante e do clínico.

Em termos conceituais:

$$
\text{efeito fisiológico} \neq \text{efeito total observado}
$$

O tratamento pode produzir um efeito por mecanismos biológicos e outro por expectativas, comportamento ou decisões clínicas.

Separar esses caminhos exige hipóteses mais fortes do que simplesmente randomizar a atribuição.

## 8. Exemplo de não adesão

Suponha um ensaio em que 100 pessoas são distribuídas aleatoriamente:

- 50 recebem atribuição ao tratamento
- 50 recebem atribuição ao controle

No grupo atribuído ao tratamento, 10 pessoas não tomam o tratamento.

No grupo controle, 5 pessoas obtêm o tratamento por outra via.

A atribuição $Z$ continua sendo aleatória. O tratamento efetivamente recebido $X$ já não é necessariamente aleatório.

Se as pessoas que deixam de tomar o tratamento também apresentam maior gravidade inicial, comparar diretamente $Y$ entre $X=1$ e $X=0$ mistura:

- efeito do tratamento
- diferenças de prognóstico
- diferenças de comportamento
- seleção causada pela adesão

A comparação por $Z$ preserva a lógica da randomização e estima o ITT. A comparação por $X$ exige hipóteses adicionais.

## 9. Variável instrumental

Em alguns cenários, a atribuição aleatória $Z$ pode funcionar como variável instrumental para estimar o efeito do tratamento recebido $X$.

As condições usuais incluem:

1. $Z$ altera a probabilidade de receber $X$
2. $Z$ é independente dos fatores não observados que afetam $X$ e $Y$
3. $Z$ afeta $Y$ apenas por meio de $X$

A terceira condição é chamada de restrição de exclusão. Ela é substantiva e não pode ser verificada apenas pelo padrão de dados observados.

Mesmo quando as condições são plausíveis, o estimando pode ser local. Ele pode representar o efeito entre pessoas cuja adesão muda em resposta à atribuição, não necessariamente o efeito médio sobre toda a população.

## 10. Perda de participantes

A perda de participantes é problemática quando a probabilidade de permanecer no estudo depende de variáveis relacionadas ao tratamento ou ao desfecho.

Um esquema possível é:

$$
X \rightarrow S \rightarrow R
$$
$$
Y \rightarrow R
$$

onde $R$ indica permanência no estudo.

Se analisarmos apenas $R=1$, estaremos condicionando em uma variável influenciada por causas relacionadas ao tratamento e ao desfecho. Isso pode gerar viés de seleção.

A análise correta pode exigir:

- hipóteses sobre o mecanismo de perda
- ponderação por probabilidade inversa
- imputação múltipla
- análise de sensibilidade
- limites de identificação

Nenhum desses métodos elimina automaticamente a necessidade de hipóteses.

## 11. Aplicação a análise de dados e trading

A lógica dos estimandos também se aplica a testes de estratégias.

Suponha que uma estratégia seja sinalizada em determinados momentos, mas o trader execute apenas parte dos sinais.

Defina:

- $Z$: sinal gerado pelo sistema
- $X$: operação efetivamente executada
- $Y$: resultado financeiro
- $U$: condições não observadas que influenciam decisão e resultado

O efeito de $Z$ responde:

> O que ocorre quando o sistema é seguido ou não seguido conforme a regra de atribuição?

O efeito de $X$ responde:

> O que ocorreria se todas as oportunidades fossem executadas ou não executadas?

A execução não é aleatória. O trader pode operar apenas quando sente maior confiança, após uma perda, em horários específicos ou diante de um contexto subjetivamente favorável.

A comparação entre operações executadas e não executadas mistura o efeito da estratégia com o processo de seleção da execução.

Um diário estruturado pode registrar:

- sinal original
- decisão de executar ou não
- motivo da decisão
- contexto observado
- resultado contrafactual do sinal não executado
- resultado da execução

Esse registro não resolve todo o problema causal, mas torna explícita a diferença entre efeito do sinal e efeito da execução seletiva.

## 12. Limites e erros comuns

### Tratar randomização como solução universal

A randomização identifica o efeito da atribuição sob condições específicas. Ela não identifica automaticamente todos os efeitos de interesse.

### Ajustar por todas as variáveis disponíveis

Algumas variáveis são mediadoras ou colisores. Ajustá-las pode introduzir viés.

### Confundir tratamento atribuído com tratamento recebido

Quando há não adesão, $Z$ e $X$ são variáveis diferentes.

### Ignorar o estimando

A pergunta “qual é o efeito?” é incompleta. É preciso especificar efeito de quê, sobre quem, em qual período e sob qual intervenção.

### Apresentar identificação como descoberta empírica

Dizer que um efeito é identificável significa que ele pode ser obtido da distribuição observada sob determinadas hipóteses. Não significa que o efeito foi demonstrado sem pressupostos.

### Interpretar um DAG como dado observado

Setas causais são parte do modelo. Elas devem ser justificadas por conhecimento substantivo, desenho experimental ou hipóteses explícitas.

## 13. Diferenciação epistemológica

Evidência empírica: diferenças observadas entre grupos, padrões de perda, adesão ou desfecho.

Hipótese: proposição sobre quais setas e caminhos representam adequadamente o processo causal.

Modelo: DAG, equações estruturais, estimandos contrafactuais e regras de identificação.

Interpretação filosófica: o significado de “efeito” depende da intervenção definida e do mundo contrafactual que se pretende comparar.

## 14. Perguntas de revisão

### 1. Por que o ITT pode ser identificável quando o efeito do tratamento recebido não é?

Porque o ITT compara grupos definidos por atribuição aleatória. A atribuição é independente dos fatores de confusão no momento inicial.

O tratamento efetivamente recebido pode depender de prognóstico, motivação, efeitos adversos e outras variáveis que também afetam o desfecho. A aleatoriedade de $Z$ não se transfere automaticamente para $X$.

### 2. Por que condicionar em um colisor pode criar viés?

Porque o caminho inicialmente bloqueado:

$$
X \rightarrow C \leftarrow Y
$$

é aberto quando se seleciona ou ajusta por $C$. Isso cria associação entre $X$ e $Y$ mesmo quando não existe uma relação causal entre eles por esse caminho.

### 3. O que significa dizer que um efeito não é identificável?

Significa que diferentes processos causais podem produzir a mesma distribuição dos dados observados, mas implicar efeitos causais diferentes.

Sem hipóteses adicionais, os dados não distinguem esses processos. Nesse caso, deve-se declarar a não identificação, realizar análise de sensibilidade ou apresentar limites em vez de um número pontual com falsa precisão.

## 15. Exercício de aplicação

Considere o DAG:

$$
Z \rightarrow X \rightarrow Y
$$
$$
U \rightarrow X
$$
$$
U \rightarrow Y
$$

Interprete as variáveis:

- $Z$: atribuição aleatória
- $X$: tratamento recebido
- $Y$: desfecho
- $U$: confusão não observada

Pergunta: por que $Z$ pode ser útil para estudar o efeito de $X$?

Resposta: $Z$ altera $X$, é aleatório em relação a $U$ e, sob a restrição de exclusão, afeta $Y$ apenas por meio de $X$. Nesse caso, $Z$ pode funcionar como variável instrumental. A validade da inferência depende dessas condições, especialmente da ausência de um caminho direto de $Z$ para $Y$.

## 16. Síntese final

A inferência causal começa pela definição do efeito que se deseja estimar. Um ensaio randomizado não produz uma única resposta causal automática. Ele produz informação sobre um estimando específico, condicionado ao desenho e às hipóteses adotadas.

Os DAGs ajudam a tornar explícitos:

- caminhos causais
- caminhos de confusão
- mediadores
- colisores
- variáveis de seleção
- condições de identificação

A principal consequência metodológica é simples:

$$
\text{dados observados} + \text{modelo causal} + \text{hipóteses} \rightarrow \text{estimando identificável ou não identificável}
$$

Quando o efeito não é identificável, a resposta correta não é escolher um estimador mais sofisticado sem discutir as hipóteses. A resposta correta é declarar a limitação, justificar hipóteses adicionais e avaliar a sensibilidade da conclusão.

## Histórico atualizado

Sessão 20:

- Tópico: estimandos causais, DAGs e identificação
- Artigo: Gabriel, Ocampo e Sjölander, 2025, com versão modificada em 2026
- Campo principal: fundamentos do conhecimento, método científico e estatística
- Conexões: decisão sob incerteza, desenho experimental, psicologia social e filosofia da ciência
- Artigo em acesso aberto: European Journal of Epidemiology, PubMed Central
