---
sessao: 2
data: 2026-11-16
titulo: "Inferência bayesiana: atualização de crenças e marginalização"
fonte: "ChatGPT — Agendar recomendações de livros"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL; DOI preservado no texto."
---

Sessão de estudo 02
Inferência bayesiana: atualização de crenças e marginalização

Estatística bayesiana
Epistemologia
Modelagem quantitativa

Objetivo de aprendizagem: compreender como uma hipótese probabilística é atualizada diante de novas observações e como incorporar variáveis desconhecidas ao cálculo, em vez de simplesmente substituí-las por estimativas pontuais.

Pré-requisitos: probabilidade condicional, regra do produto, distribuições de probabilidade e integração básica.

1. Artigo científico para leitura integral
Texto integral disponível
Bayesian inference: more than Bayes’s theorem

Thomas J. Loredo e Robert L. Wolpert

Frontiers in Astronomy and Space Sciences, volume 11, artigo 1326926. Publicado em 22 de outubro de 2024. DOI: 10.3389/fspas.2024.1326926.

frontiersin.org
Ler artigo completo

Acesso aberto. Artigo revisado por pares. Licença Creative Commons CC BY 4.0.

Problema investigado

Os autores discutem uma limitação recorrente no ensino e na aplicação da estatística bayesiana: concentrar toda a atenção no teorema de Bayes e negligenciar a lei da probabilidade total.

A inferência bayesiana exige considerar parâmetros desconhecidos, variáveis auxiliares e incertezas relacionadas à especificação dos modelos.

O artigo demonstra que a marginalização é necessária para incorporar essas incertezas ao resultado final.

Método e contribuição

O trabalho apresenta uma exposição matemática de conceitos da inferência bayesiana, com exemplos de astroestatística.

Os principais assuntos são:

Probabilidade anterior e posterior.

Diferença entre probabilidade e verossimilhança.

Lei da probabilidade total.

Marginalização de parâmetros desconhecidos.

Comparação entre marginalização e maximização.

Propagação de erros sistemáticos.

Especificação incorreta de modelos estatísticos.

Limitações

O artigo é predominantemente teórico e didático. Não apresenta um experimento empírico destinado a demonstrar superioridade geral de métodos bayesianos.

Os autores também discutem a sensibilidade das probabilidades marginais à escolha das distribuições anteriores e a dificuldade computacional em espaços de parâmetros de alta dimensão.

Por que estudar este artigo: ele permite compreender a diferença entre estimar um parâmetro desconhecido e integrar a incerteza sobre esse parâmetro. Essa distinção é relevante em estatística, aprendizado de máquina e modelagem financeira.

2. Fundamentos da inferência bayesiana
2.1. Probabilidade anterior e posterior

Inferência bayesiana é um procedimento estatístico que atualiza uma distribuição de probabilidades sobre hipóteses ou parâmetros utilizando novas observações e um modelo probabilístico.

A expressão central é:

$$
P(H\mid D)=\frac{P(D\mid H)P(H)}{P(D)}
$$

Em que:

| Símbolo | Significado |
|---|---|
| $H$ | Hipótese |
| $D$ | Dados observados |
| $P(H)$ | Probabilidade anterior |
| $P(D\mid H)$ | Verossimilhança |
| $P(D)$ | Probabilidade marginal dos dados |
| $P(H\mid D)$ | Probabilidade posterior |

A atualização possui três componentes.

Primeiro, existe uma distribuição anterior, que representa a incerteza antes da observação dos novos dados.

Segundo, existe uma função de verossimilhança, que descreve como os dados seriam gerados sob cada hipótese.

Terceiro, existe a distribuição posterior, que incorpora os dados à distribuição anterior.

Em notação proporcional:

$$
\text{Posterior}\propto\text{Prior}\times\text{Likelihood}
$$

A normalização é necessária para que a distribuição posterior some ou integre um.

2.2. Exemplo: atualização de uma taxa de acerto

Considere um sistema hipotético que produz operações classificadas como sucesso ou fracasso.

A taxa verdadeira de sucesso, representada por $p$, é desconhecida.

Podemos atribuir inicialmente uma distribuição Beta:

$$
p\sim\text{Beta}(\alpha,\beta)
$$

Suponha:

$$
p\sim\text{Beta}(2,2)
$$

Essa distribuição tem média inicial:

$$
E[p]=\frac{2}{2+2}=0,50
$$

Agora observamos dez operações comparáveis, das quais sete foram vencedoras e três perdedoras.

Se os resultados forem modelados como observações Bernoulli independentes, a distribuição posterior será:

$$
p\mid D\sim\text{Beta}(\alpha+s,\beta+f)
$$

Substituindo:

$$
p\mid D\sim\text{Beta}(2+7,2+3)
$$
$$
p\mid D\sim\text{Beta}(9,5)
$$

A nova média posterior será:

$$
E[p\mid D]=\frac{9}{9+5}
$$
$$
E[p\mid D]\approx 0,643
$$

Atualização da estimativa

Média anterior: 50,0%
Média posterior: 64,3%

Exemplo matemático. Não representa desempenho observado de uma estratégia financeira.

A taxa estimada mudou porque novas observações foram incorporadas.

O resultado de 64,3% é uma média posterior. Não significa que a próxima operação tenha necessariamente essa probabilidade de sucesso.

A distribuição Beta contém mais informação que sua média, pois descreve também a incerteza sobre o parâmetro.

3. O problema dos parâmetros desconhecidos

Agora chegamos ao conceito central do artigo.

Marginalização é o procedimento de eliminar uma variável de uma distribuição conjunta por meio de soma ou integração, preservando a incerteza sobre as variáveis restantes.

Imagine que desejamos estimar a probabilidade de uma operação atingir o alvo antes do stop.

Essa probabilidade pode depender de uma variável que não observamos diretamente: o regime de mercado.

Considere dois regimes:

$R_1$: mercado em tendência.

$R_2$: mercado lateral.

Suponha que, diante das informações disponíveis, tenhamos:

$$
P(R_1\mid D)=0,60
$$
$$
P(R_2\mid D)=0,40
$$

As probabilidades condicionais de sucesso são:

$$
P(S\mid R_1,D)=0,70
$$
$$
P(S\mid R_2,D)=0,40
$$

Qual é a probabilidade geral de sucesso?

A lei da probabilidade total fornece a resposta:

$$
P(S\mid D)=\sum_r P(S\mid R_r,D)P(R_r\mid D)
$$

Substituindo:

$$
P(S\mid D)=(0,70\times 0,60)+(0,40\times 0,40)
$$
$$
P(S\mid D)=0,42+0,16
$$
$$
P(S\mid D)=0,58
$$

Composição da probabilidade

Mercado em tendência: 42 p.p.
Contribuição: 70% de sucesso × 60% de probabilidade do regime.

Mercado lateral: 16 p.p.
Contribuição: 40% de sucesso × 40% de probabilidade do regime.

Probabilidade marginal: 58%

Se utilizássemos somente o regime mais provável, estimaríamos 70%.

Esse resultado ignoraria a possibilidade de 40% de estarmos em um mercado lateral.

A marginalização incorpora os dois cenários.

A diferença é de 12 pontos percentuais.

Esse exemplo demonstra por que a substituição de uma variável desconhecida por sua estimativa mais provável pode distorcer uma previsão.

4. Marginalização versus maximização

Na modelagem estatística, é comum encontrar parâmetros de interesse e parâmetros auxiliares.

Considere:

$\theta$: parâmetro que queremos estimar.

$\eta$: parâmetro auxiliar desconhecido.

$D$: conjunto de observações.

A distribuição conjunta posterior é:

$$
p(\theta,\eta\mid D)
$$

Se nosso interesse está somente em $\theta$, devemos integrar a distribuição conjunta em relação a $\eta$:

$$
p(\theta\mid D)=\int p(\theta,\eta\mid D)\,d\eta
$$

Também podemos escrever:

$$
p(\theta\mid D)=\int p(\theta\mid\eta,D)p(\eta\mid D)\,d\eta
$$

A segunda expressão mostra que a distribuição de interesse é uma média ponderada das distribuições condicionais.

A maximização, por sua vez, procuraria um valor específico:

$$
\hat{\eta}=\arg\max_{\eta} p(\eta\mid D)
$$

E substituiria a incerteza sobre $\eta$ por esse valor.

São operações diferentes.

A marginalização considera a distribuição de possibilidades. A maximização identifica um ponto que otimiza determinado critério.

