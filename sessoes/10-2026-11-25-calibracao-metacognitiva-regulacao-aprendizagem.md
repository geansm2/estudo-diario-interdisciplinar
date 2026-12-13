---
sessao: 10
data: 2026-11-25
titulo: "Calibração metacognitiva e regulação da aprendizagem"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL."
---

Sessão de estudo 10: calibração metacognitiva e regulação da aprendizagem

Campo principal: funcionamento da mente
Conexões: psicologia cognitiva, metacognição, aprendizagem autorregulada e decisão sob incerteza
Nível: MBA ou pós-graduação

As sessões anteriores abordaram calibração probabilística em previsões externas, inferência causal, calibração de cauda e desconto temporal. Hoje o conceito é aplicado ao próprio processo cognitivo. A questão é: quão próxima está a percepção que uma pessoa tem do próprio conhecimento em relação ao seu desempenho observado?

1. Artigo para leitura

Título: Calibration Discrepancy Predicts Students’ Subsequent Metacognitive Strategy Use in Computer-based Learning Environments
Autores: HaeJin Lee e Nigel Bosch
Periódico: International Journal of Artificial Intelligence in Education
Ano: 2025
Publicação: 19 de outubro de 2025
Volume e páginas: volume 35, páginas 3746–3779
Acesso: texto integral aberto
Texto completo: Ler o artigo completo na Springer Nature
DOI: 10.1007/s40593-025-00514-5 [Springer]

Problema

Estudantes frequentemente avaliam de modo incorreto o quanto sabem. A superestimação pode reduzir a busca por feedback, a revisão e o uso de estratégias de estudo. A subestimação pode produzir estudo excessivo ou alocação ineficiente de tempo.

O artigo investiga se a discrepância entre desempenho percebido e desempenho real prediz o uso posterior de estratégias metacognitivas em um ambiente digital de aprendizagem.

Método

Participaram 210 estudantes universitários. Eles estudaram quatro tópicos de estatística em um ambiente computacional. O sistema registrou julgamentos de desempenho, resultados em testes e comportamentos de aprendizagem.

Os autores analisaram:

- discrepância entre desempenho estimado e desempenho observado
- julgamentos retrospectivos sobre o desempenho
- uso posterior de estratégias metacognitivas
- realização repetida de questionários
- mudanças nos julgamentos ao longo da sessão

Os comportamentos foram analisados com dados de rastreamento gerados pelo ambiente digital. [Springer]

Resultados

Estudantes que superestimaram seu desempenho no pré-teste utilizaram menos estratégias metacognitivas, sobretudo ações preparatórias antes dos questionários.

O julgamento retrospectivo do desempenho previu o uso de estratégias melhor do que o resultado real do pré-teste. Isso sugere que o comportamento de estudo é influenciado pelo que o estudante acredita saber, e não apenas pelo que efetivamente sabe.

A realização repetida de questionários esteve associada a mudanças mais conservadoras nos julgamentos metacognitivos. A exposição a testes pareceu revelar lacunas de conhecimento e reduzir a confiança inicial. [Springer]

Limitações

O estudo utilizou estudantes universitários dos Estados Unidos e quatro tópicos de estatística. A generalização para outras idades, disciplinas e culturas é limitada.

O desenho identifica relações preditivas, mas não prova que corrigir a calibração causará maior aprendizagem.

Os dados de rastreamento registram ações observáveis. Eles não capturam integralmente a intenção, a atenção ou a qualidade do raciocínio durante cada ação.

2. Aula: como medir a calibração metacognitiva

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- distinguir conhecimento, julgamento metacognitivo e desempenho
- formalizar a discrepância de calibração
- diferenciar precisão absoluta e precisão relativa
- explicar como a calibração influencia a alocação de estudo
- aplicar o conceito à aprendizagem de estatística, programação e trading

2.1 Pré-requisitos

São necessários:

- média e erro absoluto
- correlação
- probabilidade básica
- interpretação de uma variável observada e uma variável estimada

2.2 Definição de metacognição

Metacognição é o conjunto de processos pelos quais uma pessoa representa, monitora e regula a própria atividade cognitiva.

A metacognição contém pelo menos três componentes:

