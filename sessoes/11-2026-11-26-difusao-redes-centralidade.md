---
sessao: 11
data: 2026-11-26
titulo: "Difusão em redes, centralidade e contágio complexo"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL."
---

Sessão de estudo 11: difusão em redes, centralidade e contágio complexo

Campo principal: sistemas complexos
Conexões: redes, dinâmica de sistemas, teoria da informação e comportamento coletivo
Nível: MBA ou pós-graduação

As sessões anteriores abordaram calibração probabilística, inferência causal, risco de cauda, desconto temporal e calibração metacognitiva. Hoje o foco passa para processos de difusão em redes. A questão central é: quais nós conseguem iniciar ou acelerar a propagação de uma informação, comportamento, infecção ou inovação?

1. Artigo para leitura

Título: On the role of diffusion dynamics on community-aware centrality measures
Autores: Stephany Rajeh e Hocine Cherifi
Periódico: PLOS ONE, volume 19, número 7, artigo e0306561
Data: 18 de julho de 2024
Tipo: artigo de pesquisa revisado por pares
Acesso: texto integral aberto, sob licença Creative Commons Attribution
Texto integral: Ler o artigo completo no PubMed Central
Versão em PDF: Baixar o PDF do artigo
DOI: 10.1371/journal.pone.0306561 [PubMed +2]

Problema abordado

Medidas de centralidade tentam identificar os nós mais relevantes de uma rede. A centralidade pode representar número de conexões, posição estrutural, proximidade ou capacidade de intermediar caminhos.

O problema é que um nó central segundo uma medida estática pode não ser o melhor ponto de partida para uma difusão. O resultado depende da dinâmica do processo. A propagação de uma doença, a disseminação de uma informação e a adoção de um comportamento não seguem necessariamente as mesmas regras.

O artigo investiga como a estrutura de comunidades da rede, o modelo de difusão e o orçamento de intervenção alteram a capacidade de determinados nós iniciarem uma propagação.

Método

Os autores comparam medidas de centralidade que incorporam a estrutura de comunidades da rede. Essas medidas identificam nós importantes dentro das comunidades e entre comunidades.

A avaliação utiliza quatro modelos de difusão:

- SI
- SIR
- Independent Cascade
- Linear Threshold

O estudo combina redes sintéticas e redes reais. Também compara diferentes métodos de detecção de comunidades e diferentes níveis de orçamento para selecionar nós iniciais. [PubMed Central (PMC) +1]

Resultados e argumento

Os resultados indicam que o poder de difusão dos nós selecionados depende de três fatores:

- intensidade da estrutura comunitária
- dinâmica específica do modelo de difusão
- orçamento disponível para selecionar nós iniciais

Nos modelos de contágio simples, como SI, SIR e Independent Cascade, os padrões de difusão são semelhantes quando a força das comunidades e o orçamento permanecem constantes.

O modelo Linear Threshold apresenta comportamento diferente. Ele representa um contágio complexo, no qual a ativação de um nó depende da influência acumulada de seus vizinhos. Nesse caso, a mesma medida de centralidade pode produzir resultados distintos dos observados em modelos de contágio simples. [PubMed Central (PMC) +1]

Limitações

Os resultados dependem dos modelos de difusão escolhidos. Nenhum modelo representa todas as formas de transmissão observadas em redes reais.

A estrutura da rede é tratada como suficientemente conhecida. Em redes sociais, econômicas e financeiras, as conexões podem ser incompletas, ruidosas ou variar no tempo.

A identificação de comunidades também depende do algoritmo utilizado. Diferentes métodos podem produzir partições diferentes da mesma rede.

Os resultados mostram que centralidade e difusão estão relacionadas, mas não estabelecem uma regra universal para escolher os melhores nós em qualquer aplicação.

2. Aula: centralidade não é uma propriedade única

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- representar uma rede por meio de um grafo
- distinguir centralidade estrutural de capacidade de difusão
- diferenciar contágio simples de contágio complexo
- entender o papel das comunidades na propagação
- formalizar um modelo básico de difusão em rede

2.1 Pré-requisitos

