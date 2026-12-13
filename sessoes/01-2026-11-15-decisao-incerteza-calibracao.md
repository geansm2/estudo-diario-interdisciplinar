---
sessao: 1
data: 2026-11-15
titulo: "Decisão sob incerteza: calibração probabilística e avaliação de previsões"
fonte: "ChatGPT — Agendar recomendações de livros"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL. A sessão não tem separador próprio de data/hora: foi entregue junto à confirmação de agendamento da rotina, iniciada em 15/11/2026 às 9h. Elementos interativos (cards e quiz) transcritos como texto."
---

Sessão de estudo 01
Decisão sob incerteza: calibração probabilística e avaliação de previsões
Estatística
Teoria da decisão
Pesquisa quantitativa

Objetivo de aprendizagem: compreender como avaliar previsões probabilísticas, distinguir confiança subjetiva de calibração estatística e medir a qualidade de um sistema de previsão.

O tema conecta estatística, epistemologia, teoria da decisão e análise quantitativa. Tem aplicação em previsões científicas, modelos de inteligência artificial, gestão de riscos e trading.

1. Artigo para leitura integral
Acesso aberto · 2026
Proper Scoring Rules for Estimation and Forecast Evaluation

Kartik Waghmare e Johanna Ziegel

Annual Review of Statistics and Its Application, volume 13, páginas 271–296. Publicação: março de 2026. Primeira publicação online: 13 de novembro de 2025.

openacessjournal.com

Artigo de revisão matemática e estatística, ETH Zürich.

Acessar artigo completo no Annual Reviews

Licença Creative Commons Attribution 4.0 (CC BY 4.0).

O que o artigo investiga

O artigo examina como avaliar previsões que apresentam uma distribuição de probabilidades, em vez de fornecer apenas um resultado pontual.

Considere dois modelos que estimam a probabilidade de determinado evento ocorrer. Um prevê 70%, enquanto outro prevê 55%. Se o evento ocorrer, qual modelo fez a melhor previsão?

Uma única observação não permite responder. É necessário avaliar o desempenho das previsões ao longo de uma sequência de observações.

Os autores apresentam os fundamentos matemáticos das regras de pontuação próprias (proper scoring rules), discutem diferentes famílias de métricas e suas aplicações em estatística e aprendizado de máquina.

Método e contribuição

Trata-se de uma revisão teórica. Os autores sistematizam propriedades matemáticas das regras de pontuação, incluindo:

Brier Score, para previsões de eventos categóricos.

Logarithmic Score, baseado na probabilidade atribuída ao resultado observado.

Continuous Ranked Probability Score (CRPS), para distribuições contínuas.

Kernel Scores, para avaliar distribuições probabilísticas, inclusive em dimensões maiores.

O artigo relaciona essas métricas a funções convexas, medidas de informação e divergências estatísticas.

Limitações

O trabalho não apresenta um experimento que demonstre a superioridade universal de uma métrica. A escolha da função de pontuação depende do tipo de previsão e da propriedade que se pretende avaliar.

A leitura permite avançar da avaliação intuitiva de previsões para uma avaliação matemática formal.

2. Aula: o que significa estar calibrado?
2.1. Definição

Calibração probabilística é a propriedade de um sistema de previsão segundo a qual, entre eventos aos quais ele atribui determinada probabilidade, a frequência observada do acontecimento corresponde aproximadamente à probabilidade prevista.

Imagine um meteorologista que prevê chuva com 80% de probabilidade em 100 ocasiões.

Se chover em aproximadamente 80 dessas ocasiões, suas previsões estarão calibradas nesse grupo.

Se chover em apenas 50 ocasiões, existe uma discrepância entre a probabilidade anunciada e a frequência observada.

A calibração não exige acertar cada previsão individualmente. Ela exige correspondência estatística entre probabilidades previstas e frequências observadas.

2.2. Formalização matemática

Considere:

$Y$: variável binária que representa o resultado.

$\hat{p}$: probabilidade prevista pelo modelo.

$Y=1$: evento ocorreu.

$Y=0$: evento não ocorreu.

A condição de calibração é:

$$
E[Y\mid\hat{p}]=\hat{p}
$$

Isso significa que, condicionado à probabilidade prevista, o valor esperado do resultado deve corresponder à própria previsão.

Por exemplo:

$$
E[Y\mid\hat{p}=0,70]=0,70
$$

Se um modelo produzir 1.000 previsões de 70%, espera-se que aproximadamente 700 eventos ocorram.

Essa igualdade é uma propriedade populacional. Em uma amostra finita, observamos frequências que apresentam variação aleatória.