- conhecimento sobre tarefas, estratégias e limitações próprias
- monitoramento do desempenho ou da compreensão
- controle da atividade, como revisar, testar-se ou mudar de estratégia

Um julgamento metacognitivo é uma estimativa subjetiva sobre o próprio desempenho.

Exemplos:

- “Acredito que acertei 80% das questões.”
- “Consigo explicar este conceito.”
- “Não preciso revisar este capítulo.”
- “Esta configuração de mercado está clara para mim.”

O desempenho observado pode ser medido por um teste, uma tarefa ou um resultado operacional.

2.3 Variáveis fundamentais

Para cada tarefa $i$, defina:

$J_i$

como o julgamento metacognitivo, por exemplo, a nota esperada em uma prova.

Defina:

$P_i$

como o desempenho observado, por exemplo, a nota real.

A discrepância signed, ou discrepância com sinal, é:

$$
D_i=J_i-P_i
$$

A interpretação é:

- $D_i>0$: superestimação
- $D_i<0$: subestimação
- $D_i=0$: coincidência entre julgamento e desempenho

O erro absoluto é:

$$
AE_i=|J_i-P_i|
$$

O erro absoluto mede a magnitude do erro, sem indicar sua direção.

Em uma amostra com $n$ tarefas, a discrepância média é:

$$
\bar{D}=\frac{1}{n}\sum_{i=1}^{n}(J_i-P_i)
$$

A média do erro absoluto é:

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|J_i-P_i|
$$

2.4 Exemplo numérico

Considere cinco questões com os seguintes resultados:

| Questão | Desempenho observado $P_i$ | Desempenho estimado $J_i$ | Discrepância $D_i$ |
|---|---|---|---|
| 1 | 0,80 | 0,90 | 0,10 |
| 2 | 0,60 | 0,80 | 0,20 |
| 3 | 0,40 | 0,70 | 0,30 |
| 4 | 0,90 | 0,90 | 0,00 |
| 5 | 0,50 | 0,60 | 0,10 |

A discrepância média é:

$$
\bar{D}=\frac{0,10+0,20+0,30+0+0,10}{5}
$$
$$
\bar{D}=0,14
$$

O estudante superestimou seu desempenho, em média, em 14 pontos percentuais.

Como todas as discrepâncias são positivas ou nulas, a média signed e o erro absoluto médio são iguais:

$$
MAE=0,14
$$

Se algumas tarefas fossem subestimadas e outras superestimadas, a média signed poderia ser próxima de zero mesmo com erros grandes.

Exemplo:

$$
D_1=0,30,\ D_2=-0,30
$$

A média signed seria:

$$
\bar{D}=0
$$

Mas o erro absoluto médio seria:

$$
MAE=0,30
$$

O estudante não estaria calibrado em cada tarefa. Os erros apenas se cancelariam na média.

2.5 Precisão absoluta e precisão relativa

A precisão absoluta avalia a distância entre julgamento e desempenho.

Uma medida é:

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|J_i-P_i|
$$

A precisão relativa avalia se a pessoa consegue distinguir quais tarefas foram melhor ou pior executadas.

Uma medida comum é a correlação entre $J_i$ e $P_i$:

$$
r_{JP}=\operatorname{corr}(J_i,P_i)
$$

Uma pessoa pode ter:

- alta precisão relativa e baixa precisão absoluta
- baixa precisão relativa e baixa discrepância média
- alta precisão absoluta e baixa precisão relativa em tarefas homogêneas

Exemplo

Suponha:

$$
P=(0,40,\ 0,60,\ 0,80)
$$

e:

$$
J=(0,60,\ 0,80,\ 1,00)
$$

A pessoa superestima todas as respostas em 20 pontos percentuais. A precisão absoluta não é perfeita. Entretanto, ela ordena corretamente as tarefas. A precisão relativa é alta.

Agora considere:

$$
J=(0,80,\ 0,60,\ 0,40)
$$

A média dos julgamentos pode ser semelhante à média dos desempenhos, mas a ordenação está invertida. A calibração média pode parecer aceitável, mas o monitoramento é pouco útil para alocar esforço.

2.6 Como a calibração influencia a aprendizagem

