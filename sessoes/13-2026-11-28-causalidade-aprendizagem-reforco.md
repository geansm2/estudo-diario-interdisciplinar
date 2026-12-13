---
sessao: 13
data: 2026-11-28
titulo: "Causalidade em aprendizagem por reforço"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL."
---

Sessão de estudo 13: causalidade em aprendizagem por reforço

Campo principal: decisão sob incerteza e sistemas complexos
Conexões: inferência causal, aprendizagem por reforço, exploração e controle
Nível: MBA ou pós-graduação

As sessões anteriores trataram de calibração probabilística, inferência causal, risco de cauda, desconto temporal, calibração metacognitiva, difusão em redes e incerteza moral. Hoje a conexão é entre causalidade e decisão sequencial. A pergunta central é:

Um agente pode aprender políticas melhores se distinguir correlação preditiva de efeito causal?

1. Artigo para leitura

Título: Learning by doing: an online causal reinforcement learning framework with causal-aware policy
Autores: Ruichu Cai, Siyang Huang, Jie Qiao, Wei Chen, Yan Zeng, Keli Zhang, Fuchun Sun, Yang Yu e Zhifeng Hao
Periódico: Science China Information Sciences
Publicação: 29 de outubro de 2025
Volume: 69
Artigo: 122104
Tipo: artigo de pesquisa
Acesso: texto integral disponível na página da publicação
Texto completo: Ler o artigo na Springer Nature [DOI]

Problema abordado

A aprendizagem por reforço tradicional aprende uma política a partir da relação entre estados, ações e recompensas. Em muitos ambientes, essa aprendizagem pode exigir grande quantidade de dados e produzir políticas difíceis de interpretar.

O artigo examina se a incorporação de conhecimento causal pode reduzir a busca desnecessária no espaço de ações e melhorar a eficiência de aprendizagem. O objetivo não é apenas prever qual ação esteve associada a uma recompensa, mas estimar quais intervenções alteram o resultado.

Método

Os autores propõem um quadro de aprendizagem por reforço causal online. O agente aprende simultaneamente:

- uma estrutura causal do ambiente
- uma política de decisão orientada por essa estrutura

A abordagem combina aprendizagem de estrutura causal com aprendizagem por reforço. A política utiliza relações causais estimadas para reduzir o espaço de busca e orientar a exploração.

O método é avaliado em ambientes simulados e em tarefas de decisão sequencial. Os autores comparam a abordagem com métodos tradicionais de aprendizagem por reforço e analisam desempenho, eficiência de amostra e interpretabilidade. [DOI]

Principais resultados e argumento

O artigo argumenta que conhecimento causal pode reduzir a busca por ações pouco promissoras e melhorar a eficiência de aprendizagem. A política causal também fornece uma representação mais interpretável da relação entre ações, estados e recompensas.

A contribuição central é combinar duas tarefas que normalmente são tratadas separadamente:

$$
\text{aprender o ambiente} + \text{agir no ambiente}
$$

O agente não se limita a registrar que uma ação foi seguida por uma recompensa. Ele tenta identificar quais variáveis são relevantes para a transição e para o resultado.

Limitações

A validade do método depende da qualidade da estrutura causal aprendida. Uma estrutura incorreta pode orientar a política para decisões piores.

Os resultados experimentais dependem dos ambientes usados nas avaliações. Um ganho em simulação não garante o mesmo desempenho em mercados, sistemas sociais ou ambientes com mudança estrutural.

A distinção entre correlação e causalidade exige pressupostos sobre variáveis observadas, intervenções e estabilidade das relações. O método não elimina o problema de confundimento não mensurado.

2. Aula: do aprendizado preditivo ao aprendizado causal

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- formalizar um problema básico de aprendizagem por reforço
- distinguir correlação preditiva de efeito de intervenção
- explicar por que uma política pode explorar uma correlação espúria
- compreender o papel de um modelo causal em decisões sequenciais
- aplicar a distinção a trading e controle adaptativo

2.1 Pré-requisitos

São necessários:

- probabilidade condicional
- variáveis aleatórias
- noções de grafos causais
- esperança matemática
- processos estocásticos básicos
- álgebra matricial elementar

2.2 Aprendizagem por reforço

Um problema de aprendizagem por reforço pode ser representado por um processo de decisão de Markov.

Defina:

- $S_t$: estado no tempo $t$
- $A_t$: ação escolhida no tempo $t$
- $R_{t+1}$: recompensa observada
- $S_{t+1}$: próximo estado

A dinâmica pode ser escrita como:

$$
P(S_{t+1}, R_{t+1} \mid S_t, A_t)
$$

O agente escolhe uma política:

$$
\pi(a \mid s)
$$

que define a probabilidade de selecionar a ação $a$ quando o estado é $s$.

O objetivo é maximizar o retorno esperado descontado:

$$
G_t=\sum_{k=0}^{\infty}\gamma^k R_{t+k+1}
$$

em que:

$$
0\leq\gamma<1
$$

é o fator de desconto temporal.

A função valor de uma política é:

$$
V^\pi(s)=E_\pi[G_t \mid S_t=s]
$$

A função de ação é:

$$
Q^\pi(s,a)=E_\pi[G_t \mid S_t=s, A_t=a]
$$

Uma política ótima satisfaz:

$$
\pi^*(s)=\arg\max_a Q^*(s,a)
$$

2.3 Onde entra a causalidade?

A formulação tradicional usa a distribuição observacional:

$$
P(R_{t+1}, S_{t+1} \mid S_t=s, A_t=a)
$$

Essa distribuição descreve o que ocorreu quando a ação $a$ foi observada.

Uma formulação causal pergunta:

$$
P(R_{t+1}, S_{t+1} \mid do(A_t=a), S_t=s)
$$

A notação $do(A_t=a)$ representa uma intervenção que força o agente a executar $a$.

As duas quantidades coincidem quando a ação é atribuída de modo que não haja confundimento relevante, ou quando o estado observado contém toda a informação necessária para bloquear os caminhos não causais.

Se o agente escolhe ações com base em uma variável não observada que também afeta a recompensa, a associação entre ação e recompensa pode não representar o efeito de intervir na ação.

2.4 Exemplo de correlação espúria

Suponha um agente de trading que observa:

- $A_t$: entrar comprado
- $R_{t+1}$: retorno após 15 minutos
- $V_t$: volatilidade implícita
- $Z_t$: regime de mercado não observado diretamente

Considere o diagrama:

$$
Z_t \rightarrow A_t
$$
$$
Z_t \rightarrow R_{t+1}
$$

O regime $Z_t$ influencia a decisão de entrar comprado e também o retorno futuro.

O agente pode observar:

$$
P(R_{t+1}>0 \mid A_t=1)
$$

e concluir que comprar gera retorno positivo.

A pergunta causal é:

$$
P(R_{t+1}>0 \mid do(A_t=1))
$$

Se $Z_t$ não for medido ou não for modelado, a diferença entre as duas expressões pode ser grande.

O agente pode aprender uma política que funciona apenas enquanto a distribuição de regimes permanece igual à do período de treinamento.

2.5 Política baseada em correlação

Considere uma regra aprendida:

$$
A_t=\begin{cases}1, & \text{se } X_t>c\\0, & \text{caso contrário}\end{cases}
$$

Se $X_t$ se correlaciona com a recompensa em um conjunto de dados, a política pode escolher $A_t=1$ sempre que $X_t>c$.

O problema surge quando a relação entre $X_t$ e a recompensa muda por causa de uma variável estrutural.

Uma correlação observada pode desaparecer quando:

- o regime de mercado muda
- o mecanismo de geração de dados muda
- a estratégia de outros agentes altera o ambiente
- a ação do próprio agente interfere no sistema
- uma variável anteriormente omitida passa a variar

2.6 Política orientada por causalidade

Uma política causal tenta usar relações que permanecem mais estáveis sob intervenção.

Suponha que o modelo estrutural seja:

$$
X_{t+1}=f_X(S_t,A_t,\varepsilon_X)
$$
$$
R_{t+1}=f_R(S_t,A_t,X_{t+1},\varepsilon_R)
$$

O objetivo é estimar o efeito da ação por meio de:

$$
P(R_{t+1} \mid do(A_t=a), S_t=s)
$$

A política pode então escolher:

$$
\pi(s)=\arg\max_a E[R_{t+1} \mid do(A_t=a), S_t=s]
$$

O ganho conceitual é separar:

- o que o ambiente faz quando a ação é observada
- o que mudaria se a ação fosse imposta

2.7 Causalidade e exploração

Aprendizagem por reforço exige exploração. O agente precisa testar ações para descobrir seus efeitos.

A exploração pode ter dois objetivos distintos:

- reduzir incerteza preditiva
- reduzir incerteza causal

A primeira pergunta é:

O que provavelmente ocorrerá se eu agir como no passado?

A segunda é:

O que mudará se eu intervier deliberadamente nesta variável?

Esses objetivos podem divergir.

Uma ação pode ser informativa sobre a estrutura causal mesmo que não maximize a recompensa imediata. Esse é o problema do valor da informação.

Considere duas ações:

- $a_1$: recompensa esperada 10, pouca informação causal
- $a_2$: recompensa esperada 8, alta informação sobre um mecanismo relevante

Se a informação obtida melhorar decisões futuras, $a_2$ pode ter maior valor total.

Uma forma simplificada é:

$$
EU(a)=E[R \mid do(A=a)]+\lambda I(a)
$$

em que:

- $I(a)$ é o valor informacional da ação
- $\lambda$ é o peso atribuído à informação

2.8 Exemplo aplicado ao trading

Considere uma estratégia que entra após um rompimento de máxima quando:

- preço acima da VWAP
- EMA 9 acima da EMA 21
- volume acima da média

