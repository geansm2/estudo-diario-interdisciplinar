---
sessao: 14
data: 2026-11-29
titulo: "Interocepção, alostase e processamento preditivo"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL. Linha de sistema do ChatGPT ao final da mensagem, fora do texto da sessão, removida."
---

Sessão de estudo 14: interocepção, alostase e processamento preditivo

Campo principal: neurociência
Conexões: sistemas complexos, teoria da informação, psicologia cognitiva e decisão sob incerteza
Nível: MBA ou pós-graduação

As sessões anteriores abordaram calibração probabilística, inferência causal, risco de cauda, desconto temporal, calibração metacognitiva, difusão em redes, incerteza moral e aprendizagem por reforço causal. Esta sessão inicia o bloco de neurociência com um conceito que conecta regulação corporal, percepção e decisão.

1. Artigo para leitura

Título: Cortical and subcortical mapping of the human allostatic–interoceptive system using 7 Tesla fMRI

Autores: Jiahe Zhang, Danlei Chen, Philip Deming, Tara Srirangarajan, Jordan E. Theriault, Philip A. Kragel, Ludger Hartley, Kent M. Lee, Kieran McVeigh, Tor D. Wager, Lawrence L. Wald, Ajay B. Satpute, Karen S. Quigley, Susan Whitfield-Gabrieli, Lisa Feldman Barrett e Marta Bianciardi.

Periódico: Nature Neuroscience, volume 28, páginas 2380–2391.

Data de publicação: 23 de outubro de 2025.

Tipo: artigo de pesquisa revisado por pares.

Acesso: texto integral aberto.

Texto integral: Ler o artigo completo na Nature Neuroscience [Nature +1]

Problema de pesquisa

O artigo investiga como o cérebro integra sinais corporais internos e coordena respostas fisiológicas antes que alterações metabólicas se tornem críticas.

O conceito de alostase descreve a regulação antecipatória das necessidades do organismo. O conceito de interocepção descreve o processamento de sinais relacionados ao estado interno do corpo, como atividade cardiovascular, respiração, temperatura, fome e estado visceral.

Estudos anteriores já haviam identificado um sistema distribuído envolvendo regiões corticais e subcorticais. O objetivo do trabalho foi replicar e ampliar esse mapeamento com ressonância magnética funcional de 7 tesla, que oferece maior resolução espacial e melhor relação sinal-ruído em regiões pequenas, incluindo núcleos do tronco encefálico. [Nature +1]

Método

Participaram 90 adultos, com idades entre 18 e 40 anos. Os pesquisadores utilizaram fMRI de repouso com equipamento de 7 tesla e resolução isotrópica de aproximadamente 1,1 milímetro.

A análise examinou a conectividade funcional entre regiões corticais e subcorticais associadas à interocepção, ao controle autonômico, à regulação endócrina e à coordenação de respostas viscerais.

As regiões analisadas incluíram:

- ínsula dorsal e posterior
- córtex cingulado anterior
- hipotálamo
- tálamo
- hipocampo
- amígdala
- estriado ventral
- substância cinzenta periaquedutal
- núcleo parabranquial
- núcleo do trato solitário
- locus coeruleus
- área tegmental ventral
- substância negra

Os autores utilizaram reamostragem bootstrap em 1.000 iterações para identificar padrões de conectividade confiáveis e comparar a organização funcional observada com conexões anatômicas descritas em estudos de rastreamento neural em primatas não humanos. [Nature +1]

Resultados

O estudo replicou a existência de um sistema distribuído de conectividade relacionado à interocepção e à alostase.

As análises forneceram evidência funcional compatível com mais de 96% das conexões anatômicas documentadas em estudos de rastreamento em animais não humanos. O mapeamento de 7 tesla aumentou a precisão em regiões do córtex cingulado subgenual e pré-genual e ampliou a análise de estruturas do tronco encefálico. [Nature +1]

Os resultados apoiam a hipótese de que a regulação corporal não depende de uma única região cerebral. Ela envolve um sistema distribuído que conecta:

$$
\text{sinais viscerais} \rightarrow \text{integração subcortical} \rightarrow \text{modelagem cortical} \rightarrow \text{regulação autonômica e comportamental}
$$

O artigo também reforça a associação entre esse sistema e processos como percepção, emoção, dor, cognição e tomada de decisão. Essa associação é compatível com uma função geral de modelagem e regulação do estado corporal, mas não demonstra que cada componente possua uma única função psicológica. [Nature +1]

