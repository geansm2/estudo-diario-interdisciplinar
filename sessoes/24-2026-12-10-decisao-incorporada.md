---
sessao: 24
data: 2026-12-10
titulo: "Decisão incorporada: quando a ação modifica a própria decisão"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada; fórmulas reconstruídas em LaTeX; links de citação sem URL, DOIs preservados no texto."
---

# Sessão de estudo 24

## Tema

Decisão incorporada: quando a ação modifica a própria decisão

Campo principal: decisão sob incerteza.

Conexões: funcionamento da mente, neurociência, sistemas complexos, inferência ativa e controle motor.

## 1. Artigo para leitura

### Referência

Título: Embodied decisions as active inference

Autores: Matteo Priorelli, Ivilin Peev Stoianov e Giovanni Pezzulo

Periódico: PLOS Computational Biology, volume 21, número 6, artigo e1013180

Data de publicação: 18 de junho de 2025

Texto integral em acesso aberto: PLOS Computational Biology

DOI: 10.1371/journal.pcbi.1013180

O artigo é uma pesquisa computacional revisada por pares. O texto integral está disponível legalmente em acesso aberto. Os autores também disponibilizam o código do modelo em repositório público. [PLOS]

### Problema de pesquisa

Grande parte dos modelos clássicos de decisão assume uma sequência relativamente linear:

$$
\text{percepção} \rightarrow \text{acúmulo de evidência} \rightarrow \text{decisão} \rightarrow \text{ação}
$$

Esse modelo descreve bem tarefas de laboratório nas quais a ação ocorre depois da escolha e o custo motor é pequeno.

Em ambientes reais, a ação começa antes de a decisão estar completamente resolvida. Um animal pode iniciar uma perseguição antes de determinar com certeza qual alvo seguirá. Uma pessoa pode começar a caminhar em direção a uma saída e mudar de direção quando recebe nova informação.

O artigo investiga se decisões desse tipo podem ser explicadas por um modelo de inferência ativa, no qual percepção e ação são processos acoplados.

### Método

Os autores construíram um modelo computacional híbrido para uma tarefa de escolha entre dois alvos.

O agente controlava um braço com três graus de liberdade e precisava alcançar o alvo que receberia a maior quantidade de pistas visuais. As pistas apareciam sequencialmente ao longo do tempo.

A tarefa incluía três condições:

- congruente, quando as primeiras pistas favoreciam o alvo correto
- incongruente, quando as primeiras pistas favoreciam o alvo incorreto
- neutra, quando as primeiras pistas eram equilibradas

O modelo combinava quatro processos:

- acumulação de evidência
- planejamento motor
- inferência sobre o movimento em curso
- aprendizagem estatística entre tentativas

A ação era iniciada antes da chegada de toda a evidência. A trajetória motora podia retornar ao sistema decisório e alterar a crença sobre qual alvo era correto. [PLOS]

### Resultados principais

O modelo reproduziu três características observadas em estudos de decisões incorporadas:

- movimento e deliberação ocorrem em paralelo
- a trajetória pode mudar quando novas evidências aparecem
- a dinâmica do movimento pode influenciar a própria decisão

Na condição incongruente, o agente frequentemente iniciou o movimento em direção ao alvo incorreto e depois alterou sua trajetória.

A incerteza foi estimada pela máxima distância da trajetória em relação ao caminho ideal até o alvo correto. O desvio foi maior nas tentativas incongruentes, intermediário nas neutras e menor nas congruentes:

- incongruente: média de 125,97
- neutra: média de 88,19
- congruente: média de 56,64

As diferenças foram estatisticamente significativas nas comparações apresentadas pelos autores. [PLOS]

O modelo também reproduziu um compromisso entre:

- iniciar a ação rapidamente
- esperar mais evidência para aumentar a precisão

A estratégia mais conservadora reduz erros, mas aumenta o risco de perder oportunidades. A estratégia mais rápida reduz atraso, mas aumenta a possibilidade de agir com informação insuficiente.

### Argumento central

A ação não é apenas o resultado final de uma decisão. Em determinadas tarefas, a ação fornece informação adicional sobre o próprio estado decisório.