2.3. Calibração não é a mesma coisa que capacidade preditiva

Aqui aparece uma distinção estatística relevante.

Imagine dois modelos.

| Característica | Modelo A | Modelo B |
|---|---|---|
| Probabilidade prevista | Sempre 50% | Entre 20% e 90% |
| Frequência observada | 50% | Próxima das probabilidades previstas |
| Calibração | Sim | Sim |
| Capacidade de diferenciar situações | Baixa | Potencialmente alta |

O Modelo A pode estar perfeitamente calibrado se o evento ocorrer em metade das ocasiões.

Entretanto, ele não consegue distinguir situações de maior e menor risco.

O Modelo B pode apresentar calibração semelhante e, ao mesmo tempo, identificar situações com probabilidades distintas.

Essa segunda propriedade está relacionada à resolução (resolution).

Uma previsão útil precisa ser avaliada considerando pelo menos três aspectos:

Calibração: as probabilidades correspondem às frequências?

Resolução: o modelo consegue distinguir situações com riscos diferentes?

Incerteza: qual é a frequência basal do evento na população analisada?

A distinção é relevante porque um modelo pode apresentar calibração sem oferecer vantagem preditiva.

3. Brier Score: como medir a qualidade de uma previsão

O Brier Score foi introduzido por Glenn W. Brier em 1950.

Ele mede o erro quadrático de uma previsão probabilística para um evento binário.

Sua expressão é:

$$
BS=\frac{1}{N}\sum_{i=1}^{N}(\hat{p}_i-y_i)^2
$$

Em que:

$N$ representa o número de previsões.

$\hat{p}_i$ representa a probabilidade prevista.

$y_i$ representa o resultado observado.

Quanto menor o resultado, melhor o desempenho.

Para eventos binários, o Brier Score varia de zero a um.

Exemplo numérico

Considere que um modelo prevê 70% de probabilidade de determinado evento.

Caso A: o evento acontece

$$
BS=(0,70-1)^2=0,09
$$

[Card interativo: “Erro quadrático — 0,09”.]

Caso B: o evento não acontece

$$
BS=(0,70-0)^2=0,49
$$

[Card interativo: “Erro quadrático — 0,49”.]

Uma previsão de 70% não significa que o evento obrigatoriamente acontecerá.

Se o evento não ocorrer, a previsão recebe uma penalidade maior do que receberia uma previsão de 30%.

A avaliação relevante é o resultado médio de muitas previsões, não o resultado de uma única observação.

3.1. Por que essa métrica incentiva previsões honestas?

Uma propriedade das regras de pontuação estritamente próprias é que a melhor pontuação esperada ocorre quando o indivíduo informa sua verdadeira probabilidade subjetiva, dadas as informações disponíveis.

Considere que a probabilidade real de um evento seja $q$, enquanto o indivíduo informa $p$.

A esperança do Brier Score é:

$$
E[(p-Y)^2]
$$

Como $Y$ segue uma distribuição de Bernoulli com parâmetro $q$:

$$
E[(p-Y)^2]=q(p-1)^2+(1-q)p^2
$$

Simplificando:

$$
E[(p-Y)^2]=(p-q)^2+q(1-q)
$$

O segundo termo não depende da previsão $p$.

O primeiro termo é minimizado quando:

$$
p=q
$$

Assim, se a pessoa deseja minimizar seu erro quadrático esperado, a melhor estratégia é informar a probabilidade que realmente atribui ao evento.

Essa propriedade matemática é chamada de estrita propriedade da regra de pontuação.

4. Aplicação à pesquisa quantitativa e ao trading

A distinção entre probabilidade, previsão e decisão tem consequências práticas na avaliação de sistemas operacionais.

Considere um sistema que identifica uma determinada configuração de mercado.

Antes da entrada, o pesquisador estima:

$$
P(\text{alvo antes do stop})=0,65
$$

Essa previsão deve ser registrada antes do resultado.

Após acumular 100 observações comparáveis, suponha que 64 tenham atingido o alvo antes do stop.

A comparação será:

| Variável | Resultado |
|---|---|
| Probabilidade média prevista | 65% |
| Frequência observada | 64% |
| Diferença | -1 ponto percentual |
| Observações | 100 |

O resultado sugere boa calibração nesse grupo, mas não comprova calibração universal. A amostra ainda apresenta incerteza estatística.

Uma pesquisa mais completa deveria separar as previsões por contexto, por exemplo:

Regime de tendência.

Regime lateral.

Volatilidade elevada.

Volatilidade reduzida.

Horário de negociação.

Distância em relação à VWAP.

Isso permite investigar se o modelo mantém sua calibração em diferentes condições de mercado.