Uma análise puramente preditiva pode estimar:

$$
P(R>0 \mid A=1, X)
$$

A análise causal pergunta se forçar a entrada nesses estados altera o retorno em relação a não entrar:

$$
E[R \mid do(A=1), X]-E[R \mid do(A=0), X]
$$

A diferença pode ser afetada por:

- seleção do operador
- horário da entrada
- volatilidade
- liquidez
- notícias
- regime intradiário
- reação de outros participantes

Se o sinal aparece principalmente quando o mercado já está em forte tendência, a associação entre entrada e retorno pode refletir o regime, não a regra específica de entrada.

A utilidade de uma análise causal depende da possibilidade de definir uma intervenção com precisão. “Operar após rompimento” precisa ser especificado por:

- ativo
- horário
- critério de rompimento
- execução
- stop
- alvo
- custos
- quantidade
- janela de resultado

Sem essa definição, $do(A=a)$ é ambíguo.

2.9 Relação com inferência causal

A aprendizagem por reforço causal conecta dois problemas:

Identificação

É possível estimar o efeito da ação a partir dos dados disponíveis?

Otimização

Dadas as estimativas, qual política maximiza o retorno esperado?

A ordem lógica é:

$$
\text{estrutura causal} \rightarrow \text{efeitos identificáveis} \rightarrow \text{política}
$$

Se a identificação falhar, otimizar a política pode amplificar o erro.

Uma política ótima para um modelo causal incorreto pode ser consistentemente pior no ambiente real.

2.10 Limites e erros comuns

Confundir $P(Y \mid A=a)$ com $P(Y \mid do(A=a))$

A primeira é observacional. A segunda é interventional.

Tratar qualquer grafo aprendido como causalmente verdadeiro

Aprender uma estrutura a partir de dados requer pressupostos sobre independências, ausência de confundidores ocultos e estabilidade.

Ignorar mudança de distribuição

Uma política pode aprender relações que funcionam apenas em uma distribuição histórica.

Presumir que causalidade elimina incerteza

O efeito causal também é estimado com erro. A estrutura causal pode ser incerta e os parâmetros podem variar.

Usar uma intervenção mal definida

Se a ação envolve várias decisões simultâneas, o tratamento não é um único botão. A estimativa causal depende da especificação exata da intervenção.

Confundir interpretabilidade com validade

Uma política mais fácil de interpretar não é necessariamente causalmente correta.

2.11 Evidência, hipótese, modelo e interpretação

Evidência empírica: desempenho de políticas em ambientes simulados ou experimentais sob diferentes condições.

Hipótese: incorporar estrutura causal reduz a busca desnecessária e melhora a eficiência de aprendizagem.

Modelo: processo de decisão de Markov, grafo causal e distribuição interventional:

$$
P(R_{t+1}, S_{t+1} \mid do(A_t=a), S_t=s)
$$

Interpretação filosófica: aprender a partir de intervenções é diferente de observar regularidades. A distinção envolve o significado de ação, explicação e controle.

O desempenho de uma política em simulação não demonstra que o modelo causal descreve corretamente o mundo real. Ele mostra compatibilidade com o ambiente modelado.

2.12 Perguntas de revisão

1. Qual é a diferença entre $P(Y \mid A=a)$ e $P(Y \mid do(A=a))$?

$P(Y \mid A=a)$ descreve o resultado observado entre casos em que $A=a$.

$P(Y \mid do(A=a))$ descreve o resultado esperado se a ação $A=a$ fosse imposta por intervenção.

As duas quantidades podem diferir quando existe confundimento.

2. Por que uma política baseada em correlação pode falhar após uma mudança de regime?

Porque a relação observada entre estado, ação e recompensa pode depender de uma variável estrutural que mudou. A política aprendeu uma associação contingente, e não um mecanismo estável.

3. Por que uma ação com menor recompensa imediata pode ser racional durante a exploração?

Porque ela pode fornecer informação causal que melhora decisões futuras. O valor total da ação inclui o retorno imediato e o valor da informação obtida.

Síntese da sessão

A aprendizagem por reforço tradicional busca uma política que maximize retorno com base nas transições observadas. A aprendizagem por reforço causal tenta distinguir o efeito de uma intervenção das regularidades observacionais.

A estrutura central é:

$$
\text{observação} \neq \text{intervenção}
$$

e:

$$
\text{boa previsão} \neq \text{boa política sob mudança}
$$

Essa distinção é relevante quando o agente altera o ambiente, quando a distribuição muda ou quando a política precisa ser interpretada em termos de mecanismo. No trading, ela exige especificar a entrada, o contexto, o resultado e a intervenção com precisão. Sem essa especificação, a linguagem causal excede o que os dados permitem concluir.

Artigo recomendado

Cai, R., Huang, S., Qiao, J. et al. (2025). Learning by doing: an online causal reinforcement learning framework with causal-aware policy. Science China Information Sciences, 69, 122104. Texto integral disponível na página da publicação. [DOI]
