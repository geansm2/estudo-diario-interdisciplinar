---
sessao: 19
data: 2026-12-05
titulo: "Inferência contextual em ambientes parcialmente observáveis"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL, DOIs preservados no texto."
---

# Sessão de estudo 19

## Tema

Inferência contextual em ambientes parcialmente observáveis

Campo principal: comportamento e ambiente.

Conexões: decisão sob incerteza, aprendizagem por reforço, neurociência computacional e sistemas complexos.

## 1. Artigo para leitura

### Referência

Título: Contextual inference through flexible integration of environmental features and behavioural outcomes

Autores: Jessica Passlack e Andrew F. MacAskill

Periódico: PLOS Computational Biology, volume 22, número 3, artigo e1014093

Data de publicação: 20 de março de 2026

Texto integral: PLOS Computational Biology

DOI: 10.1371/journal.pcbi.1014093

O artigo é uma pesquisa original, revisada por pares, de acesso aberto sob licença Creative Commons. O texto integral, os dados e o código estão disponíveis publicamente. [PLOS]

### Problema de pesquisa

Em muitos ambientes, a informação necessária para escolher uma ação não está presente de forma completa no momento da decisão. O agente precisa inferir em qual contexto está operando.

O problema pode ser descrito assim:

- dois contextos podem apresentar sinais sensoriais semelhantes
- o mesmo comportamento pode produzir resultados diferentes em contextos diferentes
- o sinal relevante pode aparecer antes da decisão e deixar de estar disponível depois
- ruído e distrações podem ocultar o indicador contextual

A pergunta central do estudo é como combinar informações ambientais e resultados comportamentais para identificar contextos ocultos e orientar comportamentos flexíveis.

### Método

Os autores construíram modelos computacionais de aprendizagem por reforço em tarefas com contexto parcialmente observável.

O ambiente principal foi um labirinto em formato de T. Um sinal indicava qual braço do labirinto continha recompensa. O sinal aparecia antes do ponto decisório. O agente precisava conservar e utilizar essa informação posteriormente.

Foram comparadas três estratégias:

- inferência baseada em características ambientais
- inferência baseada em resultados comportamentais
- inferência conjunta, combinando as duas fontes

Os autores também reduziram progressivamente a relação sinal-ruído contextual, aumentando:

- a distância entre o sinal e a escolha
- a quantidade de sinais necessários
- o número de estímulos distratores

Depois, testaram os modelos em tarefas comportamentais utilizadas na neurociência computacional. [PLOS]

### Resultados principais

Os modelos baseados apenas em características ambientais aprenderam representações contextuais detalhadas e conseguiram antecipar mudanças antes que elas produzissem um novo resultado. Porém, apresentaram dificuldade para diferenciar contextos ambíguos durante a aprendizagem.

Os modelos baseados apenas em resultados comportamentais identificaram mudanças de contexto com maior estabilidade durante o aprendizado. Porém, dependiam de resultados já observados e tinham menor capacidade de antecipar mudanças antes da ocorrência da consequência.

O modelo conjunto combinou as duas vantagens:

- usou características ambientais para antecipar o contexto
- usou resultados comportamentais para estabilizar a identificação contextual durante a aprendizagem
- manteve desempenho melhor quando os sinais eram fracos, incompletos ou ruidosos

O modelo também reproduziu padrões comportamentais e padrões de atividade dependentes do contexto compatíveis com fenômenos observados em estudos sobre a interação entre hipocampo e córtex pré-frontal. [PLOS]

### Argumento central

O estudo propõe que a flexibilidade comportamental depende de duas operações distintas:

- inferir o contexto a partir das características presentes no ambiente
- inferir o contexto a partir das consequências recentes das ações

Essas operações têm funções diferentes. A primeira é mais preditiva. A segunda é mais corretiva.

A combinação produz uma forma de inferência híbrida. O agente consegue agir com base em sinais antecipatórios, mas também consegue corrigir a interpretação quando os resultados contradizem a previsão.

### Limitações

O estudo utiliza agentes computacionais. Os resultados não demonstram que o cérebro humano ou animal implemente exatamente os mesmos algoritmos.