São necessários:

- probabilidade básica
- matrizes
- grafos e redes
- interpretação de processos iterativos

Considere um grafo:

$$
G=(V,E)
$$

Em que:

- $V$ é o conjunto de nós
- $E$ é o conjunto de arestas

Uma rede social pode representar pessoas e relações. Uma rede financeira pode representar ativos e dependências. Uma rede de comunicação pode representar dispositivos e canais.

A matriz de adjacência $A$ é definida por:

$$
A_{ij}=\begin{cases}1, & \text{se existe uma ligação entre } i \text{ e } j\\0, & \text{caso contrário}\end{cases}
$$

Em redes ponderadas, $A_{ij}$ pode representar intensidade, frequência ou capacidade da ligação.

2.2 Grau e centralidade de grau

O grau de um nó $i$ é:

$$
k_i=\sum_j A_{ij}
$$

A centralidade de grau mede o número de conexões diretas.

Um nó com alto grau possui muitos vizinhos. Isso não implica que ele alcance rapidamente toda a rede. Ele pode estar isolado em uma comunidade densamente conectada.

A centralidade de grau é local. Ela não considera a posição global do nó.

2.3 Centralidade de intermediação

A centralidade de intermediação mede quantos caminhos mínimos entre pares de nós passam por determinado nó.

Uma formulação é:

$$
C_B(v)=\sum_{s\neq v\neq t}\frac{\sigma_{st}(v)}{\sigma_{st}}
$$

Em que:

- $\sigma_{st}$ é o número de caminhos mínimos entre $s$ e $t$
- $\sigma_{st}(v)$ é o número de caminhos mínimos entre $s$ e $t$ que passam por $v$

Um nó com alta intermediação pode conectar comunidades diferentes. Ele pode ter poucas conexões diretas e ainda assim controlar rotas importantes entre regiões da rede.

Essa medida é útil para identificar pontes, mas não garante capacidade de iniciar uma difusão. Um nó ponte pode transmitir informação entre comunidades, mas possuir baixa influência local.

2.4 Centralidade de autovetor

A centralidade de autovetor atribui mais importância a nós conectados a outros nós importantes.

Uma formulação é:

$$
x_i=\frac{1}{\lambda}\sum_j A_{ij}x_j
$$

Em notação matricial:

$$
Ax=\lambda x
$$

O vetor $x$ é um autovetor de $A$, e $\lambda$ é o autovalor correspondente.

A centralidade de autovetor distingue quantidade e qualidade das conexões. Uma ligação com um nó muito bem conectado pode pesar mais do que várias ligações com nós periféricos.

O conceito é estrutural. Ele não especifica como a informação ou o comportamento se propaga.

2.5 Comunidades

Uma comunidade é um subconjunto de nós com maior densidade interna de conexões do que de conexões externas.

Uma rede pode ser representada por:

$$
V=C_1\cup C_2\cup\cdots\cup C_m
$$

em que cada $C_r$ é uma comunidade.

A estrutura de comunidades altera a difusão por duas razões:

- a propagação pode ser rápida dentro de uma comunidade
- a transmissão entre comunidades pode ser lenta ou rara

Se uma rede possui duas comunidades densas ligadas por poucas pontes, um nó central dentro de uma comunidade pode gerar grande alcance local, mas pouco alcance global.

Um nó entre comunidades pode ser menos influente localmente e mais importante para a expansão intercomunitária.

2.6 Contágio simples

No contágio simples, uma única exposição pode ser suficiente para ativar um nó.

Considere o modelo SI. Cada nó está em um dos estados:

- suscetível
- infectado

Quando um nó infectado entra em contato com um nó suscetível, a transmissão ocorre com probabilidade $\beta$.

Uma representação simplificada é:

$$
P(X_j(t+1)=1 \mid X_j(t)=0)=1-\prod_{i\in N(j)}(1-\beta A_{ij}X_i(t))
$$

Em que:

- $X_i(t)=1$ indica que o nó $i$ está ativo ou infectado no tempo $t$
- $N(j)$ é o conjunto de vizinhos de $j$
- $\beta$ é a probabilidade de transmissão por ligação