Também é necessário avaliar as previsões fora da amostra utilizada para desenvolver o sistema.

4.1. Probabilidade não determina isoladamente a decisão

Imagine uma operação hipotética com os seguintes resultados:

| Resultado | Retorno |
|---|---|
| Alvo atingido | +2R |
| Stop atingido | -1R |
| Custos | -0,1R |

A expectativa matemática é:

$$
EV=p(2)-(1-p)(1)-0,1
$$

Simplificando:

$$
EV=3p-1,1
$$

Para uma expectativa positiva:

$$
3p-1,1>0
$$
$$
p>0,3667
$$

Nesse modelo simplificado, a probabilidade mínima para uma expectativa positiva é aproximadamente 36,67%.

Isso demonstra uma distinção entre duas perguntas:

Qual é a probabilidade de o evento ocorrer?

Dadas as probabilidades, os pagamentos e os custos, a decisão possui expectativa positiva?

A primeira pertence à previsão probabilística. A segunda pertence à teoria da decisão.

Uma estratégia pode apresentar baixa taxa de acerto e expectativa positiva. Também pode apresentar alta taxa de acerto e expectativa negativa.

Na prática, a distribuição dos ganhos e perdas, o slippage, os custos, as saídas parciais e as mudanças de regime precisam entrar na avaliação.

5. Limites e erros comuns

Erro 1: considerar uma sequência curta suficiente para provar calibração.

Uma amostra pequena pode apresentar frequências muito diferentes da probabilidade prevista por simples variação aleatória. É necessário estimar a incerteza das frequências observadas.

Erro 2: confundir taxa de acerto com qualidade probabilística.

Um modelo que prevê 90% e acerta 80% das vezes pode ter uma taxa de acerto elevada, mas estar sistematicamente superestimando as probabilidades.

Erro 3: avaliar apenas as operações executadas.

Se o pesquisador registra somente as operações que decidiu realizar, pode introduzir viés de seleção. É útil registrar também as previsões das configurações que não foram executadas.

Erro 4: confundir calibração com lucratividade.

Um sistema pode produzir probabilidades calibradas e ainda assim não oferecer vantagem econômica depois de custos e riscos.

Erro 5: ignorar mudanças na distribuição dos dados.

Um modelo calibrado em determinado período pode perder calibração quando o processo gerador dos dados muda. Isso é particularmente relevante em séries temporais financeiras.

6. Exercícios de revisão

[Quiz interativo embutido: “Verificação de aprendizagem — 0/3 respondidas”, com as três perguntas e alternativas abaixo e o botão “Corrigir respostas”.]

Questão 1. Um modelo prevê 80% de probabilidade em 200 eventos independentes. O evento ocorre 160 vezes. O que podemos concluir?
Alternativas:
- O modelo está necessariamente perfeito.
- A frequência observada é compatível com calibração nesse grupo, mas não prova calibração geral.
- O modelo tem resolução máxima.
- O modelo possui expectativa financeira positiva.

Questão 2. Por que um modelo que prevê sempre a frequência basal pode ser calibrado e ainda ter pouca utilidade preditiva?
Alternativas:
- Porque a calibração é incompatível com estatística.
- Porque não diferencia situações com probabilidades condicionais distintas.
- Porque o Brier Score não pode ser calculado.
- Porque previsões constantes são necessariamente enviesadas.

Questão 3. Uma operação tem ganho de +2R, perda de -1R e custo de 0,1R. Com probabilidade de ganho de 45%, qual é a expectativa?
Alternativas:
- +0,25R
- -0,25R
- +0,45R
- -0,10R

[Botão do quiz: “Corrigir respostas”.]

7. Síntese conceitual

A calibração responde se as probabilidades previstas correspondem às frequências observadas.

O Brier Score mede o erro quadrático das previsões probabilísticas.

A resolução mede a capacidade de distinguir situações com diferentes probabilidades.

A expectativa matemática relaciona probabilidades a pagamentos e custos.

Esses conceitos pertencem a etapas diferentes de um processo de decisão. Uma avaliação quantitativa precisa preservar essas distinções.

8. Registro acadêmico da sessão
Conteúdo abordado

| Campo | Decisão sob incerteza |
|---|---|
| Conceito | Calibração probabilística |
| Formalização | Esperança condicional e Brier Score |
| Artigo | Waghmare e Ziegel (2026) |
| Situação | Sessão 01 concluída |

A próxima etapa conceitual pode avançar para a relação entre probabilidade bayesiana, atualização de crenças e valor da informação. Isso permitirá compreender como uma previsão deve mudar quando novas evidências são observadas.
