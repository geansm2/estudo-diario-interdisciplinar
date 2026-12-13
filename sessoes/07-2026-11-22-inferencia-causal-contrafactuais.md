---
sessao: 7
data: 2026-11-22
titulo: "Inferência causal, contrafactuais e confundimento"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL. A mensagem não exibe separador de data/hora: a data 2026-11-22 é inferida, por ser o dia anterior à sessão 08 (23/11/2026). A sessão 07 é a mensagem mais antiga carregável da conversa."
---

Sessão de estudo 07: inferência causal, contrafactuais e confundimento

Campo principal: fundamentos do conhecimento e estatística
Conexão: método científico, lógica causal e sistemas de decisão
Nível: pós-graduação

1. Artigo para leitura

Título: Methods in causal inference. Part 1: causal diagrams and confounding
Autor: Joseph A. Bulbulia
Periódico: Evolutionary Human Sciences, Cambridge University Press
Data: 27 de setembro de 2024
Tipo: artigo metodológico e tutorial
Acesso: aberto, sob licença Creative Commons Attribution 4.0
Texto integral: Ler o artigo completo no PubMed Central
DOI: 10.1017/ehs.2024.35 [PubMed Central (PMC)]

Problema abordado

O artigo trata da dificuldade de estimar efeitos causais a partir de dados observacionais. Uma associação estatística entre duas variáveis não informa, por si só, se uma delas causa a outra. A associação pode resultar de uma causa comum, de seleção da amostra, de mediação, de erro de mensuração ou de outras estruturas no processo gerador dos dados.

O autor organiza a análise causal em torno de duas perguntas:

- Qual quantidade causal se deseja estimar?
- Para qual população a conclusão deve ser generalizada?

O texto enfatiza que diagramas causais direcionados acíclicos, conhecidos pela sigla DAG, devem ser construídos depois da definição da pergunta causal e da população-alvo. [PubMed Central (PMC)]

Método e argumento

O artigo é um trabalho metodológico. Não apresenta um experimento novo nem estima um efeito causal específico em uma base de dados original. O autor utiliza o quadro de resultados potenciais de Neyman e Rubin, conceitos de confundimento e diagramas causais para explicar um fluxo de trabalho de inferência causal.

A exposição parte do problema dos contrafactuais. Para cada unidade, seria necessário observar o resultado sob diferentes níveis de tratamento. Na prática, uma mesma unidade não pode ser observada simultaneamente nas duas condições. Essa impossibilidade é chamada de problema fundamental da inferência causal.

Em seguida, o artigo discute três pressupostos:

- consistência causal
- positividade
- permutabilidade condicional, também chamada de ausência de confundimento não mensurado ou ignorabilidade condicional

O texto mostra como os DAGs podem representar hipóteses sobre relações causais e ajudar a identificar variáveis que devem ser controladas. Também alerta que controlar uma variável inadequada pode introduzir viés, especialmente quando ela é um mediador ou um colisador. [PubMed Central (PMC)]

Principais resultados ou conclusões

O argumento central é que a inferência causal não começa com uma regressão. Ela começa com a definição da intervenção, do desfecho, da população-alvo e da comparação contrafactual desejada.

Os DAGs não transformam automaticamente associação em causalidade. Eles tornam explícitas as hipóteses que precisam ser aceitas para que uma estimativa causal seja identificável.

O artigo também diferencia previsão de inferência causal. Um modelo pode prever bem o resultado observado e ainda assim produzir uma estimativa causal inválida. A boa capacidade preditiva não garante que a intervenção sobre uma variável alteraria o desfecho da forma estimada. [PubMed Central (PMC)]

Limitações

O artigo é principalmente um tutorial. Sua contribuição é conceitual e metodológica, não uma validação empírica de uma técnica em diferentes bases de dados.

DAGs dependem de conhecimento substantivo e de hipóteses sobre a ordem causal. Um diagrama incorreto pode orientar um ajuste incorreto. Variáveis não mensuradas continuam sendo um problema mesmo quando o diagrama parece plausível.

A positividade também pode falhar. Se determinado tratamento praticamente não ocorre em um grupo de covariáveis, os dados não permitem estimar com segurança o efeito naquele grupo.