A estrutura é:

$$
\text{evidência} \rightarrow \text{crença} \rightarrow \text{plano motor} \rightarrow \text{trajetória} \rightarrow \text{nova evidência sobre a crença}
$$

O modelo descreve uma decisão como um ciclo contínuo entre inferência e controle.

### Limitações

O estudo é baseado em simulações computacionais. O modelo reproduz padrões comportamentais, mas não demonstra que o cérebro implemente exatamente os mesmos cálculos.

A tarefa é simplificada. Ela utiliza dois alvos, pistas discretas e um ambiente controlado. Decisões naturais envolvem múltiplos objetivos, custos sociais, memória e incerteza estrutural.

O modelo usa a estrutura formal da inferência ativa. A adequação do princípio de minimização de energia livre para todos os processos cognitivos permanece uma questão teórica e empírica.

A relação entre os parâmetros do modelo e variáveis neurofisiológicas específicas não é estabelecida diretamente.

O artigo mostra que a arquitetura é suficiente para gerar determinados padrões. Isso não prova que seja necessária nem que seja a única explicação possível.

### Classificação epistemológica

Evidência empírica indireta: estudos anteriores mostram que trajetórias motoras revelam deliberação em curso e que custos motores influenciam decisões. O artigo reproduz esses padrões por simulação. [PLOS]

Hipótese: decisão e ação podem ser processos simultâneos e mutuamente influentes.

Modelo: uma arquitetura de inferência ativa com variáveis discretas para a escolha e variáveis contínuas para a trajetória motora.

Interpretação filosófica: o agente não decide primeiro e age depois em todos os contextos. Em algumas situações, decidir é uma atividade corporal que se desenvolve no tempo.

## 2. Aula: decisão incorporada e inferência ativa

### Objetivo de aprendizagem

Ao final da sessão, você deverá ser capaz de:

1. distinguir modelos seriais e modelos contínuos de decisão
2. definir decisão incorporada
3. explicar como uma ação pode fornecer informação sobre a própria decisão
4. formalizar o compromisso entre precisão e velocidade
5. aplicar o conceito a estudo, análise de dados e trading

## 3. Pré-requisitos

São úteis:

- probabilidade condicional
- atualização bayesiana
- valor esperado
- noção de sistema dinâmico
- controle por retroalimentação
- acumulação de evidência

A formalização completa da inferência ativa exige álgebra linear, teoria da probabilidade e otimização variacional. A sessão usa apenas a versão conceitual e uma formulação simplificada.

## 4. Modelo serial de decisão

No modelo serial tradicional, uma variável de evidência $x_t$ acumula informação ao longo do tempo:

$$
x_{t+1} = x_t + \delta_t
$$

onde $\delta_t$ representa a contribuição da nova evidência.

A decisão ocorre quando $x_t$ alcança um limiar:

$$
x_t \geq \theta_A
$$

ou:

$$
x_t \leq \theta_B
$$

O agente decide primeiro. A ação começa depois.

Esse modelo é útil quando:

- a ação não interfere na coleta de informação
- o custo motor é pequeno
- as alternativas são fixas
- a decisão pode ser adiada sem grande prejuízo

## 5. Decisão incorporada

Uma decisão incorporada é aquela em que o estado corporal, a ação em curso ou o custo motor afetam a escolha enquanto ela ainda está sendo formada.

A decisão não é apenas uma função da evidência externa:

$$
a_t = g(E_t)
$$

Ela também depende do estado corporal e do custo da ação:

$$
a_t = g(E_t, m_t, c_t)
$$

onde:

- $E_t$ é a evidência disponível
- $m_t$ é o estado motor
- $c_t$ é o custo associado à ação ou à mudança de ação

A ação passa a influenciar a decisão:

$$
E_{t+1} = E_t + h(m_t)
$$
$$
m_{t+1} = f(m_t, a_t, E_t)
$$

O sistema torna-se circular.

## 6. O ciclo percepção-ação

Uma representação simples é:

$$
\text{observação} \rightarrow \text{crença} \rightarrow \text{ação parcial} \rightarrow \text{nova observação} \rightarrow \text{crença revisada}
$$

A ação parcial pode:

- revelar novas informações
- reduzir a distância até um alvo
- aumentar o custo de mudar de direção
- alterar o conjunto de ações disponíveis
- criar urgência temporal

A ação deixa de ser uma variável exógena. Ela modifica o estado futuro do problema.

## 7. Inferência ativa em termos simples

Na inferência ativa, o agente mantém crenças sobre estados ocultos do ambiente.

Considere dois alvos:

$$
S \in \{L, R\}
$$

O agente mantém:

$$
q_t(S)
$$

que representa a probabilidade subjetiva de cada alvo ser o correto.

Ao observar uma nova pista $o_t$, a crença é atualizada por uma regra bayesiana:

$$
q_{t+1}(S) \propto P(o_t \mid S)\, q_t(S)
$$

O agente também mantém uma previsão sobre ações:

$$
P(a_t \mid S)
$$

Se a mão já está se movendo para a direita, essa trajetória fornece informação sobre o estado interno da decisão. A ação pode funcionar como um tipo de observação do próprio processo decisório.

Uma formulação simplificada é:

$$
q_{t+1}(S) \propto P(o_t \mid S)\, P(m_t \mid S)\, q_t(S)
$$

onde:

- $P(o_t \mid S)$ representa evidência sensorial
- $P(m_t \mid S)$ representa compatibilidade entre o movimento e o estado
- $q_t(S)$ é a crença anterior

Se o movimento para a direita é mais provável quando $S = R$, observar esse movimento aumenta a crença em $R$.

## 8. Custo de mudar de ideia

Suponha que o agente esteja se movendo para o alvo $L$, mas novas evidências favoreçam $R$.

A mudança de direção tem custo:

$$
C_{\text{mudança}} > 0
$$

O valor esperado de mudar é:

$$
EV_{\text{mudar}} = P(R \mid E_t) V_R - C_{\text{mudança}}
$$

O valor esperado de continuar é:

$$
EV_{\text{continuar}} = P(L \mid E_t) V_L
$$

A mudança ocorre quando:

$$
EV_{\text{mudar}} > EV_{\text{continuar}}
$$

Quanto maior o custo motor da mudança, maior deve ser a evidência necessária para alterar a trajetória.

Isso explica por que a mesma informação pode produzir decisões diferentes dependendo do estado físico do agente.

## 9. Precisão versus velocidade

Considere uma decisão em que:

- agir rápido produz benefício $B$
- errar produz perda $L$
- esperar aumenta a precisão, mas reduz a oportunidade

O valor de esperar mais tempo pode ser representado por:

$$
EV_{\text{esperar}} = P(\text{acerto após espera}) V - C_{\text{atraso}}
$$

O valor de agir imediatamente pode ser:

$$
EV_{\text{agir}} = P(\text{acerto agora}) V - C_{\text{erro}}
$$

A política ótima depende do equilíbrio entre:

- ganho de informação
- custo temporal
- custo motor
- valor da oportunidade
- reversibilidade da ação

Se a decisão for facilmente reversível, pode ser racional agir cedo.

Se a ação for difícil de reverter, pode ser racional esperar.

## 10. Relação com controle por retroalimentação

Em controle, o sistema compara um estado desejado com o estado atual e ajusta a ação.

Uma forma simplificada é:

$$
u_t = k(r - x_t)
$$

onde:

- $r$ é o estado desejado
- $x_t$ é o estado atual
- $u_t$ é o comando
- $k$ é o ganho de controle

Em decisões incorporadas, o alvo não é apenas uma posição física. Pode ser uma hipótese sobre o ambiente.

A trajetória é ajustada conforme:

$$
\text{erro decisório} = \text{estado desejado} - \text{estado atual}
$$

Se o agente se aproxima do alvo errado, a nova evidência aumenta o erro e desencadeia correção.

A diferença é que o estado desejado também pode mudar. O sistema não controla somente o corpo. Ele atualiza a própria representação do objetivo.

## 11. Exemplo numérico

