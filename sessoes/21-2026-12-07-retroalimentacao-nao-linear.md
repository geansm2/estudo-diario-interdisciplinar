---
sessao: 21
data: 2026-12-07
titulo: "Retroalimentação não linear e estabilidade de decisões flexíveis"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada e desembrulhado do JSON bruto (skip_notification); fórmulas reconstruídas em LaTeX; links de citação sem URL, DOIs preservados no texto."
---

# Sessão de estudo 21

## Tema

Retroalimentação não linear e estabilidade de decisões flexíveis

Campo principal: aprofundamento científico, neurociência e sistemas complexos.

Conexões: cibernética, dinâmica de sistemas, redes neurais recorrentes e decisão sob incerteza.

## 1. Artigo para leitura

### Referência

Título: Nonlinear feedback modulation contributes to the optimization of flexible decision-making

Autores: Xuanyu Wu e Yang Zhou

Periódico: eLife, volume 13, artigo RP96402

Data da versão final: 30 de setembro de 2025

Texto integral em acesso aberto: eLife

Texto integral alternativo: PubMed Central

DOI: 10.7554/eLife.96402.3

O artigo é uma pesquisa original, com registro de revisão por pares e acesso aberto. Os autores disponibilizaram os dados eletrofisiológicos no Dryad e o código de treinamento e análise das redes neurais no GitHub. [elifesciences.org +1]

### Problema de pesquisa

Decisões perceptivas exigem pelo menos duas operações parcialmente distintas:

1. avaliar a informação sensorial
2. selecionar uma ação

O estudo investiga se a ação escolhida pode retroalimentar o processamento sensorial durante a própria decisão. A questão não é apenas se o cérebro transforma estímulo em resposta, mas se a resposta em formação altera a interpretação do estímulo.

### Método

Macacos rhesus realizaram uma tarefa de decisão visual flexível. Eles observaram estímulos de movimento e escolheram a direção de uma sacada ocular. A relação entre estímulo e resposta podia exigir flexibilidade, em vez de uma associação fixa e simples.

Os pesquisadores registraram a atividade neuronal no córtex parietal posterior, com atenção especial à área intraparietal lateral. Depois, compararam a atividade relacionada ao estímulo e à escolha comportamental.

Em paralelo, treinaram redes neurais recorrentes, ou RNNs, para realizar a mesma tarefa. As redes foram examinadas com e sem conexões de retroalimentação entre módulos associados à avaliação do movimento e à seleção do alvo.

Também foram realizados testes computacionais de ablação e embaralhamento de conexões para estimar a importância funcional da retroalimentação. [elifesciences.org +1]

### Resultados principais

A atividade no córtex parietal posterior relacionada à decisão sobre o estímulo visual foi modulada de forma não linear pela escolha de sacada subsequente.

A modulação não foi um simples aumento geral de atividade. Ela dependia da seletividade do neurônio. A atividade aumentava para direções preferidas e diminuía para direções não preferidas.

Nas RNNs, conexões de retroalimentação alinhadas às associações aprendidas entre estímulos e respostas aumentaram a consistência das decisões. Quando essas conexões foram removidas ou embaralhadas, o comportamento das redes tornou-se mais estocástico e o desempenho caiu, especialmente com estímulos não vistos durante o treinamento.

A análise da dinâmica das redes indicou que a retroalimentação fortaleceu bacias de atração associadas às decisões. Em termos funcionais, estados internos próximos de uma decisão correta tornaram-se mais estáveis e menos suscetíveis a perturbações. [elifesciences.org +1]

### Argumento central

A decisão não precisa ser representada como uma sequência linear:

$$
\text{estímulo} \rightarrow \text{decisão} \rightarrow \text{ação}
$$

O estudo sustenta uma arquitetura iterativa:

$$
\text{estímulo} \rightarrow \text{avaliação} \rightarrow \text{seleção de ação} \rightarrow \text{retroalimentação} \rightarrow \text{avaliação revisada}
$$