Quanto mais vizinhos ativos um nó possui, maior tende a ser sua probabilidade de ativação.

Nesse contexto, grau, centralidade de autovetor e outras medidas tradicionais podem apresentar boa relação com a capacidade de difusão.

2.7 Contágio complexo

No contágio complexo, uma única exposição não é suficiente. O nó precisa atingir um limiar de influência acumulada.

No modelo Linear Threshold, o nó $j$ é ativado quando:

$$
\sum_i w_{ij}x_i(t)\geq\theta_j
$$

Em que:

- $w_{ij}$ é o peso da influência de $i$ sobre $j$
- $x_i(t)$ indica se $i$ está ativo
- $\theta_j$ é o limiar do nó $j$

O comportamento depende da combinação de vizinhos ativos, e não apenas do número total de conexões.

Uma rede com muitos nós altamente conectados pode produzir pouca difusão se os nós ativos não estiverem organizados de modo a superar os limiares.

Essa dinâmica aparece em situações como:

- adoção de uma inovação
- mudança de comportamento
- mobilização coletiva
- formação de opinião
- adesão a uma estratégia

O contágio complexo explica por que um nó com alta centralidade pode ser um mau ponto inicial. Ele pode estar cercado por vizinhos que não conseguem ativar os demais.

2.8 Exemplo simples

Considere quatro nós:

$$
A-B-C-D
$$

O nó $B$ conecta $A$ e $C$. O nó $C$ conecta $B$ e $D$.

Se o processo for contágio simples, ativar $B$ pode gerar uma propagação rápida porque $B$ possui dois vizinhos.

Se o processo for contágio complexo e cada nó exigir dois vizinhos ativos, ativar $B$ isoladamente não basta. Nenhum vizinho atinge o limiar.

Se ativarmos $B$ e $C$ ao mesmo tempo, a propagação pode continuar.

A eficácia da intervenção depende da regra de transmissão e do conjunto inicial de sementes.

2.9 Orçamento de intervenção

Suponha que seja possível ativar $b$ nós iniciais.

O problema de maximização de influência pode ser escrito como:

$$
\max_{S\subseteq V,\ |S|\leq b}\sigma(S)
$$

Em que:

- $S$ é o conjunto de nós selecionados
- $\sigma(S)$ é o número esperado de nós alcançados

O conjunto ótimo depende da dinâmica.

Para contágio simples, selecionar os nós com maior centralidade pode ser uma aproximação útil.

Para contágio complexo, pode ser melhor selecionar grupos de nós dentro de comunidades ou combinações que superem limiares locais.

A estratégia ótima não é uma função apenas da topologia. Ela depende de:

$$
\text{topologia}+\text{dinâmica}+\text{orçamento}
$$

2.10 Aplicação a sistemas financeiros e trading

Uma rede financeira pode ser construída de várias formas:

- ativos ligados por correlação
- empresas ligadas por cadeia de suprimentos
- instituições ligadas por exposição de crédito
- mercados ligados por fluxos de capital
- variáveis conectadas por dependência condicional

A centralidade de um ativo em uma rede de correlações não implica que ele seja a causa principal dos movimentos dos demais.

A difusão de um choque financeiro pode seguir regras diferentes:

- contágio simples, quando uma perda em uma instituição afeta diretamente outra
- contágio complexo, quando a crise depende de múltiplas exposições simultâneas
- difusão temporal, quando o impacto atravessa vários períodos

No trading quantitativo, uma rede de dependência entre ativos pode ajudar a identificar:

- nós de transmissão
- comunidades setoriais
- pontes entre mercados
- concentração de risco
- canais de propagação de choques

Mas uma correlação alta não estabelece causalidade. A rede precisa ser interpretada de acordo com o mecanismo econômico que gera as ligações.

2.11 Teoria da informação e difusão

A capacidade de um nó reduzir incerteza sobre outros nós pode ser relacionada à informação mútua.

Para duas variáveis $X$ e $Y$:

$$
I(X;Y)=H(Y)-H(Y\mid X)
$$