A associação entre os modelos e o hipocampo ou o córtex pré-frontal é funcional e teórica. Ela não equivale a uma identificação causal de processos neurais.

As tarefas são simplificadas em relação aos ambientes naturais. O modelo enfrenta um número limitado de contextos, estados, ações e recompensas.

O artigo mostra que a integração de sinais melhora o desempenho em tarefas específicas. Isso não prova que a mesma arquitetura seja ótima em qualquer problema de decisão.

O trabalho não compara diretamente o modelo com participantes humanos em um experimento comportamental equivalente.

### Classificação epistemológica

Evidência empírica computacional: sob determinadas tarefas e parâmetros, o modelo conjunto obteve melhor desempenho em ambientes com sinais contextuais fracos ou incompletos.

Hipótese: a interação entre inferência baseada em características e inferência baseada em resultados pode contribuir para a flexibilidade comportamental.

Modelo: um agente em processo de decisão parcialmente observável que mantém uma estimativa sobre o contexto oculto e atualiza essa estimativa a partir de observações e consequências.

Interpretação neurocientífica: os processos computacionais podem ter relação funcional com a divisão de trabalho entre hipocampo e córtex pré-frontal.

Interpretação filosófica: agir racionalmente em ambientes incertos exige distinguir a situação atual das regras que funcionaram no passado.

## 2. Aula: estados ocultos, inferência contextual e decisão

### Objetivo de aprendizagem

Ao final da sessão, você deverá ser capaz de:

- definir observabilidade parcial
- distinguir estado observável de contexto oculto
- representar uma decisão contextual com um modelo probabilístico
- explicar por que resultados passados podem corrigir uma inferência contextual
- aplicar o conceito a aprendizagem, análise de dados e trading

## 3. Pré-requisitos

São necessários:

- probabilidade condicional
- regra de Bayes
- variável aleatória
- noção básica de processo de Markov
- valor esperado
- aprendizagem por reforço em nível introdutório

Não é necessário conhecer neurociência avançada para compreender a aula.

## 4. Definições fundamentais

### 4.1 Estado

Um estado é a configuração relevante do ambiente em determinado instante.

Exemplo:

- posição atual em um labirinto
- preço atual de um ativo
- saldo de uma conta
- estágio de uma tarefa

### 4.2 Observação

Uma observação é o sinal que o agente consegue medir.

Exemplo:

- uma cor
- um som
- um padrão de preço
- um resultado de acerto ou erro
- uma notícia

### 4.3 Contexto oculto

Um contexto oculto é uma variável que influencia as transições e recompensas, mas não é observada diretamente.

Considere dois contextos:

$$
Z \in \{A, B\}
$$

No contexto $A$, comprar produz recompensa esperada positiva.

No contexto $B$, vender produz recompensa esperada positiva.

O agente observa o estado atual, mas não observa diretamente $Z$.

### 4.4 Observabilidade parcial

Um ambiente tem observabilidade parcial quando diferentes estados ocultos podem gerar observações semelhantes.

O agente não sabe exatamente em qual contexto está. Ele mantém uma distribuição de probabilidade:

$$
P(Z_t \mid O_{1:t}, A_{1:t-1}, R_{1:t-1})
$$

onde:

- $Z_t$ é o contexto oculto no instante $t$
- $O_{1:t}$ são as observações até $t$
- $A_{1:t-1}$ são as ações anteriores
- $R_{1:t-1}$ são as recompensas anteriores

Essa distribuição é chamada de crença ou estado de crença.

## 5. O modelo matemático básico

### 5.1 Atualização por Bayes

Suponha que o agente receba uma nova observação $O_t$.

A crença sobre o contexto é atualizada por:

$$
P(Z_t \mid O_t) = \frac{P(O_t \mid Z_t)P(Z_t)}{P(O_t)}
$$

A interpretação é direta:

- $P(Z_t)$ é a crença anterior
- $P(O_t \mid Z_t)$ é a compatibilidade da observação com cada contexto
- $P(Z_t \mid O_t)$ é a crença posterior

### 5.2 Atualização por consequência

Agora suponha que o agente execute uma ação $A_t$ e observe uma recompensa $R_t$.

A consequência também informa o contexto:

$$
P(Z_t \mid O_{1:t}, A_t, R_t) \propto P(R_t \mid Z_t, A_t) P(Z_t \mid O_{1:t})
$$

Se uma compra produz resultado positivo com alta frequência no contexto $A$, mas baixa frequência no contexto $B$, uma compra lucrativa aumenta a probabilidade posterior de que o contexto atual seja $A$.

O agente não observa o contexto diretamente. Ele infere o contexto a partir da compatibilidade entre observações, ações e resultados.

## 6. Exemplo numérico

Considere dois contextos:

$$
Z \in \{A, B\}
$$

Probabilidade inicial:

$$
P(A) = 0,5
$$
$$
P(B) = 0,5
$$

Uma observação $O$ aparece.

Suponha:

$$
P(O \mid A) = 0,8
$$
$$
P(O \mid B) = 0,2
$$

Então:

$$
P(A \mid O) = \frac{0,8 \cdot 0,5}{0,8 \cdot 0,5 + 0,2 \cdot 0,5}
$$
$$
P(A \mid O) = \frac{0,4}{0,5} = 0,8
$$

Após observar $O$, o agente atribui 80% de probabilidade ao contexto $A$.

Agora o agente escolhe uma ação $a$ e recebe recompensa positiva $R^+$.

Suponha:

$$
P(R^+ \mid A, a) = 0,9
$$
$$
P(R^+ \mid B, a) = 0,3
$$

A nova crença é:

$$
P(A \mid O, R^+, a) = \frac{0,9 \cdot 0,8}{0,9 \cdot 0,8 + 0,3 \cdot 0,2}
$$
$$
P(A \mid O, R^+, a) = \frac{0,72}{0,78} \approx 0,923
$$

A recompensa positiva aumentou a probabilidade estimada de que o agente esteja no contexto $A$ de 80% para aproximadamente 92,3%.

## 7. Inferência baseada em características

A inferência baseada em características usa sinais ambientais para prever o contexto.

Exemplos:

- uma determinada faixa de volatilidade
- presença de uma notícia
- mudança na inclinação de uma média
- uma combinação de volume e localização
- uma característica visual em um labirinto

Vantagem principal:

- pode antecipar mudanças antes que o resultado apareça

Limitação principal:

- sinais podem ser ambíguos, instáveis ou ruidosos

Se um mesmo sinal ocorre em dois contextos diferentes, sua capacidade discriminativa diminui.

## 8. Inferência baseada em resultados

A inferência baseada em resultados utiliza as consequências das ações.

Exemplos:

- uma ação que costumava funcionar deixou de funcionar
- uma previsão foi seguida por erro
- uma política de decisão começou a gerar perdas
- uma intervenção produziu efeito diferente do esperado

Vantagem principal:

- corrige rapidamente interpretações que produzem resultados incompatíveis

Limitação principal:

- é reativa
- precisa esperar a consequência
- pode confundir ruído aleatório com mudança real de contexto

## 9. Por que a combinação é superior em ambientes incertos

Considere um ambiente em que:

- os sinais ambientais são fracos
- o resultado das ações é ruidoso
- os contextos mudam lentamente
- o agente precisa decidir antes de receber feedback

O sistema baseado apenas em sinais pode perseverar em uma interpretação errada.

O sistema baseado apenas em resultados pode reagir tarde.

A combinação permite:

- antecipar o contexto com base em características
- verificar a hipótese com base em resultados
- reduzir a confiança quando a consequência contradiz a previsão
- transferir a informação corretiva para a interpretação de sinais futuros

Esse processo é análogo a um ciclo de inferência e controle:

$$
\text{observação} \rightarrow \text{hipótese contextual} \rightarrow \text{ação} \rightarrow \text{resultado} \rightarrow \text{atualização}
$$

## 10. Relação com aprendizagem por reforço

Em aprendizagem por reforço, o agente escolhe ações com base em valores esperados.

Para um contexto conhecido $z$, o valor de uma ação pode ser representado por:

$$
Q(s, a \mid z)
$$

Quando o contexto é incerto, o agente pode calcular um valor ponderado:

$$
Q(s, a) = \sum_z P(z \mid h_t) Q(s, a \mid z)
$$

onde $h_t$ representa o histórico de observações, ações e recompensas.