A retroalimentação pode aumentar a confiabilidade da decisão quando é específica para a relação entre estímulo e ação. Retroalimentação genérica ou mal alinhada não produz necessariamente o mesmo efeito.

### Limitações

A avaliação da eLife classificou a força da evidência como incompleta. Faltou mapear de forma explícita a atividade relacionada à sacada nos mesmos neurônios usados para sustentar algumas interpretações. Também permanece incerta a influência da configuração espacial entre estímulo e alvo. [elifesciences.org +1]

O experimento foi realizado em macacos e em uma tarefa visual específica. A generalização para comportamento humano complexo é uma hipótese, não um resultado direto.

As RNNs são modelos mecanísticos úteis, mas não são réplicas literais do cérebro. Redes diferentes podem produzir comportamento semelhante por mecanismos internos diferentes.

As ablações computacionais mostram dependência funcional das conexões removidas no modelo. Elas não demonstram que uma conexão anatômica específica exerça exatamente a mesma função no cérebro.

### Classificação epistemológica

Evidência empírica: atividade neuronal no córtex parietal posterior variou de acordo com a escolha subsequente, e a remoção de retroalimentação reduziu o desempenho das RNNs.

Hipótese: a seleção de ação retroalimenta a avaliação sensorial durante decisões flexíveis.

Modelo: uma rede recorrente modular com conexões seletivas e estados dinâmicos que formam bacias de atração.

Interpretação filosófica: decisões estáveis resultam de ciclos de correção e estabilização, não apenas de uma passagem única da percepção à ação.

## 2. Aula: retroalimentação, não linearidade e bacias de atração

### Objetivo de aprendizagem

Ao final da sessão, você deverá ser capaz de:

1. definir retroalimentação positiva, negativa e seletiva
2. explicar o que significa não linearidade em um sistema decisório
3. interpretar uma bacia de atração em um sistema dinâmico
4. relacionar estabilidade dinâmica com consistência de decisões
5. distinguir retroalimentação que reduz ruído de retroalimentação que amplifica erro

## 3. Pré-requisitos

São úteis:

- álgebra linear básica
- funções não lineares
- noção de sistema dinâmico
- probabilidade elementar
- redes neurais recorrentes em nível introdutório

A aula não exige conhecimento prévio de neurofisiologia de macacos.

## 4. O que é retroalimentação

Retroalimentação é a influência de uma saída ou estado posterior sobre o processamento que contribuiu para produzir essa saída ou estado.

Em um sistema discreto simples:

$$
x_{t+1}=f(x_t,u_t)
$$

onde:

- $x_t$ é o estado interno no instante $t$
- $u_t$ é a entrada
- $f$ é a regra de transição

Com retroalimentação, a ação ou a variável de decisão aparece novamente na dinâmica:

$$
x_{t+1}=f(x_t,u_t,y_t)
$$

onde $y_t$ pode representar uma escolha, um erro, uma previsão ou uma saída parcial.

Em sistemas biológicos, a retroalimentação permite que decisões em formação alterem a interpretação da informação recebida.

## 5. Retroalimentação positiva e negativa

### Retroalimentação positiva

A retroalimentação positiva aumenta uma tendência já presente.

Um modelo escalar simples é:

$$
x_{t+1}=ax_t
$$

Se $a>1$, pequenas diferenças iniciais crescem.

Isso pode produzir amplificação rápida, mas também instabilidade.

### Retroalimentação negativa

A retroalimentação negativa reduz desvios em relação a um estado de referência.

Um exemplo é:

$$
x_{t+1}=x_t-k(x_t-r)
$$

onde:

- $r$ é o estado de referência
- $k$ é a intensidade da correção

Para determinados valores de $k$, o sistema retorna ao estado de referência depois de uma perturbação.

### Retroalimentação seletiva

A retroalimentação seletiva depende da compatibilidade entre a saída e o padrão relevante.

Uma formulação simplificada é:

$$
x_{t+1}=f(x_t)+W_{fb}g(y_t)
$$

onde $W_{fb}$ não é uniforme. Alguns estados de saída reforçam certos componentes da representação e enfraquecem outros.