Considere dois alvos com probabilidades iniciais:

$$
P(L) = 0,5
$$
$$
P(R) = 0,5
$$

O agente observa uma pista $o_1$:

$$
P(o_1 \mid L) = 0,8
$$
$$
P(o_1 \mid R) = 0,2
$$

A posteriori:

$$
P(L \mid o_1) = \frac{0,8 \cdot 0,5}{0,8 \cdot 0,5 + 0,2 \cdot 0,5} = 0,8
$$

O agente começa a mover-se para $L$.

Depois, observa uma nova pista $o_2$:

$$
P(o_2 \mid L) = 0,2
$$
$$
P(o_2 \mid R) = 0,8
$$

Sem considerar custo motor, a nova evidência favorece $R$.

A atualização pode inverter a crença. Porém, se a mudança de direção tiver custo elevado, a política pode continuar em direção a $L$, caso:

$$
EV_{\text{continuar}} > EV_{\text{mudar}}
$$

A ação final não depende apenas da probabilidade posterior. Depende também da trajetória já iniciada.

## 12. Aplicação ao estudo

O estudo pode ser tratado como uma decisão incorporada quando a recuperação ativa começa antes de o estudante ter certeza de que compreendeu o conteúdo.

A sequência é:

$$
\text{leitura} \rightarrow \text{tentativa de explicação} \rightarrow \text{detecção de lacunas} \rightarrow \text{revisão}
$$

A tentativa de explicar não ocorre depois de uma compreensão completa. Ela produz informação sobre a qualidade do próprio modelo mental.

Um estudante que espera sentir domínio absoluto antes de resolver exercícios pode atrasar a obtenção de evidência diagnóstica.

Uma estratégia mais eficiente é começar uma ação reversível cedo:

- formular uma explicação
- resolver um problema
- verificar o erro
- alterar o modelo mental
- repetir em contexto novo

A ação de tentar responder funciona como instrumento de medição da própria compreensão.

## 13. Aplicação ao trading

No trading, a decisão raramente ocorre em um único instante.

O trader observa:

- preço
- fluxo
- volume
- volatilidade
- estrutura
- localização

Depois, inicia uma ação:

- prepara a ordem
- entra parcialmente
- move o stop
- reduz posição
- abandona a entrada
- reverte a operação

A ação altera o estado do problema.

Se uma entrada parcial é executada, o trader passa a enfrentar:

- exposição financeira
- custo de saída
- risco de execução
- pressão psicológica
- informação adicional gerada pelo comportamento do preço

O estado decisório após a entrada não é igual ao estado anterior.

Uma representação simplificada é:

$$
\text{crença inicial} \rightarrow \text{entrada} \rightarrow \text{exposição} \rightarrow \text{nova leitura} \rightarrow \text{ajuste}
$$

O erro operacional é tratar a decisão como se a entrada não tivesse mudado o problema.

A política deveria definir previamente:

- qual evidência autoriza entrar
- qual evidência invalida a hipótese
- qual custo máximo de permanecer
- em que condições a redução de posição é racional
- quando uma mudança de direção representa atualização válida e quando representa reação emocional

O princípio geral é:

$$
\text{ação parcial altera o espaço de decisão seguinte}
$$

## 14. Limites e erros comuns

### Confundir ação com evidência independente

O movimento do agente pode refletir a própria crença anterior. Ele não é uma observação independente do ambiente.

### Tratar toda ação inicial como compromisso irreversível

Algumas ações são exploratórias e reversíveis. Outras criam custos que restringem decisões futuras.

### Ignorar custo de oportunidade

Esperar mais informação pode reduzir o erro, mas também pode fazer a oportunidade desaparecer.

### Interpretar mudança de trajetória como irracionalidade

Mudar de ideia pode ser racional quando novas evidências superam o custo da mudança.

### Confundir persistência com disciplina

Continuar em uma ação pode refletir custo de reversão, mas também pode refletir apego a uma hipótese errada.

### Transferir o modelo diretamente para o comportamento humano

O modelo mostra uma possibilidade computacional. Ele não prova que as pessoas calculam explicitamente probabilidades ou energia livre.