Suponha que um estudante precise distribuir 10 horas entre três tópicos.

A regra racional seria alocar mais tempo ao tópico com:

$$
\text{lacuna esperada}=\text{desempenho necessário}-\text{desempenho estimado}
$$

Se o estudante superestima um tópico difícil, a lacuna percebida se reduz:

$$
\hat{G}=T-J
$$

em que:

- $T$ é o desempenho desejado
- $J$ é o desempenho estimado
- $\hat{G}$ é a lacuna percebida

Se o desempenho real for $P$, a lacuna real é:

$$
G=T-P
$$

A diferença entre lacuna real e lacuna percebida é:

$$
G-\hat{G}=(T-P)-(T-J)=J-P=D
$$

Logo, a discrepância de calibração altera diretamente o diagnóstico da necessidade de estudo.

Quando:

$$
D>0
$$

a lacuna percebida é menor do que a lacuna real.

Esse é o mecanismo pelo qual a superestimação pode reduzir a revisão.

2.7 Monitoramento e controle

A metacognição envolve dois processos relacionados:

Monitoramento

Estimar o próprio estado cognitivo.

$$
J_i=f(\text{evidências disponíveis, memória, fluência, feedback})
$$

Controle

Escolher uma ação com base no julgamento.

$$
A_i=g(J_i,\text{meta, custo, tempo})
$$

O monitoramento pode estar errado. O controle pode ser inadequado mesmo quando o monitoramento é correto.

Exemplo:

- o estudante reconhece que não domina regressão logística
- decide estudar apenas mais um tópico simples porque o custo subjetivo é menor

Nesse caso, o monitoramento pode estar adequado, mas o controle falha devido à preferência por esforço baixo.

A calibração é necessária para um controle eficiente, mas não é suficiente.

2.8 Aplicação à rotina de estudo

Um procedimento simples para obter dados próprios é:

- antes de estudar, estimar a nota que seria obtida em um teste
- responder questões sem consultar o material
- registrar o resultado observado
- calcular $D_i=J_i-P_i$
- revisar os itens com maior erro absoluto
- repetir o teste depois de um intervalo

O objetivo não é produzir uma autocrítica abstrata. É criar uma série temporal de julgamentos e resultados.

Uma tabela mínima seria:

| Data | Tema | Estimativa | Resultado | Discrepância | Ação |
|---|---|---|---|---|---|
| 25/11 | regressão logística | 80% | 55% | 25 p.p. | revisar derivação e interpretação |
| 26/11 | entropia condicional | 70% | 75% | -5 p.p. | manter revisão espaçada |
| 27/11 | inferência causal | 90% | 60% | 30 p.p. | resolver exercícios de DAG |

O valor do procedimento está na repetição. Um registro isolado não permite estimar uma tendência de calibração.

2.9 Aplicação ao trading

A calibração metacognitiva também se aplica ao julgamento de contexto de mercado.

Considere a pergunta:

Qual é a probabilidade de o preço atingir o alvo antes do stop?

Antes da operação, registre:

$$
J_i=P(\text{alvo antes do stop})
$$

Depois, registre:

$$
P_i=\begin{cases}1, & \text{se o alvo ocorreu antes do stop}\\0, & \text{caso contrário}\end{cases}
$$

A discrepância em uma operação isolada é ruidosa. A análise deve ser feita por grupos de probabilidade prevista.

Por exemplo, para operações classificadas com probabilidade próxima de 70%, verifique:

$$
\hat{p}_{70}=\frac{\text{número de alvos atingidos}}{\text{número de operações do grupo}}
$$

Se o grupo contém 100 operações e 52 atingem o alvo:

$$
\hat{p}_{70}=0,52
$$

O sistema de julgamento superestimou a probabilidade em aproximadamente 18 pontos percentuais.

A avaliação precisa separar:

- qualidade do julgamento probabilístico
- qualidade da execução
- expectativa financeira
- custos
- seleção das operações

Um resultado financeiro negativo não prova, por si só, que a avaliação probabilística estava errada. Uma previsão calibrada pode produzir perda em uma amostra curta.

2.10 Limites da mensuração

A calibração depende da medida usada para desempenho.