Limitações

A fMRI de repouso mede correlações temporais entre sinais BOLD. Ela não estabelece, por si só, causalidade entre regiões.

A conectividade funcional não equivale à conexão anatômica direta. Duas regiões podem apresentar sinais correlacionados devido a uma terceira região ou a uma dinâmica sistêmica comum.

A amostra possui 90 participantes. O estudo mapeia conectividade em adultos saudáveis e não determina como o sistema se altera em transtornos, envelhecimento ou doenças fisiológicas.

A comparação com estudos em animais fortalece a plausibilidade anatômica, mas não elimina diferenças entre espécies.

O trabalho identifica uma arquitetura funcional. Ele não especifica, sozinho, como essa arquitetura gera uma experiência consciente de fome, ansiedade, dor ou certeza corporal.

2. Aula: interocepção e alostase como inferência sobre o estado corporal

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- definir interocepção e alostase com precisão
- distinguir homeostase de regulação antecipatória
- explicar a ideia de processamento preditivo aplicado ao corpo
- formalizar a atualização de uma crença sobre um estado fisiológico
- relacionar sinais corporais, erro de previsão e decisão

2.1 Pré-requisitos

São necessários:

- probabilidade condicional
- regra de Bayes
- variáveis latentes
- erro de previsão
- noções básicas de neuroanatomia funcional

A matemática desta sessão é introdutória. O objetivo é formalizar a lógica do processo, não construir um modelo neurocomputacional completo.

2.2 Definição de interocepção

Interocepção é o conjunto de processos pelos quais o sistema nervoso detecta, integra e interpreta sinais relacionados ao estado interno do organismo.

Esses sinais podem incluir:

- distensão gástrica
- pressão arterial
- frequência cardíaca
- níveis de glicose
- temperatura interna
- concentração de dióxido de carbono
- sinais imunológicos
- estado energético

A interocepção não é idêntica à percepção consciente do corpo.

Uma pessoa pode apresentar processamento interoceptivo sem relatar conscientemente o sinal. A experiência subjetiva depende da integração entre sinais corporais, previsões, atenção, memória e contexto.

2.3 Definição de alostase

Alostase é a regulação antecipatória das condições fisiológicas do organismo por meio de mudanças coordenadas em sistemas neurais, autonômicos, endócrinos e comportamentais.

A diferença para a homeostase pode ser expressa assim:

- homeostase enfatiza a manutenção de variáveis próximas de uma faixa de referência
- alostase enfatiza a antecipação de demandas futuras e a preparação de respostas

A homeostase pergunta:

> Como corrigir um desvio já ocorrido?

A alostase pergunta:

> Que alteração é provável e que preparação deve ocorrer antes dela?

Exemplo:

- homeostase: aumentar a ventilação quando o dióxido de carbono já subiu
- alostase: aumentar a ventilação antes de uma atividade física previsível

Na prática, os dois processos estão relacionados. A distinção é conceitual.

2.4 O corpo como sistema parcialmente observável

O estado fisiológico completo do organismo não é diretamente acessível ao cérebro.

Defina um estado latente:

$$
x_t
$$

Esse estado inclui variáveis como:

- energia disponível
- hidratação
- temperatura
- pressão circulatória
- estado inflamatório
- demanda metabólica

O cérebro recebe sinais corporais incompletos:

$$
y_t
$$

O sinal observado pode ser modelado por:

$$
y_t=h(x_t)+\varepsilon_t
$$

Em que:

- $h$ é a função que transforma o estado corporal em sinais observáveis
- $\varepsilon_t$ é o ruído de medição

O cérebro precisa estimar $x_t$ a partir de $y_t$, de previsões anteriores e do contexto.

2.5 Atualização bayesiana do estado corporal

Suponha que o cérebro mantenha uma distribuição sobre o estado fisiológico:

$$
P(x_t \mid y_{1:t})
$$

Depois de receber um novo sinal $y_t$, atualiza essa distribuição:

$$
P(x_t \mid y_{1:t}) \propto P(y_t \mid x_t)P(x_t \mid y_{1:t-1})
$$

Em que:

- $P(x_t \mid y_{1:t-1})$ é a crença anterior
- $P(y_t \mid x_t)$ é a verossimilhança do sinal
- $P(x_t \mid y_{1:t})$ é a crença atualizada

Essa formalização não afirma que o cérebro executa literalmente uma fórmula simbólica. Ela representa uma estrutura normativa para inferência sob incerteza.

2.6 Previsão e erro de previsão

