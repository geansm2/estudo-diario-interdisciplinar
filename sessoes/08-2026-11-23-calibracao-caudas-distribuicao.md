---
sessao: 8
data: 2026-11-23
titulo: "Calibração nas caudas da distribuição"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL."
---

Sessão de estudo 08: calibração nas caudas da distribuição

Campo principal: decisão sob incerteza e estatística
Conexão: teoria da informação, risco extremo e avaliação de modelos
Nível: pós-graduação

A sessão anterior tratou de inferência causal, confundimento e identificação de efeitos. Hoje o foco retorna à calibração probabilística, mas em uma região específica da distribuição: os eventos extremos.

A calibração geral de um modelo pode parecer adequada enquanto suas previsões para perdas severas, retornos extremos ou eventos raros permanecem incorretas. Essa distinção é relevante para gestão de risco, seguros, meteorologia, finanças e planejamento operacional.

1. Artigo para leitura

Título: Tail Calibration of Probabilistic Forecasts
Autores: Sam Allen, Jonathan Koh, Johan Segers e Johanna Ziegel
Periódico: Journal of the American Statistical Association, volume 120, número 552, páginas 2796–2808
Ano: 2025
Tipo: artigo de pesquisa, revisado por pares
Acesso: texto integral aberto
Texto integral em PDF: Texto integral do artigo em PDF
Página institucional com metadados: Registro da publicação na UCLouvain
DOI: 10.1080/01621459.2025.2506194 [Dial.pr +1]

Problema

Métodos tradicionais de avaliação podem indicar que uma previsão probabilística é adequada em termos gerais, sem revelar que a distribuição preditiva está errada nas caudas. As caudas correspondem aos valores extremos da distribuição, que podem ter baixa frequência, mas alto impacto econômico ou operacional.

Um modelo meteorológico pode estimar corretamente a distribuição média da precipitação e subestimar chuvas extremas. Um modelo financeiro pode representar adequadamente os retornos centrais e subestimar perdas severas. A calibração global não garante calibração nos extremos.

Método e argumento

Os autores formalizam o conceito de calibração de cauda para previsões probabilísticas de variáveis reais. O trabalho compara essa noção com definições clássicas de calibração, estabelece conexões com a teoria de valores extremos e propõe ferramentas diagnósticas específicas.

A análise utiliza a decomposição de eventos extremos em duas partes:

- a ocorrência de um valor acima de um limiar elevado
- a magnitude do excesso acima desse limiar

O artigo também apresenta exemplos teóricos, simulações e uma aplicação a previsões de precipitação na Europa. O texto fornece código em R para reprodução dos resultados. [Dial.pr]

Principais conclusões

A calibração convencional não implica, em geral, calibração nas caudas. Um modelo pode apresentar previsões globais calibradas e ainda possuir caudas muito leves ou muito pesadas.

Os autores propõem avaliar separadamente:

- a probabilidade de ultrapassar um limiar extremo
- a distribuição condicional do excesso acima desse limiar

Essa separação permite identificar se o modelo erra na frequência dos eventos extremos, na magnitude dos extremos ou nas duas dimensões.

Limitações

Eventos extremos possuem poucas observações. A avaliação da cauda depende, por isso, de amostras maiores ou de métodos específicos de teoria de valores extremos.

O resultado também depende da escolha do limiar. Um limiar baixo pode incluir muitos eventos e deixar de representar a cauda. Um limiar muito alto pode produzir estimativas instáveis devido ao pequeno número de observações.

O artigo fornece ferramentas de avaliação. Ele não elimina a necessidade de hipóteses sobre estacionariedade, dependência temporal, qualidade dos dados ou mudança de regime.

2. Aula: por que a calibração global não basta?

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- distinguir calibração global de calibração de cauda
- explicar a decomposição de um evento extremo em frequência e magnitude
- formalizar a probabilidade condicional de excedência
- identificar falhas de um modelo nas caudas
- aplicar o conceito a retornos financeiros e gestão de risco

2.1 Pré-requisitos

São necessários:

- probabilidade condicional
- distribuição acumulada
- quantis e percentis
- esperança matemática
- noções básicas de teoria de valores extremos

Considere uma variável aleatória $Y$ e uma previsão probabilística $F$, que representa a distribuição prevista para $Y$.

A função de distribuição acumulada é:

$$
F(y)=P(Y\leq y)
$$

A função de sobrevivência é:

$$
\bar{F}(y)=P(Y>y)=1-F(y)
$$

A função de sobrevivência é mais conveniente para estudar eventos extremos superiores.

2.2 Calibração convencional

Uma previsão probabilística é calibrada quando as probabilidades atribuídas correspondem aos resultados observados em repetição.

Para um evento binário $A$, a calibração pode ser expressa por:

$$
P(A=1 \mid \hat{p}=p)=p
$$

Se um modelo atribui probabilidade de 80% a um grupo de eventos, aproximadamente 80% desses eventos devem ocorrer nesse grupo.

Para uma variável contínua, a previsão é uma distribuição inteira, e não um único número. A calibração pode ser avaliada por probabilidades de cobertura, quantis ou pela transformação integral de probabilidade, conhecida como PIT.

Se $F$ é a distribuição prevista e $Y$ é o valor observado, definimos:

$$
Z=F(Y)
$$

Sob determinadas condições de calibração, $Z$ deve seguir aproximadamente uma distribuição uniforme:

$$
Z\sim\text{Uniforme}(0,1)
$$

Essa avaliação é global. Ela considera a distribuição como um todo.

2.3 O que é uma cauda?

Uma cauda representa uma região extrema da distribuição.

Para um limiar elevado $t$, o evento:

$$
Y>t
$$

é raro quando:

$$
P(Y>t)
$$

é pequeno.

O limiar $t$ pode ser definido por um quantil elevado. Por exemplo, o quantil de 99% satisfaz:

$$
P(Y\leq q_{0,99})=0,99
$$

Logo:

$$
P(Y>q_{0,99})=0,01
$$

O problema prático é que uma cauda de 1% contém poucas observações. Em uma amostra de 1.000 observações, seriam esperados aproximadamente 10 eventos acima do quantil de 99%.

Uma previsão pode apresentar bom desempenho no intervalo central e ainda assim errar nesses 10 eventos.

2.4 Decomposição do evento extremo

O artigo separa a ocorrência de um evento extremo em duas perguntas.

Primeira pergunta:

$$
P(Y>t)
$$

Qual é a probabilidade de ultrapassar o limiar?

Segunda pergunta:

$$
P(Y>t+x \mid Y>t)
$$

Qual é a probabilidade de exceder o limiar por pelo menos $x$, dado que o limiar já foi ultrapassado?

A identidade básica é:

$$
P(Y>t+x)=P(Y>t)\,P(Y>t+x \mid Y>t)
$$

Essa decomposição mostra que um modelo pode errar de duas maneiras:

- prever corretamente a magnitude dos excessos, mas errar a frequência de ultrapassagem
- prever corretamente a frequência de ultrapassagem, mas errar a magnitude dos excessos

A calibração de cauda analisa esses componentes separadamente.

2.5 Exemplo numérico

Suponha que um modelo financeiro preveja o retorno diário de um índice.

O limiar extremo é definido como:

$$
t=3\%
$$

O modelo prevê:

$$
P(Y>3\%)=0,02
$$

Em uma amostra com 10.000 dias, o modelo espera:

$$
10.000\times 0,02=200
$$

dias com retorno superior a 3%.

A frequência observada foi de 300 dias:

$$
\frac{300}{10.000}=0,03
$$

O modelo subestimou a frequência de excedência. Sua previsão de 2% deveria ter correspondido a aproximadamente 2%, mas o valor observado foi 3%.

Agora considere a magnitude do excesso. Entre os 300 dias observados acima de 3%, o retorno médio foi de 4,8%.

O modelo previa uma distribuição condicional com excesso médio de 1,2%, o que corresponde a um retorno total médio de:

$$
3\%+1,2\%=4,2\%
$$

O erro médio na magnitude foi:

$$
4,8\%-4,2\%=0,6\ \text{ponto percentual}
$$

O modelo apresentou dois problemas:

- subestimou a frequência de ultrapassagem
- subestimou a magnitude dos eventos acima do limiar

A calibração global poderia não revelar esses erros se o centro da distribuição estivesse bem ajustado.

2.6 Caudas leves e caudas pesadas

Uma distribuição prevista possui cauda leve quando atribui probabilidade insuficiente a eventos extremos.

Se a distribuição real apresenta mais perdas severas do que o modelo prevê, o modelo possui cauda excessivamente leve.

Em finanças, isso ocorre quando o modelo prevê uma distribuição normal para retornos que apresentam:

- curtose elevada
- assimetria
- agrupamento de volatilidade
- dependência temporal
- saltos de preço

Uma distribuição com cauda pesada atribui mais massa de probabilidade aos extremos.

Se o modelo prevê excesso de eventos extremos, suas caudas podem ser pesadas demais.

O diagnóstico deve comparar probabilidades previstas e frequências observadas em diferentes limiares, e não apenas utilizar um único corte.

2.7 Relação com teoria de valores extremos

A teoria de valores extremos estuda o comportamento de máximos, mínimos e excedências acima de limiares elevados.

Um modelo comum para excessos acima de um limiar é a distribuição generalizada de Pareto, ou GPD.

Para um excesso $X=Y-t$, condicionado a $Y>t$, a função de distribuição pode ser escrita como:

$$
G_{\xi,\beta}(x)=1-\left(1+\frac{\xi x}{\beta}\right)^{-1/\xi}
$$

quando $\xi\neq 0$, com:

$$
x\geq 0
$$

e:

$$
1+\frac{\xi x}{\beta}>0
$$

Os parâmetros possuem interpretações específicas:

- $\beta>0$ é o parâmetro de escala
- $\xi$ é o parâmetro de forma
- $\xi>0$ costuma indicar cauda pesada
- $\xi=0$ conduz ao caso exponencial
- $\xi<0$ indica um limite superior finito

Essa modelagem não transforma automaticamente uma previsão em boa previsão. Ela fornece uma estrutura para estudar a distribuição dos excessos.

2.8 Aplicação ao trading quantitativo

Considere um modelo que prevê a distribuição do retorno do WIN nos próximos 15 minutos.

Uma avaliação convencional pode verificar:

- erro médio
- cobertura do intervalo de 50%
- cobertura do intervalo de 90%
- Brier Score para direção
- log score
- CRPS

Essas métricas são úteis, mas podem não responder à pergunta mais relevante para o risco:

> O modelo estima corretamente a probabilidade e a magnitude de um movimento adverso superior a 500 pontos?

Defina:

$$
L=-R
$$

em que $R$ é o retorno e $L$ representa a perda positiva.

Escolha o limiar:

$$
t=500\ \text{pontos}
$$

A primeira avaliação é:

$$
P(L>500)
$$

A segunda é:

$$
P(L>500+x \mid L>500)
$$

Se o modelo subestima esses valores, o stop, o tamanho da posição e a reserva financeira podem estar dimensionados com base em uma distribuição otimista.

O problema não é apenas a taxa de acerto. Uma estratégia com alta taxa de acerto pode esconder uma cauda de perdas muito grande.

2.9 Exemplo de decisão de risco

Suponha duas previsões para a perda máxima de uma operação.

Modelo A

$$
P(L>500)=1\%
$$
$$
E[L \mid L>500]=700
$$

Modelo B

$$
P(L>500)=1\%
$$
$$
E[L \mid L>500]=1.400
$$

Os dois modelos atribuem a mesma probabilidade à ocorrência da perda extrema. Eles diferem na magnitude do excesso.

Para uma operação isolada, essa diferença pode ser ignorada por uma avaliação binária. Para uma sequência de operações, a diferença modifica o risco de ruína, o capital necessário e o limite de perda diária.

A frequência de um evento extremo e sua magnitude condicional são dimensões distintas do risco.

2.10 Limitações e erros comuns

