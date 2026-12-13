---
sessao: 16
data: 2026-12-02
titulo: "O valor da informação em sistemas de feedback"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL."
---

Sessão de estudo 16: o valor da informação em sistemas de feedback

Campo principal: sistemas complexos
Conexões: teoria da informação, cibernética, dinâmica de sistemas e teoria da decisão
Nível: MBA ou pós-graduação

As sessões anteriores abordaram epistemologia social, inferência causal, decisão sequencial, processamento preditivo, calibração, risco de cauda, redes e aprendizagem. Hoje o foco é a diferença entre quantidade de informação e valor da informação para um sistema adaptativo.

1. Artigo para leitura

Título: The value of information in multi-scale feedback systems

Autores: Louisa Jane Di Felice, Ada Diaconescu, Payam Zahadat e Patricia Mellodge.

Periódico: Frontiers in Complex Systems, seção Complex Systems Theory.

Data de publicação: 29 de agosto de 2025.

Tipo: artigo de pesquisa original, revisado por pares.

Acesso: texto integral aberto.

Texto completo: Ler o artigo na Frontiers [Frontiers]

Problema abordado

Sistemas adaptativos complexos dependem de fluxos de informação entre agentes, níveis de organização e escalas temporais. A entropia de Shannon mede a quantidade estatística de informação em uma fonte, mas não informa se essa informação altera o conhecimento ou melhora a ação de um agente específico.

O artigo pergunta como medir o valor de uma informação em sistemas que possuem:

- múltiplos agentes
- diferentes escalas de organização
- ciclos de feedback
- objetivos adaptativos
- informação que circula entre níveis locais e globais

Método

Os autores propõem uma arquitetura chamada sistemas de feedback multiescala. Nessa arquitetura, informações locais são agregadas em uma representação de escala superior. Essa representação retorna aos agentes locais como informação de controle.

O artigo distingue três categorias:

- informação sintática, relacionada à quantidade e à estrutura estatística da mensagem
- informação semântica, relacionada à mudança no conhecimento ou no modelo interno do agente
- informação pragmática, relacionada à mudança nas ações e na adaptação do sistema

Os autores apresentam diretrizes formais para estimar essas medidas e aplicam o quadro a quatro casos:

- modelo de robôs coletivos
- decisão coletiva
- distribuição de tarefas
- osciladores hierárquicos

O valor da informação é calculado comparando o desempenho ou o estado do sistema com e sem determinado fluxo informacional. [Frontiers]

Principais argumentos

A quantidade de informação não é igual à utilidade da informação.

Uma mensagem pode ter alta entropia e pouca utilidade para uma decisão. Outra mensagem pode conter poucos bits e alterar de modo significativo a ação do sistema.

O artigo define o valor da informação em relação a:

- um agente
- um objetivo
- um estado de conhecimento
- uma ação possível
- um intervalo temporal
- uma arquitetura de feedback

A informação semântica mede a alteração no conhecimento. A informação pragmática mede a alteração na ação. Uma mensagem pode mudar o conhecimento sem mudar a ação, ou mudar a ação sem produzir uma representação mais verdadeira do ambiente. [Frontiers]

Limitações

As medidas semânticas e pragmáticas dependem do objetivo escolhido e do modelo usado para representar conhecimento, ação e desempenho.

O valor da informação é contextual. Não existe um número universal que represente o valor de uma mensagem independentemente do agente e da tarefa.

Os estudos de caso mostram como calcular as medidas em sistemas específicos. Eles não demonstram que uma mesma definição seja adequada a todos os sistemas biológicos, sociais e econômicos.

A comparação entre estados exige definir o que conta como melhoria. Uma mudança de ação pode ser útil, prejudicial ou irrelevante dependendo do objetivo.

2. Aula: quantidade de informação e valor da informação

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- distinguir informação sintática, semântica e pragmática
- explicar por que entropia não mede utilidade decisória
- formalizar o valor esperado de uma informação
- compreender feedback entre escalas locais e globais
- aplicar o conceito a trading, gestão e sistemas adaptativos

2.1 Pré-requisitos

São necessários:

- probabilidade
- entropia de Shannon
- valor esperado
- teoria da decisão
- noções de sistemas dinâmicos
- interpretação de variáveis agregadas

2.2 Informação sintática

Considere uma variável aleatória $X$ com distribuição $p(x)$.

A entropia de Shannon é:

$$
H(X)=-\sum_x p(x)\log p(x)
$$

A entropia mede a incerteza média ou a quantidade média de informação associada aos resultados de $X$.

Para um resultado específico $x$, o conteúdo informacional é:

$$
I(x)=-\log p(x)
$$

Eventos raros possuem maior conteúdo informacional.

Se uma mensagem possui muitos resultados possíveis e probabilidades próximas, sua entropia pode ser alta.

A entropia não especifica:

- quem recebe a mensagem
- qual é a decisão em questão
- quais ações estão disponíveis
- se a mensagem reduz erro
- se a ação resultante melhora o desempenho

Por isso, a entropia é uma medida sintática.

2.3 Informação semântica

A informação semântica é definida em relação ao modelo de conhecimento de um agente.

Considere:

- $K_t$: conhecimento do agente no tempo $t$
- $M_{t+1}$: mensagem recebida
- $K_{t+1}$: conhecimento após a mensagem

A alteração no conhecimento pode ser representada por:

$$
\Delta K=K_{t+1}-K_t
$$

Essa expressão é abstrata. Para torná-la operacional, é necessário definir uma distância ou uma função de perda entre o modelo do agente e um estado de referência.

Se $d(K,G)$ mede a distância entre o conhecimento do agente e um estado de referência $G$, uma medida de melhoria pode ser:

$$
V_{\text{sem}}=d(K_t,G)-d(K_{t+1},G)
$$

Quando:

$$
V_{\text{sem}}>0
$$

a mensagem aproximou o conhecimento do agente do estado de referência.

O estado de referência pode ser:

- a verdade observável
- o melhor modelo disponível
- o conhecimento necessário para atingir um objetivo
- uma previsão calibrada

Essas escolhas não são equivalentes.

2.4 Informação pragmática

A informação pragmática é avaliada pelo efeito sobre a ação.

Considere:

- $A_t$: ação antes da mensagem
- $A_{t+1}$: ação depois da mensagem
- $U(A,S)$: utilidade da ação diante do estado $S$

A informação pragmática pode ser representada por:

$$
V_{\text{prag}}=E[U(A_{t+1},S)]-E[U(A_t,S)]
$$

Se:

$$
V_{\text{prag}}>0
$$

a mensagem melhorou a ação em termos de utilidade esperada.

Uma mensagem pode possuir valor semântico alto e valor pragmático baixo. Isso ocorre quando o agente atualiza corretamente seu modelo, mas não tem ações disponíveis para responder.

O caso inverso também é possível. Uma regra simples pode alterar a ação e melhorar o resultado sem produzir uma representação detalhada do ambiente.

2.5 Valor esperado da informação

Na teoria da decisão, o valor esperado da informação perfeita é:

$$
EVPI=E_S\left[\max_a U(a,S)\right]-\max_a E_S[U(a,S)]
$$

O primeiro termo representa a utilidade esperada se o estado do mundo fosse conhecido antes da decisão.

O segundo termo representa a utilidade da melhor decisão sem essa informação.

O $EVPI$ é não negativo:

$$
EVPI\geq 0
$$

A informação perfeita nunca reduz a utilidade esperada quando pode ser utilizada sem custo.

Na prática, a informação possui custo de coleta, transmissão, processamento e atraso.

Considere o valor esperado de uma informação parcial $Z$:

$$
EVSI=E_Z\left[\max_a E_S[U(a,S)\mid Z]\right]-\max_a E_S[U(a,S)]
$$

O valor líquido é:

$$
NVSI=EVSI-C_Z
$$

em que $C_Z$ representa o custo de obter e processar a informação.

A informação é economicamente justificável quando:

$$
NVSI>0
$$

2.6 Exemplo numérico

Considere duas ações:

- $a_1$: não operar
- $a_2$: operar comprado

Considere dois estados:

- $S_1$: alta
- $S_2$: queda

Probabilidades:

$$
P(S_1)=0,6
$$
$$
P(S_2)=0,4
$$

Utilidades:

| Ação | Alta | Queda |
|---|---|---|
| Não operar | 0 | 0 |
| Operar comprado | 100 | -120 |

Sem informação adicional:

$$
EU(a_2)=0,6(100)+0,4(-120)
$$
$$
EU(a_2)=60-48=12
$$

A melhor ação sem informação é operar comprado, com utilidade esperada 12.

Agora suponha que uma informação perfeita permita escolher:

- operar comprado se houver alta
- não operar se houver queda

A utilidade esperada seria:

$$
EU_{\text{perfeita}}=0,6(100)+0,4(0)=60
$$

Logo:

$$
EVPI=60-12=48
$$

A informação perfeita vale, no máximo, 48 unidades de utilidade nesse problema.

Se o custo da informação for 20:

$$
NVSI=48-20=28
$$

A informação é justificável.

Se o custo for 60:

$$
NVSI=48-60=-12
$$

A informação não compensa.

2.7 Sistemas de feedback multiescala

Um sistema multiescala possui pelo menos dois níveis de descrição:

- microescala
- macroescala

Na microescala, agentes observam variáveis locais e executam ações.

Na macroescala, informações locais são agregadas em uma representação de maior alcance.

O fluxo pode ser descrito como:

$$
\text{estado local} \rightarrow \text{abstração} \rightarrow \text{informação global} \rightarrow \text{controle local} \rightarrow \text{novo estado local}
$$

O artigo diferencia:

- informação de estado, que sobe da microescala para a macroescala
- informação de controle, que retorna da macroescala para a microescala

A abstração reduz a granularidade. Ela pode remover detalhes, mas também reduzir a quantidade de informação que cada agente precisa processar.

Esse processo é chamado de coarse-graining.

2.8 Exemplo organizacional

Considere uma empresa com 100 vendedores.

Cada vendedor registra:

- número de propostas
- taxa de conversão
- tempo médio de resposta
- segmento de cliente
- margem
- cancelamentos

A administração não precisa receber cada evento individual para decidir uma política. Pode construir indicadores agregados:

$$
\bar{c}_t=\text{taxa média de conversão}
$$
$$
\bar{m}_t=\text{margem média}
$$
$$
q_t=\text{taxa de cancelamento}
$$

Essas variáveis macroinformacionais retornam aos vendedores como:

- metas
- regras de preço
- critérios de priorização
- restrições operacionais

O sistema funciona se os indicadores agregados preservarem informação suficiente para orientar as decisões locais.

O risco é a perda de informação relevante durante a agregação. Uma média pode esconder:

- diferenças entre segmentos
- concentração de perdas
- deterioração em uma região
- mudança de comportamento em um subconjunto

A informação macro pode facilitar coordenação e, ao mesmo tempo, ocultar heterogeneidade.

2.9 Aplicação ao trading

No trading, há diferentes escalas informacionais:

- tick
- candle de 1 minuto
- candle de 5 minutos
- candle de 15 minutos
- sessão
- dia
- regime semanal

A agregação transforma microeventos em estados de maior escala:

$$
\text{ordens} \rightarrow \text{volume e fluxo} \rightarrow \text{estrutura intradiária} \rightarrow \text{regime}
$$

O regime de 15 minutos pode orientar a ação em um gráfico de 1 minuto. Essa é uma forma de informação de controle em escala superior.

A utilidade da agregação depende da tarefa. Um resumo de 15 minutos pode ser adequado para definir viés direcional e inadequado para executar uma entrada precisa.

A mesma informação pode ter valores diferentes:

$$
V_{\text{prag}}(Z\mid A_{\text{entrada}})\neq V_{\text{prag}}(Z\mid A_{\text{gestão}})
$$

Um indicador pode ser útil para decidir se operar e pouco útil para decidir o ponto exato de execução.

2.10 Valor da informação e atraso

Informação não é estática. O valor pode cair com o tempo.

Considere:

$$
V(t)=V_0 e^{-\lambda t}
$$

em que:

- $V_0$ é o valor inicial
- $\lambda$ é a taxa de deterioração
- $t$ é o atraso