Se $I(X;Y)$ é alto, conhecer $X$ reduz a incerteza sobre $Y$.

Em uma rede temporal, pode-se estudar:

$$
I(X_t;Y_{t+1})
$$

Essa medida avalia dependência temporal, mas não prova que $X_t$ causa $Y_{t+1}$.

A difusão em redes envolve duas dimensões que não devem ser confundidas:

- posição estrutural na rede
- capacidade dinâmica de alterar o estado de outros nós

Um nó pode ter alta centralidade e baixa informação preditiva. Outro pode ter baixa centralidade e alta capacidade de antecipar mudanças em um subgrupo específico.

2.12 Limites e erros comuns

Confundir centralidade com influência causal

Centralidade descreve posição estrutural. Ela não prova que o nó cause mudanças nos demais.

Usar a mesma medida para todos os processos

Grau, intermediação e autovetor podem funcionar em uma dinâmica e falhar em outra.

Ignorar comunidades

A difusão pode ficar confinada dentro de comunidades. A importância de uma ponte depende do objetivo da intervenção.

Tratar redes estáticas como permanentes

As conexões podem mudar. Uma rede observada em um período pode não representar a estrutura posterior.

Ignorar o orçamento

A escolha dos nós iniciais depende de quantos nós podem ser ativados. A melhor escolha com uma semente pode não ser a melhor com dez.

Confundir previsão com explicação

Uma medida pode prever alcance de difusão sem explicar o mecanismo que produz a propagação.

Usar correlação como mecanismo

Uma aresta estatística pode refletir causa comum, sincronização ou erro de medição.

2.13 Evidência, hipótese, modelo e interpretação

Evidência empírica: o desempenho observado dos nós selecionados em redes sintéticas e reais sob diferentes modelos de difusão.

Hipótese: a melhor medida de centralidade depende da estrutura comunitária, da dinâmica e do orçamento.

Modelo: o grafo $G=(V,E)$, a matriz de adjacência $A$ e as regras SI, SIR, Independent Cascade ou Linear Threshold.

Interpretação filosófica: a noção de influência em sistemas relacionais. Um agente pode ser importante por sua posição, por seu efeito causal ou por sua capacidade de alterar as possibilidades de ação de outros agentes. Essas propriedades não são equivalentes.

2.14 Perguntas de revisão

1. Por que um nó com alto grau pode ter baixa capacidade de difusão global?

Porque suas conexões podem estar concentradas em uma única comunidade. Ele pode alcançar muitos vizinhos localmente e não possuir pontes suficientes para atravessar a rede.

2. Qual é a diferença entre contágio simples e contágio complexo?

No contágio simples, uma exposição pode ser suficiente para ativar um nó. No contágio complexo, a ativação depende da influência acumulada de vários vizinhos ou da superação de um limiar.

3. Por que a mesma centralidade pode produzir resultados diferentes em modelos de difusão distintos?

Porque a centralidade descreve a estrutura da rede, enquanto o modelo de difusão define como os estados dos nós mudam. Uma estrutura favorável à transmissão individual pode ser inadequada para um processo que exige reforço social.

Síntese da sessão

A centralidade é uma propriedade estrutural. A difusão é um processo dinâmico. A relação entre as duas depende do modelo de transmissão.

A estrutura geral pode ser representada por:

$$
\text{rede}+\text{regra de difusão}+\text{conjunto inicial}\rightarrow\text{alcance observado}
$$

Em redes com comunidades, o nó mais importante para difusão local pode não ser o nó mais importante para difusão global. Em contágios complexos, a seleção de grupos de nós pode ser mais eficaz do que a seleção de indivíduos isolados.

A aplicação ao risco financeiro exige separar correlação, posição estrutural, capacidade preditiva e mecanismo causal. O mesmo cuidado vale para redes sociais, sistemas biológicos e sistemas de comunicação.

Referência

Rajeh, S., & Cherifi, H. (2024). On the role of diffusion dynamics on community-aware centrality measures. PLOS ONE, 19(7), e0306561. Texto integral aberto. [PubMed +2]