O artigo recomenda análises de sensibilidade quando a ausência de confundimento não mensurado não pode ser garantida. [PubMed Central (PMC)]

2. Aula: o que significa estimar um efeito causal?

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- diferenciar associação, previsão e causalidade
- definir um efeito causal por meio de resultados potenciais
- explicar o papel do confundimento
- interpretar um DAG simples
- compreender por que o ajuste estatístico depende de hipóteses causais

2.1 Associação, previsão e causalidade

Considere duas variáveis:

- $A$: exposição ou tratamento
- $Y$: resultado

Uma associação estatística pode ser representada por:

$$
P(Y \mid A=a)
$$

Essa expressão descreve a distribuição de $Y$ entre unidades que apresentaram $A=a$.

Uma pergunta causal é diferente:

$$
P(Y \mid do(A=a))
$$

A notação $do(A=a)$ representa uma intervenção que força $A$ a assumir o valor $a$, removendo o mecanismo natural que normalmente determina essa variável.

A diferença entre as duas expressões é central.

$$
P(Y \mid A=a)
$$

pergunta:

> Qual é o resultado observado entre as unidades que receberam ou apresentaram $A=a$?

$$
P(Y \mid do(A=a))
$$

pergunta:

> O que aconteceria se impuséssemos $A=a$ por meio de uma intervenção?

Essas quantidades podem coincidir em um experimento randomizado. Em dados observacionais, normalmente não coincidem sem pressupostos adicionais.

2.2 Resultados potenciais

Para cada unidade $i$, definimos dois resultados potenciais:

$$
Y_i(1)
$$

é o resultado que seria observado se a unidade recebesse o tratamento.

$$
Y_i(0)
$$

é o resultado que seria observado se a unidade não recebesse o tratamento.

O efeito causal individual é:

$$
\tau_i=Y_i(1)-Y_i(0)
$$

O problema é que nunca observamos os dois resultados para a mesma unidade no mesmo momento.

Se a unidade recebeu tratamento, observamos:

$$
Y_i=Y_i(1)
$$

mas não observamos $Y_i(0)$.

Se a unidade não recebeu tratamento, observamos:

$$
Y_i=Y_i(0)
$$

mas não observamos $Y_i(1)$.

Esse resultado ausente é o contrafactual.

O efeito médio do tratamento, ou ATE, é definido por:

$$
ATE=E[Y(1)-Y(0)]
$$

Pela linearidade da esperança:

$$
ATE=E[Y(1)]-E[Y(0)]
$$

O ATE é uma propriedade da população-alvo e da intervenção definida. Ele não é uma propriedade universal do tratamento independentemente do contexto.

2.3 Exemplo simples de confundimento

Considere a relação entre:

- $A$: participação em um curso
- $Y$: renda após um ano
- $L$: escolaridade anterior

Suponha o seguinte DAG:

$$
L\rightarrow A
$$
$$
L\rightarrow Y
$$
$$
A\rightarrow Y
$$

A escolaridade anterior influencia a probabilidade de participar do curso e também influencia a renda posterior.

Nesse caso, $L$ é uma causa comum de $A$ e $Y$. Ele é um confundidor.

A associação observada entre curso e renda pode ser escrita como:

$$
P(Y \mid A=1)-P(Y \mid A=0)
$$

Mas essa diferença pode misturar dois componentes:

- o efeito do curso
- a diferença de escolaridade entre os grupos

A estimativa causal desejada é:

$$
E[Y(1)]-E[Y(0)]
$$

Se a escolaridade for medida adequadamente e não houver confundidores relevantes não observados, podemos ajustar por $L$:

$$
ATE=\sum_l \left[E(Y \mid A=1, L=l)-E(Y \mid A=0, L=l)\right]P(L=l)
$$

Essa é a forma discreta da fórmula de ajuste.

O ajuste compara participantes e não participantes dentro de níveis semelhantes de escolaridade. Depois, agrega essas diferenças conforme a distribuição da escolaridade na população-alvo.

2.4 Os três pressupostos centrais

Consistência

A consistência exige que o tratamento observado corresponda ao tratamento definido na pergunta causal.