Considere uma previsão do sinal corporal:

$$
\hat{y}_t=E[y_t \mid \text{modelo, contexto}]
$$

O erro de previsão é:

$$
\delta_t=y_t-\hat{y}_t
$$

Se:

$$
\delta_t\approx 0
$$

o sinal observado é compatível com a previsão.

Se:

$$
|\delta_t|
$$

é grande, existe discrepância entre o sinal previsto e o sinal recebido.

Em modelos de processamento preditivo, o cérebro não responde apenas ao sinal. Ele responde ao sinal ponderado pela sua precisão estimada.

Defina a precisão como o inverso da variância:

$$
\Pi_t=\frac{1}{\operatorname{Var}(\varepsilon_t)}
$$

Um erro com alta precisão recebe maior peso na atualização do modelo.

Uma forma simplificada de atualização é:

$$
\Delta\mu_t=\eta\Pi_t\delta_t
$$

Em que:

- $\mu_t$ é a estimativa do estado
- $\eta$ é uma taxa de aprendizagem
- $\Pi_t$ é a precisão atribuída ao erro
- $\delta_t$ é o erro de previsão

Esse modelo mostra por que o mesmo sinal corporal pode produzir interpretações diferentes em contextos distintos.

2.7 Exemplo: frequência cardíaca elevada

Considere uma frequência cardíaca elevada.

O sinal interoceptivo pode ser o mesmo em dois contextos:

- após corrida
- durante uma situação percebida como ameaça

O cérebro utiliza contexto, memória e previsão para inferir a causa provável.

Formalmente, a hipótese $H$ pode representar a causa do sinal:

- $H_1$: esforço físico
- $H_2$: ameaça
- $H_3$: alteração fisiológica inesperada

A atualização é:

$$
P(H_i \mid y, \text{contexto}) \propto P(y \mid H_i, \text{contexto})P(H_i \mid \text{contexto})
$$

O mesmo aumento de frequência cardíaca pode ser interpretado como esforço normal ou como perigo, dependendo dos antecedentes e do contexto.

A experiência subjetiva não é produzida pelo sinal isolado. Ela depende da inferência sobre a origem e o significado do sinal.

2.8 Relação com decisão

A estimativa do estado corporal modifica a avaliação de ações.

Considere duas ações:

- $a_1$: continuar a atividade
- $a_2$: interromper e buscar recuperação

A utilidade esperada depende do estado estimado:

$$
EU(a)=\sum_x P(x_t=x \mid y_{1:t})U(a,x)
$$

Se a distribuição posterior atribui maior probabilidade a um estado de déficit energético ou risco fisiológico, a ação de interromper pode ganhar valor esperado.

Esse mecanismo conecta:

$$
\text{interocepção} \rightarrow \text{estimativa de estado} \rightarrow \text{avaliação de ação} \rightarrow \text{comportamento}
$$

A decisão não depende apenas de sinais externos. O estado corporal estimado participa da escolha.

2.9 Aplicação à aprendizagem e ao trading

A interocepção também pode alterar decisões cognitivas e financeiras.

Durante uma sequência de perdas, podem ocorrer:

- aumento de frequência cardíaca
- tensão muscular
- alterações respiratórias
- sensação de urgência
- redução da tolerância à espera

O sinal corporal é evidência de um estado fisiológico. Ele não identifica sozinho a causa da situação.

Uma interpretação possível é:

$$
\text{ativação corporal} \rightarrow \text{ameaça} \rightarrow \text{necessidade de ação imediata}
$$

Outra interpretação é:

$$
\text{ativação corporal} \rightarrow \text{esforço e atenção} \rightarrow \text{continuidade controlada}
$$

O erro ocorre quando a sensação é tratada como prova direta sobre o mercado.

A frequência cardíaca elevada não demonstra que o preço irá reverter. Ela informa que o organismo está em determinado estado.

A decisão adequada exige separar:

- evidência corporal
- hipótese sobre a causa
- modelo probabilístico do mercado
- regra de ação

2.10 Exemplo quantitativo simples

Suponha duas hipóteses para uma sensação de falta de ar:

- $H_1$: esforço físico
- $H_2$: ameaça fisiológica

Antes do sinal:

$$
P(H_1)=0,70
$$
$$
P(H_2)=0,30
$$

O sinal observado $y$ é mais provável sob $H_2$:

$$
P(y \mid H_1)=0,20
$$
$$
P(y \mid H_2)=0,80
$$

Pela regra de Bayes:

$$
P(H_2 \mid y)=\frac{P(y \mid H_2)P(H_2)}{P(y \mid H_1)P(H_1)+P(y \mid H_2)P(H_2)}
$$

Substituindo:

$$
P(H_2 \mid y)=\frac{0,80\times 0,30}{0,20\times 0,70+0,80\times 0,30}
$$
$$
P(H_2 \mid y)=\frac{0,24}{0,14+0,24}=\frac{0,24}{0,38}\approx 0,632
$$

O sinal aumenta a probabilidade posterior de $H_2$ de 30% para aproximadamente 63,2%.

Esse cálculo não diagnostica a causa real. Ele mostra como uma evidência pode alterar uma hipótese.

2.11 Limites e erros comuns

Confundir conectividade com causalidade

fMRI de repouso identifica correlação temporal entre sinais BOLD. Não prova que uma região controla outra.

Tratar interocepção como percepção consciente

Muitos processos interoceptivos não chegam à consciência. A consciência é uma etapa possível, não uma condição necessária.

Interpretar qualquer sensação corporal como informação sobre o mundo externo

Um estado corporal pode informar sobre o organismo e ainda ser ambíguo quanto à causa externa.

Usar “o cérebro prevê” como explicação completa

A ideia de previsão precisa ser vinculada a um modelo, a variáveis observáveis e a hipóteses testáveis.

Confundir alostase com ausência de erro fisiológico

A alostase envolve previsão e regulação. Ela não garante que as previsões estejam corretas ou que os custos fisiológicos sejam baixos.

Generalizar resultados de adultos saudáveis

A arquitetura observada pode variar em doença, trauma, envelhecimento e estados de estresse prolongado.

Ignorar precisão e contexto

O mesmo sinal pode receber pesos diferentes conforme a confiança atribuída à medida, a situação e a história do organismo.

2.12 Evidência, hipótese, modelo e interpretação

Evidência empírica: padrões de conectividade funcional observados em 90 participantes por fMRI de 7 tesla, com correspondência superior a 96% em relação às conexões anatômicas descritas em estudos de rastreamento animal.

Hipótese: o cérebro utiliza um sistema distribuído para modelar o estado interno e antecipar demandas fisiológicas.

Modelo: a atualização probabilística do estado corporal:

$$
P(x_t \mid y_{1:t}) \propto P(y_t \mid x_t)P(x_t \mid y_{1:t-1})
$$

Interpretação filosófica: a experiência corporal pode ser entendida como uma inferência situada sobre o organismo. Essa interpretação não significa que toda experiência seja uma construção arbitrária ou que os sinais corporais sejam irreais.

2.13 Perguntas de revisão

1. Qual é a diferença entre homeostase e alostase?

A homeostase enfatiza a correção de desvios para manter variáveis fisiológicas em determinada faixa. A alostase enfatiza a antecipação de demandas e a preparação coordenada do organismo antes que o desvio ocorra.

2. Por que o mesmo sinal corporal pode produzir experiências diferentes?

Porque a interpretação depende da hipótese sobre a causa do sinal, do contexto, da memória e da precisão atribuída à evidência.

Formalmente:

$$
P(H \mid y, \text{contexto})
$$

pode variar mesmo quando $y$ permanece igual.

3. O que a fMRI de repouso permite concluir?

Ela permite identificar correlações funcionais entre regiões. Não permite concluir, sozinha, que uma região causa a atividade de outra ou que determinada conexão produz uma experiência psicológica específica.

Síntese da sessão

A interocepção envolve a representação do estado interno do organismo. A alostase envolve a regulação antecipatória desse estado.

Um esquema útil é:

$$
\text{estado corporal latente} \rightarrow \text{sinais interoceptivos} \rightarrow \text{inferência} \rightarrow \text{regulação}
$$

O cérebro não recebe uma descrição completa e transparente do corpo. Ele estima estados internos a partir de sinais incompletos, previsões e contexto.

Essa estrutura tem consequências para a decisão. Sensações corporais fornecem evidência sobre o estado do organismo, mas não constituem prova direta sobre o ambiente externo. Em situações de risco, aprendizagem ou trading, a análise precisa separar o sinal corporal, a hipótese causal e a regra de ação.

Artigo recomendado

Zhang, J. et al. (2025). Cortical and subcortical mapping of the human allostatic–interoceptive system using 7 Tesla fMRI. Nature Neuroscience, 28, 2380–2391. Texto integral aberto. [Nature +1]