Usar apenas o Brier Score para eventos extremos

O Brier Score pode ser útil para eventos binários, mas uma avaliação global pode dar peso insuficiente aos extremos. Uma métrica média pode ser dominada pelos eventos comuns.

Escolher o limiar depois de observar os resultados

A escolha oportunista do limiar aumenta o risco de encontrar padrões que não se repetirão. O limiar deve ser definido por critérios anteriores ou validado em dados fora da amostra.

Interpretar poucos eventos como evidência forte

Se há apenas cinco ocorrências extremas, a frequência observada possui alta incerteza amostral. A diferença entre 20% e 40% pode resultar de variação aleatória.

Ignorar dependência temporal

Em mercados financeiros, perdas extremas podem ocorrer agrupadas em regimes de alta volatilidade. Tratar cada observação como independente pode subestimar a incerteza.

Confundir cauda da distribuição com volatilidade média

Uma volatilidade média maior não descreve necessariamente a forma da cauda. Duas distribuições podem ter variância semelhante e probabilidades muito diferentes de eventos extremos.

Supor estacionariedade

A distribuição dos retornos pode mudar com o regime de mercado. A calibração de cauda deve ser avaliada em janelas e regimes compatíveis com a decisão.

2.11 Evidência, hipótese, modelo e interpretação

A distinção metodológica é a seguinte.

Evidência empírica: frequência observada de eventos acima de um limiar, como 30 perdas superiores a 500 pontos em 10.000 operações.

Hipótese: o modelo de previsão descreve adequadamente a probabilidade de excedência e a magnitude do excesso.

Modelo: distribuição preditiva, GPD, distribuição t de Student ou outra estrutura probabilística utilizada para representar os retornos.

Interpretação filosófica: a ideia de que uma previsão probabilística é uma afirmação condicional sobre o futuro e não uma garantia de ocorrência.

A evidência pode contradizer a hipótese. O modelo pode ser alterado. A interpretação filosófica depende do significado atribuído à probabilidade, mas não substitui a avaliação empírica.

2.12 Perguntas de revisão

1. Por que a calibração global não implica calibração de cauda?

Porque a calibração global pode ser obtida pela compensação entre erros em diferentes regiões da distribuição. O modelo pode acertar a frequência média e ainda subestimar ou superestimar eventos extremos.

2. Qual é a diferença entre frequência de excedência e magnitude do excesso?

A frequência de excedência é:

$$
P(Y>t)
$$

A magnitude do excesso descreve a distribuição de:

$$
Y-t \mid Y>t
$$

A primeira mede quantas vezes o limiar é ultrapassado. A segunda mede o tamanho dos valores acima do limiar.

3. Um modelo que prevê corretamente $P(L>500)$ está calibrado para o risco extremo?

Não necessariamente. Ele pode prever corretamente a frequência de perdas acima de 500 pontos e subestimar a magnitude dessas perdas. A calibração de cauda exige avaliar os dois componentes.

Síntese da sessão

A avaliação de uma previsão probabilística precisa considerar a região da distribuição que orienta a decisão.

Para eventos comuns, uma avaliação média pode ser suficiente. Para perdas severas, catástrofes naturais ou movimentos extremos de mercado, é necessário estudar as caudas.

A estrutura central é:

$$
P(Y>t+x)=P(Y>t)\,P(Y>t+x \mid Y>t)
$$

Essa identidade separa a frequência do evento extremo da magnitude condicional do excesso.

No contexto de trading, a consequência é direta. Um modelo pode apresentar boa calibração média, bom resultado no centro da distribuição e ainda subestimar o risco de perdas severas. A análise de cauda reduz esse ponto cego, mas exige amostras maiores, limiares definidos com critério, validação fora da amostra e atenção à dependência temporal.

Referências utilizadas

Allen, S., Koh, J., Segers, J., & Ziegel, J. (2025). Tail calibration of probabilistic forecasts. Journal of the American Statistical Association, 120(552), 2796–2808. [Dial.pr +1]

O artigo recomendado nesta sessão é o único texto indicado para leitura.