A ação escolhida pode ser:

$$
a_t = \arg\max_a Q(s_t, a)
$$

O ponto central é que o valor da ação depende da crença sobre o contexto.

A mesma ação pode ser racional em um contexto e irracional em outro.

## 11. Aplicação ao trading

Em mercados financeiros, muitos padrões são condicionais.

Um rompimento pode funcionar de forma diferente em:

- tendência direcional
- equilíbrio lateral
- abertura com alta volatilidade
- período de baixa liquidez
- proximidade de evento macroeconômico

O preço observado é apenas parte do estado. O contexto de mercado é uma variável latente.

Uma representação simplificada seria:

$$
Z_t \in \{\text{tendência de alta}, \text{tendência de baixa}, \text{equilíbrio}, \text{transição}\}
$$

As observações podem incluir:

- retorno
- amplitude
- volume
- inclinação de médias
- distância da VWAP
- estrutura de máximas e mínimas
- comportamento após rompimentos

O trader forma uma crença:

$$
P(Z_t \mid \text{observações recentes})
$$

Depois executa uma operação e observa o resultado.

O resultado não prova sozinho uma mudança de contexto. Uma perda pode ocorrer por variância normal. A atualização deve considerar:

- tamanho da amostra
- qualidade da execução
- distância até a invalidação
- dispersão dos resultados
- mudanças simultâneas em volatilidade e liquidez
- estabilidade do padrão em períodos anteriores

O erro comum é atualizar demais depois de uma única operação.

Uma formulação mais adequada é:

$$
P(Z_t \mid D_t)
$$

onde $D_t$ inclui um conjunto de observações e resultados, não apenas o último trade.

## 12. Exemplo aplicado ao estudo

Um estudante pode operar em dois contextos ocultos de aprendizagem:

$$
Z \in \{\text{compreensão conceitual}, \text{familiaridade superficial}\}
$$

As observações iniciais podem incluir:

- sensação de reconhecimento
- rapidez de leitura
- facilidade para repetir definições

Esses sinais podem ser enganosos.

O resultado de uma tarefa de transferência, como aplicar o conceito em um problema novo, pode fornecer informação mais discriminativa.

O estudante pode manter a hipótese de que compreendeu o conceito, mas atualizar essa crença após falhar em uma aplicação inédita.

Nesse caso:

- familiaridade é um sinal ambiental fraco
- desempenho em transferência é uma consequência mais informativa
- a combinação reduz a ilusão de domínio

## 13. Limites do modelo

### O contexto pode não ser discreto

O ambiente pode apresentar uma variável contínua, como grau de tendência ou nível de volatilidade.

Nesse caso, representar o contexto como apenas “alta” ou “baixa” pode ser uma simplificação inadequada.

### Os contextos podem mudar gradualmente

Modelos com mudanças abruptas podem falhar quando o processo sofre deriva lenta.

### As recompensas podem ser ambíguas

Uma consequência positiva pode ocorrer por acaso e não indicar que a hipótese contextual estava correta.

### O agente pode usar um modelo incorreto

A inferência pode ser bem calibrada em relação ao modelo e ainda assim errada em relação ao ambiente real.

### O histórico pode ser insuficiente

Quando o contexto depende de eventos antigos, uma janela curta de observação pode perder informação relevante.

### Aprendizagem e inferência podem interferir entre si

O agente pode aprender novas regras enquanto ainda tenta identificar o contexto. Isso gera um problema de não estacionariedade.

## 14. Erros comuns

### Confundir contexto com estado

O estado descreve a configuração atual observável. O contexto descreve a regra ou distribuição que governa os resultados.

### Tratar um resultado como prova conclusiva

Uma recompensa ou perda isolada é evidência, mas não prova suficiente de mudança contextual.

### Ignorar a dependência temporal

Observações consecutivas podem não ser independentes. A mesma informação pode ser repetida várias vezes.

### Usar sinais sem testar poder discriminativo

Um indicador pode parecer associado a um contexto, mas também ocorrer com frequência no contexto oposto.

### Atualizar sem considerar a taxa-base

Uma observação rara pode parecer muito informativa. A interpretação correta exige comparar verossimilhança e probabilidade prévia.