Se a pergunta é sobre o efeito de realizar um curso presencial específico, não é suficiente agrupar cursos diferentes sob o mesmo indicador $A=1$ sem justificar que eles representam a mesma intervenção.

Formalmente:

$$
Y=Y(a)\quad\text{quando }A=a
$$

A notação significa que o resultado observado sob o tratamento $a$ coincide com o resultado potencial correspondente.

Positividade

A positividade exige que cada nível de tratamento tenha probabilidade positiva dentro dos estratos relevantes de covariáveis.

$$
0<P(A=a \mid L=l)<1
$$

Se todos os indivíduos com determinado perfil recebem tratamento, não existe grupo comparável sem tratamento naquele perfil.

Sem positividade, o efeito causal não pode ser estimado diretamente a partir dos dados observados naquele estrato.

Um exemplo seria tentar estimar o efeito de uma estratégia de trading em um regime de mercado que contém apenas operações compradas. Não há observações comparáveis para o regime sem a estratégia ou para uma alternativa equivalente.

Permutabilidade condicional

A permutabilidade condicional exige que, depois do ajuste por $L$, a atribuição do tratamento seja independente dos resultados potenciais:

$$
Y(1),Y(0)\perp A \mid L
$$

Em linguagem simples, depois de controlar os confundidores relevantes, os grupos tratados e não tratados devem ser comparáveis quanto aos resultados potenciais.

Esse pressuposto não pode ser verificado integralmente apenas com os dados. Ele depende de conhecimento sobre o processo que gerou os dados.

2.5 O que é um DAG?

Um DAG é um grafo direcionado acíclico.

- Os nós representam variáveis.
- As setas representam relações causais hipotéticas.
- A ausência de ciclos significa que não se pode retornar ao mesmo nó seguindo a direção das setas.

Exemplo:

$$
L\rightarrow A\rightarrow Y
$$

Nesse diagrama, $L$ influencia $A$, e $A$ influencia $Y$.

Um caminho entre $A$ e $Y$ pode ser:

$$
A\rightarrow Y
$$

Esse é um caminho causal.

Se também houver:

$$
A\leftarrow L\rightarrow Y
$$

temos um caminho não causal entre $A$ e $Y$. Esse caminho cria uma associação que não representa o efeito de $A$ sobre $Y$.

O ajuste por $L$ bloqueia esse caminho não causal.

2.6 O erro de controlar um mediador

Considere:

$$
A\rightarrow M\rightarrow Y
$$

Em que:

- $A$: tratamento
- $M$: variável intermediária
- $Y$: resultado

Se o objetivo é estimar o efeito total de $A$ sobre $Y$, controlar $M$ é inadequado. O mediador está no caminho causal que desejamos medir.

Ao ajustar por $M$, removemos parte do efeito de $A$.

Exemplo:

- $A$: treinamento
- $M$: habilidade desenvolvida
- $Y$: produtividade

Se o treinamento aumenta a produtividade por meio da habilidade, controlar a habilidade pode eliminar justamente o mecanismo que compõe o efeito total.

A pergunta causal precisa ser especificada antes da escolha das variáveis de ajuste.

2.7 O erro de controlar um colisador

Considere o seguinte DAG:

$$
A\rightarrow C\leftarrow Y
$$

A variável $C$ é um colisador porque recebe setas de $A$ e $Y$.

Sem condicionar em $C$, o caminho entre $A$ e $Y$ está bloqueado.

Ao ajustar por $C$, esse caminho pode ser aberto, criando uma associação artificial.

Exemplo:

- $A$: capacidade acadêmica
- $Y$: criatividade
- $C$: admissão em uma universidade seletiva

A capacidade acadêmica e a criatividade podem influenciar a admissão. Dentro do grupo de pessoas admitidas, uma relação negativa entre capacidade acadêmica e criatividade pode aparecer mesmo que não exista uma relação causal negativa na população geral.

Esse fenômeno é uma forma de viés de seleção.

2.8 Aplicação ao trading quantitativo

Considere a pergunta:

> Qual é o efeito de operar após um rompimento de máxima no retorno dos próximos 15 minutos?

Defina:

- $A$: entrada após o rompimento
- $Y$: retorno líquido após 15 minutos
- $L$: volatilidade, horário, tendência, liquidez, distância da VWAP e regime de mercado

