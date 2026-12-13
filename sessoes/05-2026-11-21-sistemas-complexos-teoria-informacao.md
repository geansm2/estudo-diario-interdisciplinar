---
sessao: 5
data: 2026-11-21
titulo: "Sistemas complexos e teoria da informação: entropia, informação mútua e dependência"
fonte: "ChatGPT — Agendar recomendações de livros"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL. A sessão não tem separador próprio de data/hora; a data 2026-11-21 vem do separador do dia (sábado, 21/11/2026)."
---

Sessão de estudo 05
Sistemas complexos e teoria da informação: entropia, informação mútua e dependência

A sessão anterior tratou de memória de trabalho e carga cognitiva. Hoje o foco passa para a medida formal da incerteza e para a relação entre variáveis em sistemas complexos. A questão central é: quanto a observação de uma variável reduz a incerteza sobre outra?

1. Artigo para leitura integral
A Review of Complexity Measures for Time Series Analysis
Autores: Carlos Bandt e colaboradores
Periódico: Entropy
Data: 7 de abril de 2025
Tipo: artigo de revisão, acesso aberto, revisão por pares
Texto integral: Ler o artigo completo

Problema

Séries temporais podem ser classificadas por medidas estatísticas tradicionais, como média, variância e correlação. Essas medidas nem sempre capturam estrutura temporal, dependência não linear e organização de padrões. O artigo revisa medidas de complexidade baseadas em entropia e em padrões ordinais.

Método

O trabalho é uma revisão. Ele organiza medidas de complexidade, discute suas propriedades e compara aplicações a séries temporais. Uma das ideias centrais é transformar uma sequência numérica em padrões de ordem e medir a distribuição desses padrões.

Resultados

Medidas baseadas em entropia permitem quantificar irregularidade e incerteza em séries temporais. A entropia de permutação, em particular, avalia a diversidade de padrões ordinais observados. O artigo também discute entropia condicional, informação mútua e medidas de complexidade que combinam entropia com divergência estatística. [MDPI]

Limitações

O artigo é uma revisão, não um teste de uma única hipótese empírica. Medidas de complexidade dependem de parâmetros, tamanho da amostra, ruído e escala temporal. Entropia alta não significa, por si só, sistema mais adaptativo ou mais informativo para uma decisão.

2. Objetivo de aprendizagem

Ao final da sessão, você deve ser capaz de definir entropia de Shannon, calcular a entropia de uma variável simples, distinguir entropia conjunta, entropia condicional e informação mútua, e interpretar o que essas medidas dizem sobre dependência em um sistema.

3. Entropia de Shannon

Considere uma variável aleatória discreta $X$, com valores possíveis $x_1, x_2, \ldots, x_n$ e probabilidades $p(x_i)$.

A entropia de Shannon é:

$$
H(X)=-\sum_i p(x_i)\log_2 p(x_i)
$$

A unidade é o bit quando o logaritmo é de base 2.

A entropia mede a incerteza média associada à variável. Se um resultado é certo, a entropia é zero. Se vários resultados são igualmente prováveis, a entropia é maior.

Exemplo

Uma moeda equilibrada tem:

$$
P(\text{cara})=0,5,\qquad P(\text{coroa})=0,5
$$

Então:

$$
H(X)=-(0,5\log_2 0,5+0,5\log_2 0,5)
$$
$$
H(X)=1\ \text{bit}
$$

Se a moeda é viciada:

$$
P(\text{cara})=0,9,\qquad P(\text{coroa})=0,1
$$

A entropia é:

$$
H(X)=-(0,9\log_2 0,9+0,1\log_2 0,1)
$$
$$
H(X)\approx 0,469\ \text{bit}
$$

A incerteza é menor porque o resultado é mais previsível.

4. Entropia conjunta

Considere duas variáveis $X$ e $Y$. A entropia conjunta mede a incerteza do par $(X,Y)$:

$$
H(X,Y)=-\sum_{x,y}p(x,y)\log_2 p(x,y)
$$

