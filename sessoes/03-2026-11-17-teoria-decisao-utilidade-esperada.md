---
sessao: 3
data: 2026-11-17
titulo: "Teoria da decisão, utilidade esperada e aversão ao risco"
fonte: "ChatGPT — Agendar recomendações de livros"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL; DOI preservado no texto. Gráfico e quiz interativos embutidos foram transcritos como texto nos lugares correspondentes."
---

Sessão de estudo 03
Teoria da decisão, utilidade esperada e aversão ao risco

Decisão sob incerteza
Economia comportamental
Finanças quantitativas

Objetivo de aprendizagem: compreender como transformar probabilidades e resultados em uma decisão racional, distinguindo retorno esperado, utilidade esperada, risco, ambiguidade e limites do modelo.

Pré-requisitos: probabilidade, valor esperado, função côncava e marginalização. A sessão anterior apresentou a inferência bayesiana como procedimento para atualizar crenças. Esta sessão trata da etapa seguinte: como agir diante das probabilidades atualizadas.

1. Artigo científico para leitura integral
Texto integral disponível
Risk Aversion in the Lab and in the Field: New Evidence and a Meta-Analysis of Decision-Making under Risk

Daniel John Muñoz Torrecilla e colaboradores

Journal of Risk and Uncertainty, volume 71, páginas 129–173. Publicado em 5 de novembro de 2025. DOI: 10.1007/s11166-025-09453-2.

link.springer.com
Ler artigo completo

Acesso aberto. Artigo revisado por pares. Licença Creative Commons CC BY 4.0.

Problema investigado

A literatura sobre aversão ao risco contém resultados divergentes. Experimentos de laboratório geralmente apresentam escolhas binárias entre loterias. Estudos de campo analisam decisões financeiras, de saúde e de consumo. Os resultados nem sempre convergem, e não está claro se o comportamento observado reflete uma preferência estável ou se depende do contexto.

O artigo investiga as possíveis razões dessa divergência. Os autores destacam três fatores:

- O tipo de tarefa utilizado.
- O domínio da decisão.
- As características sociodemográficas dos participantes.

Método e contribuição

O estudo combina um novo experimento de laboratório com uma meta-análise de 69 estudos, reunindo 23.237 participantes.

A meta-análise organizou evidências sobre a associação entre aversão ao risco e características como idade, gênero, educação, renda e inteligência.

O estudo também comparou diferentes medidas e formas de apresentar as escolhas.

Resultados principais

Os autores encontraram evidência de que a aversão ao risco não é apenas uma característica fixa do indivíduo. Ela varia conforme a estrutura da tarefa, o domínio e o contexto.

A relação entre aversão ao risco e características sociodemográficas não foi consistente em todos os estudos. Os resultados dependem da medida utilizada e do tipo de decisão analisada. [Springer]

Limitações

A meta-análise combina estudos heterogêneos. Diferenças nos métodos podem produzir diferenças nos resultados.

Além disso, escolhas financeiras de laboratório não reproduzem necessariamente decisões reais de longo prazo, nas quais riqueza, liquidez, obrigações familiares e experiência alteram os resultados.

Por que estudar este artigo: ele mostra que um parâmetro de aversão ao risco estimado em uma tarefa não pode ser transferido automaticamente para outra situação. Essa questão é relevante para quem estima risco financeiro a partir de testes, backtests ou séries históricas.

2. Fundamentos da teoria da decisão
2.1. Valor esperado

Uma decisão envolve um conjunto de ações possíveis e um conjunto de estados incertos.

Para cada ação $a$ e estado $s$, existe um resultado $x(a,s)$.

A probabilidade do estado é $P(s)$.

O valor esperado da ação é:

$$
E[X\mid a]=\sum_s P(s)x(a,s)
$$

Se duas ações são comparadas exclusivamente pelo valor esperado, a regra é:

$$
a^*=\arg\max_a E[X\mid a]
$$

Considere duas estratégias de operação.

Estratégia A

- Ganha 200 com probabilidade 0,60.
- Perde 200 com probabilidade 0,40.

$$
E[X_A]=0,60(200)+0,40(-200)
$$
$$
E[X_A]=120-80=40
$$