Uma comparação bruta entre operações com e sem rompimento pode ser enviesada se os rompimentos ocorrerem principalmente em horários de alta volatilidade.

Nesse caso:

$$
L\rightarrow A
$$

e

$$
L\rightarrow Y
$$

A volatilidade influencia a ocorrência do sinal e também o retorno subsequente. Ela funciona como confundidor.

A estimativa relevante não é simplesmente:

$$
E[Y \mid A=1]-E[Y \mid A=0]
$$

A pergunta causal exige comparar operações em condições semelhantes de volatilidade, horário e regime.

Mesmo assim, alguns cuidados permanecem:

- o sinal pode ser definido usando informação posterior ao momento da entrada
- o custo de execução pode variar com a liquidez
- a estratégia pode alterar o próprio preço em mercados menos líquidos
- determinados regimes podem não conter observações suficientes para comparação
- variáveis de mercado podem estar mal medidas

A regressão pode estimar uma associação condicional. Ela não estabelece, sozinha, que o coeficiente representa um efeito causal.

2.9 Evidência, hipótese, modelo e interpretação

É necessário separar quatro tipos de afirmação.

Evidência empírica: valores observados em dados, como retornos, frequências e distribuições.

Hipótese causal: afirmação sobre como uma variável influencia outra, por exemplo, “a volatilidade afeta a probabilidade de ocorrer um rompimento”.

Modelo: representação formal das hipóteses, como um DAG ou uma equação estrutural.

Interpretação filosófica: análise sobre o significado de causalidade, explicação, intervenção e contrafactualidade.

Um DAG não é uma fotografia objetiva da realidade. É um modelo das hipóteses do pesquisador.

Uma regressão não é uma prova causal. É um procedimento estatístico que produz uma estimativa sob certas condições.

2.10 Erros comuns

Confundir associação com causalidade

Uma correlação elevada pode resultar de uma causa comum, de seleção ou de tendência temporal.

Ajustar todas as variáveis disponíveis

Mais variáveis não implicam menor viés. Variáveis mediadoras, colisadores e variáveis pós-tratamento podem prejudicar a identificação causal.

Escolher o ajuste depois de observar o resultado

A seleção posterior de covariáveis aumenta o risco de especificação oportunista e de conclusões instáveis.

Ignorar a população-alvo

Um efeito estimado em uma amostra específica não se generaliza automaticamente para outras populações.

Confundir previsão com intervenção

Uma variável pode melhorar a previsão de $Y$ sem ser uma alavanca eficaz para alterar $Y$.

2.11 Perguntas de revisão

1. Por que uma associação entre $A$ e $Y$ não é suficiente para estimar o efeito causal de $A$ sobre $Y$?

Porque a associação pode incluir caminhos não causais, como:

$$
A\leftarrow L\rightarrow Y
$$

Nesse caso, $L$ cria uma associação entre $A$ e $Y$ mesmo que parte do efeito observado não seja causada por $A$.

2. Por que a positividade é necessária?

Porque a estimação causal exige comparação. Se, dentro de um estrato de covariáveis, todos recebem o tratamento, não existe grupo comparável sem tratamento. O efeito naquele estrato não é identificado pelos dados disponíveis.

3. Por que controlar um mediador pode ser um erro?

Porque o mediador está no caminho causal entre tratamento e resultado. Se o objetivo é estimar o efeito total, o ajuste pelo mediador remove parte do efeito que se deseja medir.

Síntese da sessão

A inferência causal exige uma pergunta explícita sobre uma intervenção e uma comparação contrafactual. O resultado observado não contém automaticamente o efeito causal.

O procedimento adequado envolve:

- definir o tratamento
- definir o resultado
- definir a população-alvo
- escolher a escala do efeito
- explicitar pressupostos
- representar relações causais por meio de um modelo
- escolher variáveis de ajuste compatíveis com esse modelo
- avaliar positividade e confundimento não mensurado

A ideia central desta sessão é simples:

$$
\text{modelo causal}\rightarrow\text{hipóteses de identificação}\rightarrow\text{estimativa}
$$

A ordem inversa, na qual se ajusta uma regressão e só depois se procura uma interpretação causal, aumenta o risco de conclusões inválidas.