Em um mercado rápido, uma informação precisa chegar cedo para ser útil. Em um sistema lento, a mesma informação pode permanecer relevante por mais tempo.

A latência pode transformar informação verdadeira em informação pouco útil.

Uma informação também pode perder valor quando se torna comum. Se todos os agentes já conhecem uma notícia, sua capacidade de alterar a decisão marginal diminui.

2.11 Limites e erros comuns

Confundir entropia com utilidade

Uma mensagem com alta entropia pode conter detalhes irrelevantes para a ação.

Tratar informação verdadeira como automaticamente útil

A verdade pode ser apresentada tarde demais, em escala inadequada ou sem ação disponível.

Ignorar o agente

O valor da informação depende do conhecimento, dos objetivos e das ações de quem recebe a mensagem.

Usar agregação sem verificar perda de informação

Uma média pode esconder subgrupos críticos e produzir uma representação inadequada para decisões locais.

Confundir mudança de ação com melhoria

Uma mensagem pode alterar o comportamento sem melhorar o resultado. A informação pragmática deve ser avaliada em relação ao objetivo.

Ignorar custo de coleta e processamento

Informação exige sensores, armazenamento, atenção, tempo e energia computacional.

Confundir correlação entre escalas com causalidade descendente

Uma variável macro pode orientar ações locais sem ser uma causa independente no sentido experimental.

2.12 Evidência, hipótese, modelo e interpretação

Evidência empírica: os resultados dos quatro estudos de caso apresentados no artigo, nos quais medidas de informação são calculadas para diferentes arquiteturas de feedback.

Hipótese: o valor de uma informação depende do efeito sobre o conhecimento e sobre a ação do agente, e não apenas da quantidade estatística da mensagem.

Modelo: a decomposição em informação sintática, semântica e pragmática, junto com o sistema de feedback entre microescala e macroescala.

Interpretação filosófica: informação é uma relação entre uma estrutura física, um observador, um modelo e um objetivo. Não é uma propriedade puramente intrínseca da mensagem.

2.13 Perguntas de revisão

1. Por que a entropia de Shannon não mede diretamente o valor decisório de uma informação?

Porque a entropia mede incerteza ou quantidade média de informação em uma distribuição. Ela não inclui o objetivo do agente, as ações disponíveis, o custo da informação ou o efeito da mensagem sobre o resultado.

2. Qual é a diferença entre informação semântica e informação pragmática?

A informação semântica é avaliada pela mudança no conhecimento ou no modelo interno do agente.

A informação pragmática é avaliada pela mudança nas ações e na utilidade esperada.

Uma mensagem pode alterar o conhecimento sem alterar a ação, ou alterar a ação sem produzir uma representação mais verdadeira.

3. Por que a abstração macro pode melhorar a adaptação de um sistema?

Porque reduz a quantidade de detalhes que cada agente precisa processar. Uma representação global pode coordenar agentes locais com menor custo de comunicação.

A abstração também pode ocultar heterogeneidade. Por isso, sua adequação depende da tarefa e do objetivo.

Síntese da sessão

A quantidade de informação e o valor da informação são conceitos diferentes.

A estrutura central é:

$$
\text{informação sintática} \rightarrow \text{mudança no conhecimento} \rightarrow \text{mudança na ação} \rightarrow \text{adaptação}
$$

A utilidade de uma mensagem depende de quem a recebe, do objetivo do sistema, das ações disponíveis, da escala de observação e do tempo de resposta.

Em sistemas complexos, a informação circula em ciclos:

$$
\text{microestado} \rightarrow \text{abstração macro} \rightarrow \text{controle local} \rightarrow \text{novo microestado}
$$

Esse mecanismo aparece em organismos, empresas, robôs coletivos, redes financeiras e sistemas de decisão. A avaliação correta exige especificar o objetivo e comparar o desempenho com e sem o fluxo informacional.

Artigo recomendado

Di Felice, L. J., Diaconescu, A., Zahadat, P., & Mellodge, P. (2025). The value of information in multi-scale feedback systems. Frontiers in Complex Systems, 3. Texto integral aberto. [Frontiers]