### Mudar de estratégia a cada erro

Isso pode transformar ruído em instabilidade operacional.

## 15. Diferenciação entre evidência, hipótese, modelo e interpretação

### Evidência

É o resultado observado na tarefa simulada. Por exemplo, o modelo conjunto apresentou desempenho mais estável com sinais contextuais fracos.

### Hipótese

É a proposição testável de que a integração entre características e resultados melhora a inferência contextual.

### Modelo

É a estrutura matemática e computacional que representa estados, observações, ações, recompensas e transições.

### Interpretação filosófica

É a conclusão conceitual de que decisões racionais dependem da identificação da regra contextual que organiza os resultados.

A interpretação pode ser plausível e útil sem ser diretamente medida pelo experimento.

## 16. Perguntas de revisão

### 1. Por que uma recompensa pode alterar a crença sobre o contexto?

Porque a probabilidade de observar aquela recompensa pode ser diferente entre os contextos.

Se:

$$
P(R^+ \mid A, a) > P(R^+ \mid B, a)
$$

então uma recompensa positiva após a ação $a$ aumenta a probabilidade posterior de $A$, desde que as probabilidades anteriores sejam consideradas.

### 2. Qual é a diferença entre inferência baseada em características e inferência baseada em resultados?

A inferência baseada em características usa sinais do ambiente para antecipar o contexto.

A inferência baseada em resultados usa as consequências das ações para corrigir a interpretação do contexto.

A primeira tende a ser preditiva. A segunda tende a ser corretiva.

### 3. Por que o modelo conjunto pode ser mais flexível?

Porque combina antecipação e correção.

Ele pode usar sinais ambientais antes da consequência e, depois, verificar se os resultados são compatíveis com a hipótese contextual.

Isso reduz a dependência de uma única fonte de informação.

## 17. Exercício de aplicação

Considere dois contextos de mercado:

$$
Z_1 = \text{tendência}
$$
$$
Z_2 = \text{lateralização}
$$

Probabilidades iniciais:

$$
P(Z_1) = 0,6
$$
$$
P(Z_2) = 0,4
$$

Uma observação de rompimento com expansão de volume apresenta:

$$
P(O \mid Z_1) = 0,7
$$
$$
P(O \mid Z_2) = 0,3
$$

Calcule:

$$
P(Z_1 \mid O)
$$

A solução é:

$$
P(Z_1 \mid O) = \frac{0,7 \cdot 0,6}{0,7 \cdot 0,6 + 0,3 \cdot 0,4}
$$
$$
P(Z_1 \mid O) = \frac{0,42}{0,54} \approx 0,778
$$

Após a observação, a crença em tendência sobe de 60% para aproximadamente 77,8%.

Essa atualização não implica entrada automática. Ainda é necessário avaliar:

- ponto de invalidação
- retorno esperado
- custo da operação
- risco de falso rompimento
- disponibilidade de liquidez
- comportamento das próximas barras

A inferência contextual melhora a representação do problema. Ela não elimina a incerteza.

## 18. Síntese final

Ambientes complexos frequentemente escondem a variável que define qual regra de decisão é válida.

O agente precisa inferir o contexto a partir de sinais imperfeitos e consequências observadas.

A inferência baseada em características permite antecipação. A inferência baseada em resultados permite correção. O artigo estudado mostra, por meio de modelos computacionais, que a integração das duas estratégias pode produzir comportamento mais flexível em ambientes parcialmente observáveis. [PLOS]

A aplicação prática exige separar:

- observação
- hipótese contextual
- ação
- resultado
- atualização probabilística

Em estudo, trabalho analítico e trading, o mesmo padrão se repete:

$$
\text{o comportamento adequado depende do contexto}
$$

A dificuldade central não é apenas escolher uma ação. É inferir qual sistema de regras está ativo.

## Histórico atualizado

Sessão 19:

- Tópico: inferência contextual em ambientes parcialmente observáveis
- Artigo: Passlack e MacAskill, 2026
- Campo principal: comportamento e ambiente
- Conexões: aprendizagem por reforço, decisão sob incerteza, neurociência computacional e sistemas complexos
- Artigo em acesso aberto: PLOS Computational Biology