Um teste de múltipla escolha pode medir reconhecimento, mas não necessariamente transferência ou capacidade de explicar.

Uma nota final pode esconder diferenças entre subtemas.

Um registro de “entendi” é uma medida subjetiva, não um teste externo.

A qualidade da medida $P_i$ limita a interpretação de $D_i$. Se o desempenho observado for ruidoso ou pouco relacionado ao objetivo real, a discrepância pode refletir erro de mensuração.

Também existe o problema da especificidade. Uma pessoa pode estar calibrada em estatística descritiva e descalibrada em inferência causal. A calibração deve ser avaliada por domínio e por tipo de tarefa.

2.11 Erros comuns

Confundir confiança com calibração

Confiança é o nível subjetivo de certeza. Calibração é a correspondência entre confiança e desempenho observado.

Uma pessoa pode ter confiança alta e ser calibrada se acertar aproximadamente na frequência correspondente.

Usar apenas a média dos erros

Erros positivos e negativos podem se cancelar. É necessário observar a direção e a magnitude.

Tratar o resultado de uma tarefa como diagnóstico definitivo

Um único teste possui erro amostral e pode refletir fadiga, distração ou dificuldade específica.

Estudar apenas o que parece difícil

A sensação de dificuldade pode ser afetada por fluência, familiaridade e complexidade superficial. Testes de recuperação fornecem evidência melhor do que a sensação subjetiva isolada.

Considerar feedback suficiente

O feedback mostra o resultado. Ele não determina automaticamente uma mudança de estratégia. O estudante precisa interpretar o erro e decidir qual ação tomar.

2.12 Evidência, hipótese, modelo e interpretação

Evidência empírica: estudantes que superestimaram o desempenho utilizaram menos estratégias metacognitivas no estudo citado.

Hipótese: a discrepância de calibração influencia a decisão de revisar, testar-se ou buscar ajuda.

Modelo: a relação formal entre julgamento, desempenho e lacuna percebida:

$$
\hat{G}=T-J
$$

Interpretação filosófica: o problema da autoridade do sujeito sobre o próprio conhecimento. A pessoa tem acesso direto à sua experiência de estudar, mas não ao desempenho futuro sem algum procedimento externo de verificação.

A evidência não prova que toda superestimação produza menor aprendizagem. O modelo descreve um mecanismo possível. A interpretação filosófica trata do estatuto do autoconhecimento e não é uma conclusão experimental direta.

2.13 Perguntas de revisão

1. Qual é a diferença entre discrepância signed e erro absoluto?

A discrepância signed preserva a direção do erro:

$$
D_i=J_i-P_i
$$

O erro absoluto ignora a direção:

$$
AE_i=|J_i-P_i|
$$

A primeira identifica superestimação ou subestimação. A segunda mede o tamanho do erro.

2. Por que uma discrepância média igual a zero não prova boa calibração?

Porque erros positivos e negativos podem se cancelar. É necessário analisar o erro absoluto e a precisão relativa.

3. Por que a superestimação pode reduzir o estudo?

Porque a pessoa subestima a lacuna entre o desempenho atual e o desempenho desejado:

$$
\hat{G}=T-J
$$

Quando $J>P$, a lacuna percebida é menor do que a lacuna real. A pessoa pode interromper a revisão antes de atingir o nível necessário.

Síntese da sessão

A calibração metacognitiva mede a correspondência entre o que uma pessoa acredita saber e o que consegue demonstrar em uma tarefa.

O processo pode ser representado por:

$$
\text{julgamento}\rightarrow\text{alocação de estudo}\rightarrow\text{desempenho}
$$

Quando o julgamento está desalinhado, o controle da aprendizagem pode ser ineficiente. O diagnóstico exige separar discrepância média, erro absoluto e precisão relativa.

A aplicação prática é direta. Antes de estudar, formule uma previsão. Depois, faça um teste externo. Registre o erro. Use a série de resultados para ajustar a distribuição de tempo e estratégias.

Referência

Lee, H., & Bosch, N. (2025). Calibration Discrepancy Predicts Students’ Subsequent Metacognitive Strategy Use in Computer-based Learning Environments. International Journal of Artificial Intelligence in Education, 35, 3746–3779. Texto integral aberto. [Springer]