Em situações nas quais a incerteza sobre o parâmetro auxiliar é relevante, essas operações podem produzir resultados diferentes.

5. Aplicação em sistemas quantitativos

Considere um sistema de trading que utiliza:

EMA 9 e EMA 21.

VWAP.

Estrutura de mercado.

Volatilidade.

Volume negociado.

A variável de interesse é a probabilidade de uma configuração atingir seu objetivo.

Entretanto, essa probabilidade depende de fatores parcialmente desconhecidos.

Por exemplo, a classificação do mercado pode apresentar erro. Um movimento inicialmente identificado como tendência pode posteriormente ser classificado como lateral.

Um modelo mais completo poderia considerar:

$$
P(S\mid D)=\int P(S\mid R,\theta,D)p(R,\theta\mid D)\,dR\,d\theta
$$

Aqui, $R$ representa o regime e $\theta$ representa outros parâmetros desconhecidos.

Essa formulação incorpora simultaneamente a incerteza sobre o regime e sobre os parâmetros da estratégia.

Na pesquisa quantitativa, isso permite investigar se uma aparente vantagem estatística continua existindo depois de incorporar a incerteza de classificação, os custos e a variação dos parâmetros.

Há uma ressalva: os resultados financeiros apresentam dependência temporal, heterocedasticidade e mudanças de regime. O modelo Bernoulli independente utilizado no exemplo anterior não descreve adequadamente todas essas propriedades.

Uma aplicação real exigiria testes de especificação, validação temporal e análise de sensibilidade.

6. Limites epistemológicos da inferência bayesiana

A inferência bayesiana não elimina a necessidade de avaliar a qualidade das premissas.

É necessário distinguir quatro elementos.

| Elemento | Natureza |
|---|---|
| Dados observados | Evidência empírica |
| Distribuição anterior | Informação ou pressuposto anterior |
| Verossimilhança | Modelo probabilístico dos dados |
| Distribuição posterior | Resultado da inferência condicionada ao modelo |

Se o modelo estiver mal especificado, a distribuição posterior poderá apresentar elevada concentração em torno de uma estimativa incorreta.

Se a distribuição anterior for inadequada, a atualização poderá ser sensível a essa escolha.

Se variáveis relevantes forem omitidas, a incerteza final poderá ser subestimada.

A inferência bayesiana formaliza a atualização de crenças dentro de um modelo. Ela não demonstra, por si só, que o modelo corresponde ao mecanismo real que gerou os dados.

7. Exercícios de revisão

Questão 1. Um pesquisador possui uma distribuição anterior Beta(3, 3). Observa 12 sucessos e 8 fracassos em uma sequência de ensaios Bernoulli. Qual será a distribuição posterior?

Resposta comentada:

$$
\text{Beta}(3+12,3+8)=\text{Beta}(15,11)
$$

A média posterior será:

$$
\frac{15}{26}\approx 57,69\%
$$

Questão 2. Um modelo estima 80% de probabilidade de sucesso em determinado regime, mas existe apenas 30% de probabilidade de estarmos nesse regime. Em outro regime, a probabilidade de sucesso é 40%. Qual é a probabilidade marginal de sucesso?

Resposta comentada:

$$
P(S)=0,80(0,30)+0,40(0,70)
$$
$$
P(S)=0,24+0,28=52\%
$$

Questão 3. Por que marginalizar um parâmetro desconhecido pode produzir resultado diferente de utilizar sua estimativa de máxima probabilidade?

Resposta comentada:

Porque a marginalização considera toda a distribuição de incerteza do parâmetro, ponderando os diferentes valores possíveis. A maximização utiliza um único valor. Quando existe assimetria, incerteza elevada ou dependência entre parâmetros, os resultados podem divergir.

8. Registro de progressão
Programa de estudos

Sessão 01: Calibração probabilística

Abordado

Brier Score, regras de pontuação e avaliação de previsões.

Sessão 02: Inferência bayesiana

Abordado

Distribuições anteriores e posteriores, verossimilhança e marginalização.

Próxima etapa: Teoria da decisão

Próximo tópico

Utilidade esperada, funções de perda, valor da informação e decisões ótimas sob incerteza.

A sequência conceitual é: primeiro avaliar a qualidade das previsões, depois atualizar probabilidades diante de evidências e, em seguida, determinar quais decisões devem ser tomadas com base nessas probabilidades.