Estratégia B

- Ganha 80 com probabilidade 0,90.
- Perde 200 com probabilidade 0,10.

$$
E[X_B]=0,90(80)+0,10(-200)
$$
$$
E[X_B]=72-20=52
$$

Pelo critério do valor esperado, a estratégia B é superior.

A taxa de acerto da estratégia B também é maior, mas essa não é a razão matemática da preferência. O resultado decorre da combinação entre probabilidades e magnitudes.

2.2. Valor esperado e risco

O valor esperado não mede a dispersão dos resultados.

Duas estratégias podem apresentar o mesmo valor esperado e riscos diferentes.

Considere:

Estratégia C

- Ganha 100 com probabilidade 0,50.
- Perde 100 com probabilidade 0,50.

$$
E[X_C]=0
$$

Estratégia D

- Ganha 1.000 com probabilidade 0,50.
- Perde 1.000 com probabilidade 0,50.

$$
E[X_D]=0
$$

As duas possuem valor esperado zero, mas a estratégia D possui variância muito maior.

A variância é:

$$
\operatorname{Var}(X)=E[(X-E[X])^2]
$$

Para C:

$$
\operatorname{Var}(X_C)=10.000
$$

Para D:

$$
\operatorname{Var}(X_D)=1.000.000
$$

Portanto, o valor esperado isolado não caracteriza completamente uma decisão arriscada.

É necessário considerar:

- dispersão dos resultados
- probabilidade de perdas extremas
- tamanho da posição
- patrimônio disponível
- obrigações financeiras
- horizonte temporal
- possibilidade de repetir a decisão

2.3. Utilidade esperada

A teoria da utilidade esperada substitui o resultado monetário $x$ por uma função de utilidade $u(x)$.

A utilidade esperada de uma ação é:

$$
EU(a)=\sum_s P(s)u(x(a,s))
$$

A decisão racional, segundo esse modelo, é:

$$
a^*=\arg\max_a EU(a)
$$

A função de utilidade pode ser linear, côncava ou convexa.

Se a função é linear:

$$
u(x)=x
$$

o agente é neutro ao risco. Ele compara as alternativas pelo valor monetário esperado.

Se a função é côncava:

$$
u''(x)<0
$$

o agente apresenta aversão ao risco. Uma perda de determinado tamanho reduz a utilidade mais do que um ganho equivalente a aumenta.

Se a função é convexa:

$$
u''(x)>0
$$

o agente apresenta propensão ao risco.

3. Aversão ao risco e equivalente certo

Considere a função de utilidade logarítmica:

$$
u(w)=\ln(w)
$$

em que $w$ representa riqueza.

Uma loteria oferece:

- riqueza final de 100 com probabilidade 0,50
- riqueza final de 200 com probabilidade 0,50

A riqueza esperada é:

$$
E[W]=0,50(100)+0,50(200)=150
$$

A utilidade esperada é:

$$
EU=0,50\ln(100)+0,50\ln(200)
$$

O equivalente certo é o valor garantido que produz a mesma utilidade:

$$
CE=\exp(EU)
$$

Calculando:

$$
CE=\sqrt{100\times 200}
$$
$$
CE\approx 141,42
$$

O agente considera a loteria equivalente a receber 141,42 com certeza, embora a riqueza esperada seja 150.

A diferença:

$$
150-141,42=8,58
$$

pode ser interpretada como o prêmio de risco que o agente estaria disposto a pagar para eliminar a incerteza.

[Gráfico interativo embutido: “Equivalente certo da loteria”; eixo “Valor”, com barras “Equivalente certo” = 141,42 e “Riqueza esperada” = 150.]

4. Função de utilidade CRRA

Uma função amplamente utilizada em economia e finanças é a utilidade com aversão relativa ao risco constante, conhecida como CRRA.

$$
u(w)=\frac{w^{1-\gamma}}{1-\gamma},\qquad \gamma\neq 1
$$

O parâmetro $\gamma$ mede a aversão relativa ao risco.

Se:

$$
\gamma=0
$$

a função é linear e o agente é neutro ao risco.

Se:

$$
\gamma>0
$$

o agente é avesso ao risco.

Quanto maior $\gamma$, maior a penalização aplicada à dispersão dos resultados.

Para $\gamma=1$, a forma limite é a utilidade logarítmica:

$$
u(w)=\ln(w)
$$

A utilidade CRRA possui uma propriedade importante: a aversão relativa ao risco permanece constante quando a riqueza muda proporcionalmente.

Isso não significa que uma pessoa mantenha o mesmo comportamento em todas as situações. Significa apenas que o modelo impõe essa propriedade matemática.

5. Decisão sequencial e função de perda

A teoria da decisão não se limita a maximizar ganhos. Em muitos problemas, o objetivo é minimizar uma função de perda.

Considere uma decisão $a$, um estado $s$ e uma função de perda $L(a,s)$.

A perda esperada é:

$$
E[L(a,S)]=\sum_s P(s)L(a,s)
$$

A ação ótima é:

$$
a^*=\arg\min_a E[L(a,S)]
$$

Exemplo

Um modelo classifica um regime de mercado como tendência ou lateral.

Se o regime verdadeiro é tendência e o modelo classifica como lateral, ocorre uma perda de oportunidade.

Se o regime verdadeiro é lateral e o modelo classifica como tendência, pode ocorrer uma entrada inadequada e uma perda financeira.

Os dois erros não possuem necessariamente o mesmo custo.

Portanto, a taxa de acerto da classificação não é suficiente. É necessário especificar a função de perda.

Uma classificação com 70% de acurácia pode ser inadequada se os erros restantes forem muito caros.

Uma classificação com 60% de acurácia pode ser economicamente útil se os acertos produzirem ganhos superiores aos custos dos erros.

6. Probabilidade, ambiguidade e incerteza de modelo

Na teoria clássica da utilidade esperada, as probabilidades são tratadas como conhecidas.

Na prática, a probabilidade pode ser estimada com erro ou pode não existir uma única distribuição aceitável.

Considere uma probabilidade de sucesso $p$.

Se o modelo estima:

$$
\hat{p}=0,58
$$

esse valor não deve ser confundido com a probabilidade verdadeira.

Ele é uma estimativa condicionada a dados, variáveis e premissas.

A ambiguidade ocorre quando o agente não consegue atribuir uma única distribuição de probabilidades ao problema.

Uma forma de representar essa situação é considerar um conjunto de probabilidades possíveis:

$$
p\in[0,45,\ 0,65]
$$

A decisão pode ser avaliada em todo esse intervalo.

Se a decisão permanece vantajosa para todos os valores plausíveis, ela é robusta.

Se a vantagem desaparece quando $p$ assume valores menores, a decisão depende criticamente da estimativa.

7. Aplicação ao trading

Considere uma operação com:

- ganho potencial de 300
- perda potencial de 200
- probabilidade estimada de sucesso de 0,55

O valor esperado é:

$$
E[X]=0,55(300)+0,45(-200)
$$
$$
E[X]=165-90=75
$$

O valor esperado é positivo.

Isso não implica automaticamente que a operação deva ser realizada com qualquer tamanho de posição.

Se o capital disponível é de 2.000, uma perda de 200 representa 10% do capital.

Se o capital disponível é de 20.000, a mesma perda representa 1% do capital.

A utilidade da perda depende da riqueza inicial.

Considere a utilidade logarítmica.

Para capital inicial de 2.000:

$$
EU=0,55\ln(2.300)+0,45\ln(1.800)
$$

Para capital inicial de 20.000:

$$
EU=0,55\ln(20.300)+0,45\ln(19.800)
$$

A operação tem o mesmo valor monetário esperado nos dois casos, mas a importância relativa da perda é diferente.

A decisão racional deve considerar:

- capital disponível
- tamanho da posição
- probabilidade estimada
- magnitude da perda
- correlação com outras posições
- liquidez
- custos de execução
- possibilidade de repetição
- risco de ruína

Uma estratégia com valor esperado positivo pode ser inadequada se o tamanho da posição criar probabilidade relevante de perda irreversível.

8. Teoria dos prospectos