O artigo enfatiza esse ponto. A retroalimentação não age como um aumento geral de atividade. Ela depende da seletividade funcional do neurônio ou da unidade da rede. [elifesciences.org +1]

## 6. O que é não linearidade

Um sistema é linear quando satisfaz superposição:

$$
f(x_1+x_2)=f(x_1)+f(x_2)
$$

e homogeneidade:

$$
f(cx)=cf(x)
$$

Em um sistema não linear, essas propriedades falham.

Exemplo:

$$
f(x)=x^2
$$

Nesse caso:

$$
f(x_1+x_2)\neq f(x_1)+f(x_2)
$$

A não linearidade permite que uma pequena mudança na entrada produza efeito diferente dependendo do estado atual do sistema.

Em decisão perceptiva, isso significa que a mesma informação sensorial pode ser tratada de forma diferente dependendo da ação que está sendo selecionada.

## 7. Bacias de atração

Uma bacia de atração é o conjunto de estados iniciais que convergem para um mesmo estado estável ou padrão de atividade.

Considere um sistema dinâmico contínuo:

$$
\frac{dx}{dt}=F(x)
$$

Um ponto $x^*$ é um ponto fixo se:

$$
F(x^*)=0
$$

Se estados próximos de $x^*$ convergem para $x^*$, esse ponto é estável.

A bacia de atração de $x^*$ é o conjunto de condições iniciais que convergem para ele.

Em uma rede decisória, diferentes bacias podem representar escolhas distintas:

- bacia $A$: escolha da direção esquerda
- bacia $B$: escolha da direção direita

A retroalimentação seletiva pode ampliar a bacia associada à decisão correta e reduzir a probabilidade de que ruído empurre a dinâmica para a bacia errada.

## 8. Modelo simplificado de decisão binária

Considere uma variável de decisão $x_t$, com duas escolhas possíveis representadas pelo sinal de $x_t$:

- $x_t>0$: ação A
- $x_t<0$: ação B

Um sistema simples pode ser:

$$
x_{t+1}=\tanh(\alpha x_t+\beta s_t+\gamma a_t)
$$

onde:

- $s_t$ é a evidência sensorial
- $a_t$ é uma representação de ação em formação
- $\alpha$ controla recorrência interna
- $\beta$ controla entrada sensorial
- $\gamma$ controla retroalimentação da ação

Quando $\alpha$ e $\gamma$ assumem valores adequados, o sistema transforma uma evidência fraca em uma decisão estável.

Se $\gamma=0$, a decisão depende apenas da entrada sensorial e da recorrência interna.

Se $\gamma$ é seletivo, a ação em formação pode reforçar a interpretação compatível com ela.

Se $\gamma$ é excessivo ou mal alinhado, o sistema pode consolidar uma decisão errada.

## 9. Decisão como dinâmica e não como ponto instantâneo

Um modelo estático trata a escolha como função direta da entrada:

$$
a=g(s)
$$

Um modelo dinâmico trata a escolha como trajetória:

$$
x_0 \rightarrow x_1 \rightarrow x_2 \rightarrow \cdots \rightarrow x_T
$$

A decisão final depende de:

- evidência acumulada
- estado interno inicial
- recorrência
- ruído
- retroalimentação
- limiares de ação

Essa representação explica por que decisões com a mesma entrada externa podem divergir entre tentativas.

## 10. Conexão com cibernética

Na cibernética, um sistema mantém ou modifica seu comportamento por meio de ciclos de informação e controle.

Uma estrutura abstrata é:

$$
\text{estado atual} \rightarrow \text{medição} \rightarrow \text{comparação} \rightarrow \text{ação corretiva} \rightarrow \text{novo estado}
$$

A retroalimentação transforma o sistema em um processo iterativo.

Na decisão perceptiva, o “erro” pode ser a discrepância entre:

- evidência sensorial
- estado decisório atual
- ação escolhida
- expectativa de consequência

O cérebro não precisa esperar que toda a informação sensorial seja processada de modo independente antes de selecionar uma ação. A seleção em curso pode reorganizar o processamento posterior.

