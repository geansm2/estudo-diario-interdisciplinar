---
sessao: 27
data: 2026-12-13
titulo: "Incerteza aleatória, incerteza epistêmica e limites de confiança em modelos preditivos"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada; fórmulas reconstruídas em LaTeX; links de citação sem URL, DOIs preservados no texto."
---

# Sessão de estudo 27

## Tema

Incerteza aleatória, incerteza epistêmica e limites de confiança em modelos preditivos

Campo principal: fundamentos do conhecimento, estatística e decisão sob incerteza.

Conexões: sistemas complexos, epistemologia aplicada, aprendizado de máquina e gestão de risco.

## 1. Artigo para leitura

### Referência

Título: Implicit versus explicit Bayesian priors for epistemic uncertainty estimation in clinical decision support

Autores: Malte Blattmann, Adrian Lindenmeyer, Stefan Franke, Thomas Neumuth e Daniel Schneider.

Periódico: PLOS Digital Health, volume 4, número 7, artigo e0000801.

Data de publicação: 29 de julho de 2025.

Texto integral em acesso aberto: PLOS Digital Health

DOI: 10.1371/journal.pdig.0000801

O artigo é uma pesquisa original revisada por pares e está disponível integralmente sob licença Creative Commons. O estudo utiliza dados do ensaio PLCO, administrados pelo National Cancer Institute. Os dados individuais não foram liberados publicamente devido a restrições de privacidade, mas podem ser solicitados conforme os critérios do NCI. [PLOS]

### Problema de pesquisa

Modelos de aprendizado de máquina podem apresentar probabilidades bem calibradas dentro da distribuição de treinamento e, ainda assim, produzir previsões excessivamente confiantes para casos muito diferentes daqueles observados durante o treinamento.

Esse problema é especialmente relevante em sistemas de apoio à decisão clínica. Um modelo pode fornecer uma probabilidade numérica precisa para pacientes semelhantes aos dados históricos, mas não reconhecer adequadamente quando está operando fora de sua base de conhecimento.

O artigo investiga se diferentes métodos bayesianos conseguem estimar de forma confiável a incerteza epistêmica, isto é, a incerteza associada à falta de conhecimento, à insuficiência de dados ou à inadequação do modelo.

### Método

Os autores compararam três estratégias de aprendizado profundo para prever mortalidade específica por câncer de próstata em um horizonte de 13 anos:

- redes neurais bayesianas com priors implícitos
- ensembles de redes neurais
- spectral-normalized neural Gaussian processes, conhecidos como SNGP, com priors funcionais explícitos e sensíveis à distância no espaço de entrada

O conjunto utilizado continha aproximadamente 7.664 pacientes elegíveis, dos quais 536 morreram por câncer de próstata no período considerado. Foram usadas 34 características clínicas e comportamentais após a seleção de variáveis. [PLOS]

Os autores avaliaram:

- discriminação preditiva
- calibração das probabilidades
- capacidade de detectar entradas fora da distribuição
- correspondência entre incerteza estimada e desempenho real

### Resultados principais

Os três métodos apresentaram desempenho discriminativo semelhante, com área sob a curva ROC próxima de 0,86.

As probabilidades preditivas foram bem calibradas para casos dentro da distribuição observada.

As diferenças apareceram na estimativa da incerteza epistêmica. Os métodos baseados em priors implícitos apresentaram maior dificuldade para reconhecer quando uma nova entrada estava distante dos dados conhecidos.

O SNGP, que incorpora uma estrutura de distância no espaço funcional, produziu estimativas mais confiáveis de incerteza epistêmica e detectou melhor casos fora da distribuição.

A conclusão principal é que boa acurácia média e boa calibração populacional não garantem que o modelo saiba reconhecer os próprios limites em cada caso individual. [PLOS]

### Argumento central

O estudo distingue duas fontes de incerteza:

$$
\text{incerteza preditiva} = \text{incerteza aleatória} + \text{incerteza epistêmica}
$$

A incerteza aleatória decorre da variabilidade inerente ao processo observado. Mais dados semelhantes podem não eliminá-la.

A incerteza epistêmica decorre de conhecimento insuficiente. Ela tende a ser maior quando o modelo encontra poucos exemplos semelhantes ou quando a estrutura escolhida não representa adequadamente o problema.

Essa distinção é relevante porque as respostas práticas são diferentes:

- incerteza aleatória exige aceitar variabilidade, modelar dispersão ou coletar variáveis adicionais
- incerteza epistêmica exige mais dados representativos, revisão de hipóteses, mudança de modelo ou abstinência decisória

### Limitações

O estudo utiliza um único domínio clínico, um único desfecho e uma base histórica específica. A superioridade do SNGP pode não se repetir em outros problemas.

Os dados são observacionais dentro de uma coorte originalmente construída para um ensaio de rastreamento. A qualidade da incerteza depende da qualidade e representatividade das variáveis disponíveis.

A incerteza epistêmica não é diretamente observável. Ela é avaliada por aproximações, como desempenho fora da distribuição, distância entre entradas e confiabilidade das previsões.

A ausência de dados públicos limita a reprodução independente completa do experimento.

O estudo não avalia diretamente como médicos interpretam as medidas de incerteza nem se a comunicação dessas medidas melhora decisões clínicas reais.

### Classificação epistemológica

Evidência empírica: métodos diferentes apresentaram desempenho preditivo semelhante, mas diferenças relevantes na qualidade da incerteza estimada.

Hipótese: priors funcionais explícitos e sensíveis à distância produzem estimativas mais confiáveis de incerteza epistêmica.

Modelo: modelos bayesianos aproximados que produzem uma distribuição preditiva e uma medida de desconhecimento por caso.

Interpretação filosófica: uma previsão não é epistemicamente adequada apenas porque acerta com frequência. Ela precisa indicar quando sua base de conhecimento é insuficiente.

## 2. Aula: aleatoriedade, desconhecimento e decisão robusta

### Objetivo de aprendizagem

Ao final da sessão, você deverá ser capaz de:

1. distinguir incerteza aleatória de incerteza epistêmica
2. explicar por que uma probabilidade bem calibrada não resolve todos os problemas de decisão
3. decompor uma previsão em variabilidade do processo e incerteza sobre o modelo
4. interpretar casos fora da distribuição de treinamento
5. aplicar a distinção a estudo, análise de dados e trading

## 3. Pré-requisitos

São úteis:

- probabilidade condicional
- esperança matemática
- variância
- regressão ou classificação
- calibração
- noção básica de inferência bayesiana

A formalização completa exige conhecimento de modelos hierárquicos, processos gaussianos e inferência aproximada. A aula usa uma versão simplificada.

## 4. Duas fontes diferentes de incerteza

### 4.1 Incerteza aleatória

A incerteza aleatória é a variabilidade inerente ao processo que gera os dados.

Considere um resultado binário:

$$
Y \in \{0,1\}
$$

Mesmo conhecendo perfeitamente as variáveis observadas $X=x$, pode permanecer:

$$
P(Y=1 \mid X=x) = 0,7
$$

O resultado não é determinado por $X$. Há fatores não observados, ruído ou variabilidade intrínseca.

Mais dados do mesmo tipo podem estimar melhor o valor 0,7, mas não transformarão necessariamente 0,7 em 1.

### 4.2 Incerteza epistêmica

A incerteza epistêmica é a incerteza sobre a função, os parâmetros, a estrutura causal ou a região do espaço de entrada.

Um modelo pode não saber como o sistema funciona porque:

- há poucos dados
- os dados são pouco representativos
- o modelo é inadequado
- existem várias funções compatíveis com os dados
- a nova entrada está fora do suporte observado

Em princípio, dados adicionais representativos podem reduzir essa incerteza.

## 5. Formulação bayesiana

Considere um modelo com parâmetros $\theta$.

A previsão posterior é:

$$
p(y \mid x,D) = \int p(y \mid x,\theta)\,p(\theta \mid D)\,d\theta
$$

onde:

- $D$ é o conjunto de dados
- $p(\theta \mid D)$ é a distribuição posterior dos parâmetros
- $p(y \mid x,\theta)$ é a previsão condicionada aos parâmetros

A incerteza preditiva incorpora duas fontes:

- variabilidade de $y$ mesmo com $\theta$ conhecido
- incerteza sobre qual $\theta$ é adequado

A decomposição da variância pode ser escrita como:

$$
\operatorname{Var}(Y \mid x,D) = E_{\theta \mid D}[\operatorname{Var}(Y \mid x,\theta)] + \operatorname{Var}_{\theta \mid D}[E(Y \mid x,\theta)]
$$

O primeiro termo representa a incerteza aleatória:

$$
E_{\theta \mid D}[\operatorname{Var}(Y \mid x,\theta)]
$$

O segundo representa a incerteza epistêmica:

$$
\operatorname{Var}_{\theta \mid D}[E(Y \mid x,\theta)]
$$

A decomposição é uma aplicação da lei da variância total.

## 6. Exemplo numérico

Suponha que três modelos plausíveis produzam as seguintes probabilidades de um evento:

$$
p_1 = 0,2,\qquad p_2 = 0,5,\qquad p_3 = 0,8
$$

A média das previsões é:

$$
\bar{p} = \frac{0,2+0,5+0,8}{3} = 0,5
$$

A previsão média é 50%. Porém, a dispersão entre os modelos é alta.

A variância entre modelos é:

$$
\frac{(0,2-0,5)^2+(0,5-0,5)^2+(0,8-0,5)^2}{3} = 0,06
$$

Esse valor representa incerteza epistêmica elevada. Os modelos discordam porque os dados não determinam claramente a função relevante ou porque a entrada está em região pouco conhecida.

Agora considere três modelos que produzem:

$$
p_1 = 0,49,\quad p_2 = 0,50,\quad p_3 = 0,51
$$

A média continua próxima de 0,50, mas a dispersão é muito menor.

Nos dois casos, a previsão média é igual. A situação epistemológica é diferente.

## 7. Por que a calibração média não basta

Suponha que um sistema apresente confiança de 80% em 1.000 casos e acerte 800. Ele está calibrado globalmente.

Agora divida os casos em dois grupos:

- 500 casos semelhantes aos dados de treinamento, com acurácia de 95%
- 500 casos fora da distribuição, com acurácia de 65%

A média continua sendo:

$$
\frac{475+325}{1000} = 0,80
$$

A calibração agregada parece perfeita.

Mas a confiança é inadequada para os casos fora da distribuição. O usuário pode interpretar 80% como igualmente confiável nos dois grupos, embora o risco real seja diferente.

A métrica agregada ocultou heterogeneidade epistemológica.

A análise correta precisa avaliar:

$$
P(Y=1 \mid C=p,\ X \in \text{região})
$$

e não apenas:

$$
P(Y=1 \mid C=p)
$$

## 8. Dentro e fora da distribuição

Considere uma distribuição de treinamento:

$$
X \sim P_{\text{train}}(X)
$$

Na implantação, o modelo recebe:

$$
X \sim P_{\text{deployment}}(X)
$$

Se:

$$
P_{\text{deployment}}(X) \neq P_{\text{train}}(X)
$$

há mudança de distribuição.

Ela pode ocorrer porque:

- a população mudou
- os instrumentos mudaram
- a variável foi medida de outra forma
- o ambiente institucional mudou
- o processo causal foi alterado
- surgiu um regime inexistente no treinamento

Uma entrada fora da distribuição não é automaticamente errada ou impossível. Ela indica que o modelo possui menos evidência histórica para aquela região.

A consequência correta não é necessariamente rejeitar a previsão. É reduzir sua confiança, solicitar informação adicional, revisar o modelo ou encaminhar a decisão para avaliação humana.

## 9. Priors implícitos e explícitos

Todo modelo estatístico possui algum viés indutivo. Ele favorece certas funções, relações ou estruturas antes de observar todos os dados.

Um prior implícito surge de:

- arquitetura
- regularização
- função de perda
- inicialização
- otimização
- representação das variáveis

Um prior explícito é definido diretamente na formulação probabilística ou funcional do modelo.

A diferença prática é de transparência e controle.

Se o modelo opera em região desconhecida, o prior influencia a extrapolação. Dois modelos podem ajustar igualmente bem os dados observados e produzir previsões muito diferentes fora deles.

A adequação do modelo depende tanto de:

$$
\text{ajuste aos dados}
$$

quanto de:

$$
\text{comportamento fora dos dados observados}
$$

## 10. O problema da extrapolação

Considere os dados:

$$
(1,2),\ (2,4),\ (3,6)
$$

Duas funções podem ajustar perfeitamente esses pontos:

$$
f_1(x) = 2x
$$

$$
f_2(x) = 2x + (x-1)(x-2)(x-3)
$$

Nos pontos observados:

$$
f_1(x) = f_2(x)
$$

Mas para $x=4$:

$$
f_1(4) = 8
$$