Se $X$ e $Y$ são independentes:

$$
p(x,y)=p(x)p(y)
$$

Então:

$$
H(X,Y)=H(X)+H(Y)
$$

Se existe dependência, a entropia conjunta tende a ser menor do que a soma das entropias individuais, porque conhecer uma variável fornece informação sobre a outra.

5. Entropia condicional

A entropia condicional $H(Y\mid X)$ mede a incerteza restante em $Y$ depois de observar $X$.

$$
H(Y\mid X)=-\sum_{x,y}p(x,y)\log_2 p(y\mid x)
$$

Se $X$ determina $Y$ completamente, então:

$$
H(Y\mid X)=0
$$

Se $X$ não fornece informação sobre $Y$, então:

$$
H(Y\mid X)=H(Y)
$$

A regra da cadeia relaciona as quantidades:

$$
H(X,Y)=H(X)+H(Y\mid X)
$$

6. Informação mútua

A informação mútua mede quanto a observação de $X$ reduz a incerteza sobre $Y$.

$$
I(X;Y)=H(Y)-H(Y\mid X)
$$

Também pode ser escrita como:

$$
I(X;Y)=H(X)-H(X\mid Y)
$$

ou:

$$
I(X;Y)=H(X)+H(Y)-H(X,Y)
$$

A informação mútua é simétrica:

$$
I(X;Y)=I(Y;X)
$$

Isso significa que ela mede dependência estatística, mas não identifica direção causal.

Se $X$ e $Y$ são independentes:

$$
I(X;Y)=0
$$

Se $X$ determina $Y$:

$$
H(Y\mid X)=0
$$

e:

$$
I(X;Y)=H(Y)
$$

7. Informação mútua e correlação

Correlação linear mede associação linear entre variáveis. Informação mútua pode detectar dependências não lineares.

Considere:

$$
Y=X^2
$$

Se $X$ possui distribuição simétrica em torno de zero, a correlação entre $X$ e $Y$ pode ser próxima de zero. Ainda assim, $X$ contém informação sobre $Y$. A informação mútua pode ser positiva.

Isso não significa que informação mútua seja sempre superior. Ela depende da estimação da distribuição conjunta. Em amostras pequenas, a estimação pode ser instável. Em variáveis contínuas, o resultado depende do método de discretização ou do estimador usado.

8. Entropia de permutação

Em uma série temporal, a entropia de permutação observa padrões de ordem em janelas curtas.

Considere a sequência:

$$
3,\ 1,\ 4
$$

A ordem crescente dos valores é:

$$
1<3<4
$$

O padrão ordinal pode ser representado pela ordem das posições. Para uma janela de tamanho 3, existem:

$$
3! = 6
$$

padrões possíveis.

Se todos os padrões ocorrem com frequência semelhante, a entropia de permutação é alta. Se apenas alguns padrões ocorrem, a entropia é baixa.

A medida é útil porque captura estrutura temporal sem depender diretamente da escala dos valores. Ela pode ser afetada por ruído, empates, tamanho da janela e comprimento da série.

9. Exemplo aplicado a séries financeiras

Considere duas variáveis observadas em cada candle:

- $X$: sinal de volume
- $Y$: direção do retorno no candle seguinte

Suponha que $Y$ tenha dois estados:

- alta
- baixa

Se a distribuição de $Y$ é equilibrada:

$$
P(Y=\text{alta})=0,5,\qquad P(Y=\text{baixa})=0,5
$$

Então:

$$
H(Y)=1\ \text{bit}
$$

Agora suponha que, quando o volume é alto, a probabilidade de alta seja 0,8. Quando o volume é baixo, a probabilidade de alta seja 0,2. Suponha ainda que volume alto e volume baixo ocorram com probabilidade 0,5 cada.

A entropia condicional é:

$$
H(Y\mid X)=0,5H(Y\mid X=\text{alto})+0,5H(Y\mid X=\text{baixo})
$$

Para uma variável binária com probabilidade 0,8:

$$
H=-(0,8\log_2 0,8+0,2\log_2 0,2)\approx 0,722\ \text{bit}
$$

O mesmo vale para probabilidade 0,2. Logo:

$$
H(Y\mid X)\approx 0,722\ \text{bit}
$$

A informação mútua é:

$$
I(X;Y)=H(Y)-H(Y\mid X)
$$
$$
I(X;Y)\approx 1-0,722=0,278\ \text{bit}
$$

O sinal de volume reduz a incerteza sobre a direção seguinte. Isso não prova que o volume cause a direção. Pode haver uma variável de contexto que influencia volume e retorno.

10. Complexidade não é apenas entropia

Uma série completamente aleatória pode ter entropia alta. Isso não significa que ela possua estrutura adaptativa, organização ou capacidade de gerar comportamento complexo.

Uma medida de complexidade pode combinar entropia com divergência em relação a uma distribuição de referência. Uma forma conceitual é:

$$
C=H\cdot D
$$

em que $H$ representa entropia e $D$ representa divergência ou desequilíbrio.

Um sistema totalmente ordenado pode ter baixa entropia. Um sistema totalmente aleatório pode ter alta entropia e baixa estrutura. Sistemas com estrutura intermediária podem apresentar complexidade maior segundo algumas medidas.

Essa distinção é importante. Entropia mede incerteza. Complexidade exige uma definição adicional sobre organização, estrutura ou dependência.

11. Limites e erros comuns

O primeiro erro é tratar entropia como sinônimo de desordem física em qualquer contexto. Na teoria da informação, ela é uma medida estatística de incerteza.

O segundo erro é interpretar informação mútua como causalidade. A medida é simétrica e não identifica direção causal.

O terceiro erro é ignorar o tamanho da amostra. Estimativas de entropia e informação mútua podem ser enviesadas em amostras pequenas.

O quarto erro é comparar entropias calculadas com discretizações diferentes. A partição dos dados altera o resultado.

O quinto erro é confundir previsibilidade estatística com utilidade econômica. Uma variável pode reduzir a incerteza sobre outra e ainda não produzir uma estratégia lucrativa depois de custos, risco e execução.

12. Evidência, hipótese, modelo e interpretação

A evidência empírica seria a estimativa de entropia ou informação mútua em uma série observada.

A hipótese seria a afirmação de que uma variável contém informação útil sobre outra.

O modelo é a representação probabilística usada para estimar a distribuição conjunta.

A interpretação filosófica pode tratar informação como redução de incerteza, como estrutura do mundo ou como relação entre observador e sistema. Essas interpretações não são equivalentes.

13. Perguntas de revisão

Questão 1

Por que a entropia de uma moeda equilibrada é 1 bit?

Resposta comentada: porque existem dois resultados igualmente prováveis. A incerteza média é máxima para uma variável binária e corresponde a 1 bit.

Questão 2

O que significa $I(X;Y)=0$?

Resposta comentada: significa que $X$ e $Y$ são estatisticamente independentes no modelo considerado. Observar $X$ não reduz a incerteza sobre $Y$.

Questão 3

Por que informação mútua não prova causalidade?

Resposta comentada: porque a medida é simétrica. Ela quantifica dependência, mas não identifica se $X$ causa $Y$, se $Y$ causa $X$ ou se uma terceira variável influencia ambas.

14. Registro de progressão

Calibração probabilística
Brier Score, calibração e avaliação de previsões.

Inferência bayesiana
Distribuição anterior, posterior, verossimilhança e marginalização.

Teoria da decisão
Utilidade esperada, aversão ao risco, ambiguidade e teoria dos prospectos.

Psicologia cognitiva
Memória de trabalho, carga cognitiva e autorregulação.

Sistemas complexos e teoria da informação
Entropia, informação mútua, dependência e complexidade em séries temporais.

A próxima sessão deve avançar para comportamento e ambiente, com foco em como o contexto altera decisão, percepção de risco e ação.