## 11. Aplicação a redes neurais artificiais

Uma RNN pode ser escrita como:

$$
h_t=\phi(W_hh_{t-1}+W_xx_t+b)
$$
$$
y_t=W_yh_t
$$

onde:

- $h_t$ é o estado oculto
- $x_t$ é a entrada
- $y_t$ é a saída
- $W_h$ representa conexões recorrentes
- $\phi$ é uma função não linear

Uma arquitetura modular com retroalimentação pode incluir:

$$
h_t^{(m)}=\phi(W_{mm}h_{t-1}^{(m)}+W_{tm}h_{t-1}^{(t)}+W_{xm}x_t)
$$
$$
h_t^{(t)}=\phi(W_{tt}h_{t-1}^{(t)}+W_{mt}h_{t-1}^{(m)})
$$

Os índices $m$ e $t$ podem representar módulos de movimento e alvo.

Se $W_{tm}$ é seletivo e compatível com a tarefa, a atividade do módulo sensorial pode ser modulada pela ação em formação.

A ablação de $W_{tm}$ testa se a retroalimentação é necessária para a performance do modelo.

## 12. Aplicação a estudo e aprendizagem

O mesmo princípio aparece na aprendizagem humana.

Uma leitura inicial produz uma hipótese de compreensão. A tentativa de explicar o conceito, resolver um problema ou aplicar a ideia em novo contexto fornece retroalimentação.

Se a tentativa de aplicação falha, a falha modifica a interpretação do conteúdo estudado.

O processo pode ser representado como:

$$
\text{leitura} \rightarrow \text{modelo mental} \rightarrow \text{aplicação} \rightarrow \text{erro} \rightarrow \text{revisão do modelo}
$$

A ação de tentar explicar não é apenas um teste final. Ela retroalimenta a representação do próprio conteúdo.

Por isso, estudo passivo e estudo com recuperação ativa não produzem o mesmo ciclo dinâmico.

## 13. Aplicação a análise de mercado

Em um ambiente de negociação, a interpretação do fluxo pode influenciar a própria atenção do operador.

Uma hipótese de rompimento pode aumentar o peso atribuído a certos sinais e reduzir o peso de sinais incompatíveis.

Isso pode ser útil quando a hipótese é baseada em evidência suficiente. Também pode gerar um ciclo de confirmação:

$$
\text{hipótese de alta} \rightarrow \text{atenção seletiva a sinais de alta} \rightarrow \text{reforço da hipótese} \rightarrow \text{menor detecção de sinais contrários}
$$

A retroalimentação cognitiva pode aumentar a consistência de uma decisão bem calibrada ou estabilizar uma decisão errada.

A questão não é eliminar a retroalimentação. É tornar explícitas as regras que definem quando ela deve reforçar uma hipótese e quando deve reduzi-la.

Uma estrutura operacional é:

1. registrar a hipótese antes da entrada
2. registrar quais evidências poderiam invalidá-la
3. definir a intensidade máxima da atualização após uma nova observação
4. separar erro de execução de erro de modelo
5. revisar a série de decisões, não apenas o último resultado

## 14. Limites e erros comuns

### Confundir estabilidade com correção

Uma decisão pode ser estável e estar errada. Uma bacia de atração forte pode consolidar um modelo inadequado.

### Assumir que toda retroalimentação melhora a decisão

Retroalimentação depende do sinal, do atraso, da intensidade e da seletividade.

### Ignorar a possibilidade de amplificação de erro

Uma hipótese inicial fraca pode ser reforçada por processamento seletivo e se tornar resistente a evidências contrárias.

### Confundir atividade neural com função causal

Uma correlação entre atividade e escolha não demonstra que a região iniciou ou controlou a escolha.

### Transferir diretamente resultados de RNNs para o cérebro

Uma rede artificial pode reproduzir padrões de comportamento sem reproduzir a arquitetura biológica real.

### Tratar não linearidade como aleatoriedade

Sistemas não lineares podem ser determinísticos e ainda assim apresentar resultados sensíveis ao estado inicial e às perturbações.