A teoria dos prospectos foi proposta para explicar desvios sistemáticos em relação à utilidade esperada.

Dois elementos são centrais.

Primeiro, as pessoas avaliam resultados em relação a um ponto de referência, e não apenas em relação à riqueza final.

Segundo, perdas tendem a exercer impacto psicológico maior do que ganhos equivalentes.

Uma representação simplificada é:

$$
v(x)=\begin{cases}x^{\alpha}, & x\geq 0\\-\lambda(-x)^{\beta}, & x<0\end{cases}
$$

Em que:

- $x$ é o resultado em relação ao ponto de referência
- $\lambda>1$ representa aversão à perda
- $\alpha$ e $\beta$ controlam a curvatura da função

A teoria também propõe que as pessoas transformam probabilidades por meio de uma função de ponderação. Eventos muito improváveis podem receber peso excessivo, enquanto diferenças entre probabilidades intermediárias podem ser subestimadas.

A teoria dos prospectos é um modelo descritivo. Ela busca descrever como as pessoas decidem. A utilidade esperada é frequentemente utilizada como modelo normativo, isto é, como critério de decisão racional sob determinadas condições.

9. Limites epistemológicos

A teoria da decisão depende de elementos que não são diretamente observáveis.

É necessário distinguir:

| Elemento | Natureza |
|---|---|
| Probabilidade estimada | Inferência estatística |
| Resultado financeiro | Observação empírica |
| Função de utilidade | Representação das preferências |
| Ponto de referência | Construção psicológica ou institucional |
| Decisão ótima | Conclusão condicionada ao modelo |

Uma função de utilidade não é uma medida física da satisfação. É uma representação matemática de preferências sob determinadas condições.

Uma probabilidade estimada também não é uma propriedade garantida do futuro. Ela depende do modelo e dos dados utilizados.

A decisão ótima é, portanto, uma conclusão condicional.

Ela depende de:

- probabilidades
- resultados possíveis
- função de utilidade
- função de perda
- restrições
- horizonte temporal

10. Exercícios de revisão

[Quiz interativo embutido: “Exercícios de revisão”, com as três perguntas abaixo e as alternativas indicadas.]

Questão 1. Uma estratégia ganha 400 com probabilidade 0,40 e perde 200 com probabilidade 0,60. Qual é o valor esperado?
Alternativas: −40; 0; 40; 160.
Questão 2. Dois investimentos têm o mesmo valor esperado, mas um deles apresenta maior variância. Um investidor avesso ao risco tende a preferir qual deles?
Alternativas: O investimento de maior variância; O investimento de menor variância; Ambos são necessariamente equivalentes; Não é possível comparar.
Questão 3. Por que o valor esperado positivo não é suficiente para determinar o tamanho da posição?
Alternativas: Porque o valor esperado ignora a riqueza inicial e o risco de perdas relevantes; Porque toda operação com valor esperado positivo deve ser evitada; Porque a probabilidade não influencia o resultado; Porque o valor esperado não pode ser calculado.

Respostas comentadas:

Questão 1

$$
E[X]=0,40(400)+0,60(-200)
$$
$$
E[X]=160-120=40
$$

Questão 2

Um agente avesso ao risco prefere menor dispersão quando o valor esperado é igual.

Questão 3

O tamanho da posição altera a magnitude das perdas em relação ao capital. Uma estratégia pode ter valor esperado positivo e ainda produzir risco excessivo de ruína se for executada com tamanho inadequado.

11. Registro de progressão
Programa de estudos

Sessão 01: Calibração probabilística

Abordado

Brier Score, regras de pontuação e avaliação de previsões.

Sessão 02: Inferência bayesiana

Abordado

Distribuições anteriores e posteriores, verossimilhança e marginalização.

Sessão 03: Teoria da decisão

Abordado

Utilidade esperada, aversão ao risco, ambiguidade e teoria dos prospectos.

Próxima etapa: Psicologia cognitiva

Próximo tópico

Memória de trabalho, carga cognitiva e autorregulação.

A sequência conceitual é: avaliar previsões, atualizar probabilidades, decidir sob incerteza e compreender as limitações cognitivas do decisor.