$$
f_2(4) = 8 + 3 \cdot 2 \cdot 1 = 14
$$

O ajuste nos dados não identifica sozinho o comportamento fora deles.

A incerteza epistêmica nasce da multiplicidade de funções compatíveis com os dados.

Esse problema é central em:

- previsão financeira
- ciência climática
- diagnóstico
- estimativas de demanda
- avaliação de políticas públicas

## 11. Decisão sob incerteza epistêmica

Se a consequência de um erro for baixa, uma previsão incerta pode ser suficiente para orientar uma ação.

Se a consequência de um erro for alta, a incerteza epistêmica deve alterar a política de decisão.

Uma regra simples é:

$$
\text{agir se } E[U(a) \mid D] - \lambda \cdot \text{Risco}(a \mid D) > \text{custo da espera}
$$

onde:

- $E[U(a) \mid D]$ é a utilidade esperada
- $\lambda$ é a aversão ao risco
- $\text{Risco}(a \mid D)$ inclui variabilidade e desconhecimento
- custo da espera representa o custo de coletar mais dados ou adiar a decisão

Em cenários de incerteza epistêmica alta, pode ser racional:

- coletar mais dados
- buscar uma segunda fonte
- reduzir exposição
- usar uma política conservadora
- estabelecer limites de decisão
- abster-se temporariamente

## 12. Aplicação ao estudo

Imagine dois estudantes que respondem corretamente a 80% das questões de um capítulo.

O primeiro resolve questões do mesmo formato usado no treinamento.

O segundo resolve problemas novos, com transferência conceitual.

A acurácia média é igual, mas a incerteza epistêmica do primeiro pode ser maior em tarefas inéditas porque seu desempenho foi avaliado apenas dentro do domínio conhecido.

Para distinguir as situações, é necessário variar:

- formulação
- nível de abstração
- contexto
- ordem das informações
- tipo de problema
- necessidade de justificar a resposta

Uma estratégia de aprendizagem robusta inclui:

$$
\text{prática conhecida} + \text{transferência} + \text{feedback} + \text{variação contextual}
$$

A transferência é uma forma de teste fora da distribuição de treinamento.

## 13. Aplicação ao trading

Em trading, a incerteza aleatória pode resultar da variabilidade normal dos retornos mesmo quando o regime é conhecido.

A incerteza epistêmica aparece quando o trader não sabe se o padrão atual pertence ao mesmo processo que gerou os dados históricos.

Exemplos:

- mudança de volatilidade
- alteração de liquidez
- evento macroeconômico
- mudança de composição dos participantes
- comportamento incomum após abertura
- quebra da relação entre preço e volume
- estratégia avaliada em uma amostra que não contém o regime atual

Uma estratégia pode ter:

- boa expectativa histórica
- boa calibração dentro da amostra
- alta incerteza epistêmica no pregão atual

A resposta correta não é necessariamente abandonar toda operação. É condicionar o tamanho da posição à incerteza sobre o regime.

Uma função simples poderia ser:

$$
q_t = q_{\max} \cdot (1-u_t)
$$

onde:

- $q_t$ é o tamanho da posição
- $q_{\max}$ é o tamanho máximo permitido
- $u_t \in [0,1]$ é uma medida normalizada de incerteza epistêmica

Se $u_t$ aumenta, a exposição diminui.

Essa formulação é um modelo de gestão de risco, não um resultado empírico do artigo.

A decisão deve separar:

- incerteza sobre o resultado do trade
- incerteza sobre o regime de mercado
- qualidade da execução
- custo da perda
- possibilidade de obter informação adicional

## 14. Limites e erros comuns

### Confundir incerteza epistêmica com risco observado

Uma série histórica pode ter baixa variância e ainda assim estar fora do regime relevante.

### Tratar ensemble como garantia de incerteza correta

Modelos diferentes podem convergir para previsões semelhantes sem representar toda a incerteza do espaço de hipóteses.

### Usar distância geométrica como verdade epistemológica

Uma entrada distante dos dados históricos pode ser relevante e previsível. Distância é um indicador, não uma prova de erro.

### Reduzir toda incerteza a um único número

A incerteza pode envolver parâmetros, modelo, dados, medição e mudança causal. Um escore único pode ocultar a origem do problema.

### Confundir mais dados com solução automática

Dados adicionais reduzem incerteza epistêmica apenas se forem representativos e informativos.