### Usar um único resultado para inferir a dinâmica inteira

A dinâmica precisa ser estudada ao longo de várias tentativas, condições e níveis de dificuldade.

## 15. Diferenciação epistemológica

Evidência empírica: atividade neuronal dependente da escolha e redução do desempenho de redes após remoção de conexões de retroalimentação.

Hipótese: a ação em formação modula a avaliação sensorial por conexões seletivas.

Modelo: sistemas dinâmicos recorrentes com bacias de atração e conexões entre módulos.

Interpretação filosófica: percepção e ação formam um ciclo de constituição mútua, em vez de dois estágios completamente independentes.

## 16. Perguntas de revisão

### 1. O que diferencia uma bacia de atração de um simples estado de decisão?

Um estado de decisão é uma configuração ou saída específica. Uma bacia de atração inclui o conjunto de estados iniciais que convergem para essa configuração.

A bacia descreve a estabilidade e a região de convergência, não apenas o resultado final.

### 2. Por que a retroalimentação seletiva pode aumentar a confiabilidade?

Porque ela reforça componentes compatíveis com a associação relevante entre estímulo e ação, em vez de elevar igualmente todos os sinais.

Esse reforço pode ampliar a região dinâmica que converge para a escolha correta.

### 3. Uma decisão mais estável é necessariamente melhor?

Não. Estabilidade é uma propriedade dinâmica. Correção é uma relação entre a decisão e o critério externo usado para avaliá-la.

Um sistema pode estabilizar uma escolha errada quando a retroalimentação está mal especificada ou quando a evidência inicial é interpretada de forma inadequada.

## 17. Exercício de aplicação

Considere o sistema:

$$
x_{t+1}=\tanh(1{,}2x_t+0{,}4s_t+0{,}6a_t)
$$

Suponha que:

- $x_t$ represente o estado decisório
- $s_t$ represente evidência sensorial
- $a_t$ represente a ação em formação

Perguntas:

1. O termo $1,2x_t$ representa o quê?
2. O que ocorre se $a_t$ for alinhado com a interpretação correta?
3. O que pode ocorrer se $a_t$ for baseado em uma hipótese errada?

### Respostas comentadas

1. O termo $1,2x_t$ representa recorrência interna. Como o coeficiente é maior que 1 antes da não linearidade, ele tende a amplificar o estado anterior. A função $\tanh$ limita a saída.

2. Se $a_t$ reforça a interpretação correta, a trajetória de $x_t$ pode convergir mais rapidamente para uma região decisória estável.

3. Se $a_t$ reforça uma hipótese errada, a mesma dinâmica pode estabilizar uma resposta incorreta e dificultar a correção posterior.

## 18. Síntese final

O artigo estudado mostra que decisões flexíveis podem envolver um ciclo entre avaliação sensorial e seleção de ação. A ação em formação pode retroalimentar o processamento sensorial de modo não linear e específico para a tarefa.

Nas RNNs, essa retroalimentação fortaleceu bacias de atração associadas às escolhas e aumentou a consistência das decisões. A evidência neurofisiológica é relevante, mas a própria avaliação do artigo classifica a força da evidência como incompleta. [elifesciences.org +1]

A lição geral para sistemas complexos é:

$$
\text{estabilidade de decisão} \neq \text{correção de decisão}
$$

A estabilidade depende da dinâmica. A correção depende da relação entre o estado estabilizado e o ambiente.

Em sistemas biológicos, redes artificiais, estudo e análise de mercado, a retroalimentação pode reduzir ruído ou amplificar erro. O efeito depende da estrutura das conexões, do atraso, da intensidade e da qualidade da hipótese que está sendo reforçada.

## Histórico atualizado

Sessão 21:

- Tópico: retroalimentação não linear, bacias de atração e decisões flexíveis
- Artigo: Wu e Zhou, 2025
- Campo principal: neurociência e sistemas complexos
- Conexões: cibernética, redes neurais recorrentes, dinâmica de sistemas e decisão sob incerteza
- Artigo em acesso aberto: eLife, com dados no Dryad e código disponibilizado pelos autores