### Tratar uma ação parcial como confirmação

Começar a agir não prova que a hipótese está correta. Pode apenas refletir urgência, hábito ou limitação motora.

## 15. Diferenciação epistemológica

Evidência empírica: estudos anteriores mostram que movimentos e custos motores podem revelar e modificar decisões em curso. O artigo reproduz esses efeitos em um modelo computacional. [PLOS]

Hipótese: percepção e ação são processos acoplados em decisões que ocorrem em ambientes dinâmicos.

Modelo: um sistema de inferência ativa que combina estados discretos de escolha e estados contínuos de movimento.

Interpretação filosófica: o agente não é um observador passivo que decide sobre um mundo pronto. Ele altera o problema enquanto age nele.

## 16. Perguntas de revisão

### 1. Qual é a diferença entre um modelo serial e um modelo incorporado de decisão?

No modelo serial, a evidência é acumulada, a decisão é tomada e a ação ocorre depois.

No modelo incorporado, a ação pode começar antes do fim da deliberação e alterar a coleta de informação, o custo das alternativas e a própria decisão.

### 2. Por que o movimento pode funcionar como informação sobre a decisão?

Porque a trajetória motora depende das crenças e intenções do agente. Observar o movimento permite inferir qual hipótese está sendo favorecida internamente.

Essa informação não é necessariamente independente da evidência externa. Ela revela o estado do sistema decisório.

### 3. Por que aumentar o custo de mudar de direção exige evidência mais forte?

Porque a alternativa de mudar passa a incluir uma perda adicional:

$$
EV_{\text{mudar}} = \text{valor esperado da nova ação} - \text{custo da mudança}
$$

Quanto maior o custo, maior deve ser o ganho esperado da alternativa para justificar a reversão.

## 17. Exercício de aplicação

Considere uma decisão com dois alvos.

A crença atual é:

$$
P(L) = 0,7
$$
$$
P(R) = 0,3
$$

O valor de acertar é:

$$
V = 100
$$

O custo de mudar de trajetória é:

$$
C_{\text{mudança}} = 15
$$

A nova evidência aumenta a probabilidade de $R$ para 0,65.

Calcule os valores aproximados:

$$
EV_{\text{continuar}} = 0,35 \cdot 100 = 35
$$
$$
EV_{\text{mudar}} = 0,65 \cdot 100 - 15 = 50
$$

Como:

$$
50 > 35
$$

a mudança é racional nesse exemplo.

Se o custo de mudança fosse 40:

$$
EV_{\text{mudar}} = 65 - 40 = 25
$$

Nesse caso:

$$
25 < 35
$$

Continuar poderia ser racional, mesmo com a nova evidência favorecendo $R$.

A decisão depende da combinação entre probabilidade e custo de ação.

## 18. Síntese final

O artigo estudado apresenta um modelo de decisão em que percepção e ação são processos simultâneos.

A ação começa antes de a evidência estar completa. A trajetória motora pode ser alterada por novas informações. O custo de mudar de direção interfere na decisão. A escolha final resulta de um ciclo de inferência e controle, não de uma sequência estritamente linear. [PLOS]

A formalização central é:

$$
\text{decisão} = f(\text{evidência}, \text{estado corporal}, \text{custo da ação}, \text{tempo})
$$

A consequência prática é que agir muda o problema.

No estudo, tentar explicar um conceito produz informação sobre a própria compreensão.

No trading, entrar em uma posição altera exposição, custo de saída e pressão decisória.

Em sistemas complexos, a distinção entre observar e agir é útil para análise, mas não descreve todos os ambientes reais. Em muitos casos, o agente transforma o ambiente enquanto tenta compreendê-lo.

## Histórico atualizado

Sessão 24:

- Tópico: decisão incorporada, inferência ativa e acoplamento percepção-ação
- Artigo: Priorelli, Stoianov e Pezzulo, 2025
- Campo principal: decisão sob incerteza
- Conexões: neurociência, sistemas complexos, controle por retroalimentação e cognição incorporada
- Artigo em acesso aberto: PLOS Computational Biology