### Avaliar apenas desempenho médio

Métricas agregadas podem esconder falhas em subgrupos, regimes ou regiões do espaço de entrada.

### Interpretação causal indevida

Uma previsão de risco não informa automaticamente o efeito de uma intervenção.

### Usar uma confiança fora do domínio de validação

A calibração precisa ser validada na população e no tipo de tarefa em que a previsão será usada.

## 15. Diferenciação epistemológica

Evidência empírica: métodos comparados no estudo apresentaram acurácia e calibração populacional semelhantes, mas diferenças na capacidade de quantificar incerteza epistêmica e detectar casos fora da distribuição. [PLOS]

Hipótese: priors funcionais explícitos e sensíveis à distância produzem melhores estimativas de desconhecimento em novas entradas.

Modelo: distribuição posterior sobre funções e decomposição da variância preditiva em componentes aleatórios e epistêmicos.

Interpretação filosófica: uma previsão confiável deve indicar não só o que acredita, mas também o limite de sua base de conhecimento.

## 16. Perguntas de revisão

### 1. Qual é a diferença entre incerteza aleatória e epistêmica?

A incerteza aleatória é variabilidade inerente ao processo. Mesmo com informação perfeita, o resultado pode permanecer incerto.

A incerteza epistêmica decorre de conhecimento insuficiente, dados limitados, modelo inadequado ou extrapolação. Em princípio, pode ser reduzida com dados representativos ou mudança de modelo.

### 2. Por que uma boa calibração global pode esconder falhas graves?

Porque a média pode misturar casos fáceis e casos fora da distribuição.

Um modelo pode ser muito confiável em casos familiares e muito menos confiável em casos novos. A calibração agregada pode parecer adequada mesmo quando a confiança é inadequada justamente nos casos de maior risco.

### 3. Qual é a resposta operacional mais adequada para alta incerteza epistêmica?

Depende do custo do erro. As opções incluem coletar dados, consultar outra fonte, reduzir exposição, usar uma política conservadora, adiar a decisão ou abster-se.

A escolha deve considerar a utilidade esperada e o custo de permanecer ignorante.

## 17. Exercício de aplicação

Considere dois modelos para uma previsão binária.

### Caso A

As previsões dos modelos são:

$$
0,48,\ 0,50,\ 0,52
$$

### Caso B

As previsões são:

$$
0,10,\ 0,50,\ 0,90
$$

A média nos dois casos é:

$$
\bar{p} = 0,50
$$

A variância no Caso A é baixa. A incerteza sobre a função é pequena entre os modelos.

A variância no Caso B é alta. Os modelos discordam substancialmente.

Se o custo do erro for baixo, a média de 0,50 pode ser suficiente para uma decisão exploratória.

Se o custo do erro for alto, o Caso B exige:

- investigação adicional
- redução de exposição
- validação por outra base
- possível abstinência

A média da previsão não captura a dispersão entre modelos.

## 18. Síntese final

O estudo mostra que desempenho preditivo médio e consciência dos próprios limites são propriedades diferentes.

A distinção central é:

$$
\text{incerteza preditiva} = \text{variabilidade aleatória} + \text{desconhecimento epistêmico}
$$

A primeira exige modelagem da variabilidade do processo.

A segunda exige atenção à representatividade dos dados, à adequação do modelo e ao comportamento fora da distribuição de treinamento.

Uma probabilidade de 80% não possui o mesmo significado em todos os contextos. Ela pode representar uma previsão bem sustentada por exemplos semelhantes ou uma extrapolação pouco informada.

A consequência prática é:

$$
\text{confiança adequada} = \text{calibração} + \text{sensibilidade ao desconhecido}
$$

Em estudo, análise de dados e trading, não basta perguntar:

> “Qual é a probabilidade prevista?”

Também é necessário perguntar:

> “Quão familiar é o regime em que essa probabilidade foi produzida?”

## Histórico atualizado

Sessão 27:

- Tópico: incerteza aleatória, incerteza epistêmica e limites de confiança em modelos preditivos
- Artigo: Blattmann, Lindenmeyer, Franke, Neumuth e Schneider, 2025
- Campo principal: fundamentos do conhecimento, estatística e decisão sob incerteza
- Conexões: aprendizado de máquina, epistemologia aplicada, sistemas complexos e gestão de risco
- Artigo em acesso aberto: PLOS Digital Health
