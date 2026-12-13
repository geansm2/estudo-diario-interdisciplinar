---
sessao: 12
data: 2026-11-27
titulo: "Incerteza moral, ansiedade e ilusão de controle"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada a partir da mensagem inteira carregada na página; fórmulas reconstruídas em LaTeX; links de citação sem URL."
---

Sessão de estudo 12: incerteza moral, ansiedade e ilusão de controle

Campo principal: integração filosófica e decisão sob incerteza
Conexões: economia comportamental, psicologia social, teoria da decisão e epistemologia prática
Nível: MBA ou pós-graduação

As sessões anteriores abordaram calibração probabilística, inferência causal, risco de cauda, desconto temporal, calibração metacognitiva e difusão em redes. Hoje o foco é a relação entre incerteza factual, comportamento moral e percepção de controle.

1. Artigo para leitura

Título: People Are More Moral in Uncertain Environments
Autores: Yiting Chen e Songfa Zhong
Periódico: Econometrica, volume 93, número 2, páginas 439–462
Data de publicação: 29 de março de 2025
Tipo: artigo de pesquisa experimental, revisado por pares
Acesso: texto integral aberto
Texto completo: Ler o artigo na Wiley [Wiley Online Library]

DOI: 10.3982/ECTA20574 [Wiley Online Library]

Problema de pesquisa

Modelos tradicionais de decisão sob incerteza pressupõem que as pessoas avaliam os resultados possíveis, ponderam suas probabilidades e escolhem a alternativa com maior valor esperado ou utilidade esperada.

O artigo examina se a incerteza altera o comportamento moral. A pergunta é se as pessoas agem de forma diferente quando o resultado financeiro é incerto em comparação com situações em que o resultado já é determinado.

Método

O estudo combina um experimento principal com cinco experimentos adicionais.

No experimento principal, 107 estudantes universitários chineses participaram de um jogo de dados modificado. Os participantes recebiam uma loteria com resultado alto ou baixo. Depois escolhiam mentalmente um número e descobriam que uma das seis opções concedia um pagamento adicional. Eles precisavam informar o número escolhido. Relatar a opção mais lucrativa podia indicar mentira.

O desenho comparou ambientes incertos com situações determinísticas equivalentes. Os autores também alteraram a intensidade da preocupação moral, o agente afetado pela incerteza e o tipo de resultado financeiro. [Wiley Online Library]

Resultados e argumento

No experimento principal, os participantes mentiram menos sob incerteza do que sob certeza. A proporção de relatos que indicavam obtenção do pagamento adicional foi de 59,1% no ambiente incerto, contra 74,8% e 78,2% nos ambientes determinísticos comparáveis. O efeito foi maior quando a diferença entre o resultado alto e o resultado baixo era maior. [Wiley Online Library]

Os autores interpretam o resultado por meio de dois mecanismos.

O primeiro é a ansiedade associada à incerteza. A pessoa pode agir moralmente para obter uma sensação de controle ou para acreditar que seu comportamento ajudará a produzir um resultado favorável.

O segundo é a complexidade cognitiva. Situações incertas exigem raciocínio sobre contingências, probabilidades e resultados possíveis. A dificuldade de integrar essas informações pode produzir escolhas que violam o princípio de dominância.

O efeito foi menor quando a dimensão moral era mais fraca ou quando a incerteza recaía sobre outra pessoa em vez do próprio participante. O padrão também apareceu em tarefas de compartilhamento e em condições envolvendo perdas. [Wiley Online Library]

Limitações

A mentira não foi observada diretamente em cada participante. Ela foi inferida a partir da frequência agregada de relatos incompatíveis com a honestidade perfeita.

A amostra principal foi composta por estudantes universitários chineses. Os resultados podem depender da população, do contexto cultural e do desenho experimental.

Os autores propõem ansiedade, complexidade e percepção de controle como mecanismos possíveis. O desenho experimental não identifica de forma definitiva qual mecanismo explica toda a diferença observada.

O resultado mostra uma alteração comportamental sob incerteza. Ele não demonstra que as pessoas acreditem conscientemente que agir moralmente modifica uma loteria aleatória.

2. Aula: incerteza empírica, incerteza normativa e ilusão de controle

Objetivo de aprendizagem

Ao final da aula, você deverá ser capaz de:

- distinguir incerteza sobre fatos de incerteza sobre valores
- explicar o princípio de dominância
- formalizar uma decisão moral sob incerteza
- diferenciar controle causal de sensação subjetiva de controle
- avaliar criticamente explicações comportamentais para decisões morais

2.1 Pré-requisitos

São necessários:

- probabilidade condicional
- valor esperado
- teoria da decisão
- distinção entre fatos e valores
- noções de causalidade

2.2 O que é incerteza?

Incerteza é uma situação em que o agente não conhece com precisão o estado relevante do mundo, o resultado futuro ou a avaliação normativa aplicável.

É útil separar três formas de incerteza.

Incerteza factual

Refere-se ao que ocorreu ou ocorrerá.

Exemplo:

Não sei se o mercado atingirá o alvo antes do stop.

Formalmente, existe incerteza sobre um estado $S$:

$$
P(S=s)
$$

Incerteza causal

Refere-se ao efeito de uma ação.

Exemplo:

Não sei se reduzir o tamanho da posição diminuirá a probabilidade de violar o limite de perda.

A questão é contrafactual:

$$
Y(a)
$$

Qual seria o resultado se a ação $a$ fosse adotada?

Incerteza normativa

Refere-se ao que deve ser feito ou ao valor moral de uma ação.

Exemplo:

Não sei se é moralmente aceitável maximizar meu ganho quando o custo é distribuído entre outras pessoas.

A incerteza normativa não é resolvida apenas por mais dados empíricos. Ela exige uma teoria ou um critério de avaliação.

2.3 Valor esperado e decisão moral

Considere duas ações:

- $a_M$: ação moralmente recomendada
- $a_S$: ação egoísta ou moralmente questionável

Considere dois estados do mundo:

- $H$: resultado alto
- $L$: resultado baixo

Se o estado é incerto, a utilidade esperada de uma ação $a$ é:

$$
EU(a)=P(H)U(a,H)+P(L)U(a,L)
$$

Em um modelo consequencialista simples, a escolha seria:

$$
a^*=\arg\max_a EU(a)
$$

Nesse modelo, se a ação egoísta oferece maior utilidade em cada estado, ela deveria ser escolhida tanto sob certeza quanto sob incerteza.

Essa conclusão decorre do princípio de dominância.

2.4 Princípio de dominância

A ação $a$ domina a ação $b$ quando:

$$
U(a,s)\geq U(b,s)
$$

para todo estado $s$, e existe pelo menos um estado em que:

$$
U(a,s)>U(b,s)
$$

Se $a$ domina $b$, modelos tradicionais de decisão recomendam $a$, independentemente das probabilidades dos estados.

Considere:

| Ação | Estado alto | Estado baixo |
|---|---|---|
| Ação egoísta | 110 | 60 |
| Ação moral | 106 | 56 |

A ação egoísta produz utilidade maior nos dois estados. Ela domina a ação moral.

Se as duas ações preservam a mesma relação de resultados sob certeza e incerteza, a preferência deveria permanecer igual.

O artigo encontra situações em que os participantes se comportam como se a dominância não determinasse a escolha. Sob incerteza, a ação moral é escolhida com maior frequência.

2.5 Um modelo comportamental alternativo

Suponha que o agente não avalie apenas a utilidade monetária. Ele também atribui valor à sensação de controle.

Podemos escrever:

$$
U(a,s)=M(a,s)+\lambda C(a,s)
$$

Em que:

- $M(a,s)$ é a utilidade material
- $C(a,s)$ é a sensação subjetiva de controle
- $\lambda\geq 0$ mede o peso atribuído ao controle

Se a ação moral aumenta a sensação subjetiva de controle sob incerteza, então:

$$
C(a_M,S)>C(a_S,S)
$$

mesmo que:

$$
M(a_M,S)<M(a_S,S)
$$

A ação moral pode apresentar utilidade total maior:

$$
EU(a_M)>EU(a_S)
$$

O mecanismo não exige que a ação moral altere realmente o estado do mundo. Basta que o agente atribua valor à sensação de controle.

2.6 Controle causal e controle psicológico

É necessário separar dois conceitos.

Controle causal

Uma ação $A$ possui controle causal sobre um resultado $Y$ quando uma intervenção em $A$ altera a distribuição de $Y$:

$$
P(Y\mid do(A=a_1))\neq P(Y\mid do(A=a_0))
$$

Se o resultado é determinado por uma loteria independente da ação moral, então:

$$
P(Y\mid do(A=a_M))=P(Y\mid do(A=a_S))
$$

A ação moral não altera causalmente o resultado da loteria.

Controle psicológico

A pessoa pode sentir que a ação influencia o resultado mesmo quando não existe relação causal.

Esse fenômeno pode ser representado por uma crença subjetiva:

$$
P_{\text{subjetiva}}(Y\mid A=a_M)\neq P_{\text{subjetiva}}(Y\mid A=a_S)
$$

A diferença está na representação mental do agente, não no mecanismo objetivo do mundo.

Essa distinção é central para avaliar explicações de comportamento moral sob incerteza.

2.7 Incerteza e comportamento moral

O artigo sugere que a incerteza pode aumentar a disposição de agir moralmente quando três condições estão presentes:

- o agente enfrenta diretamente a incerteza
- a ação possui significado moral claro
- a diferença entre os resultados possíveis é suficientemente grande para gerar ansiedade

A estrutura pode ser representada por:

$$
\text{incerteza} \rightarrow \text{ansiedade} \rightarrow \text{busca de controle} \rightarrow \text{maior probabilidade de ação moral}
$$

Essa sequência é uma hipótese explicativa. Ela não é uma identidade lógica.

A evidência do estudo é compatível com essa hipótese, mas também pode ser compatível com mecanismos alternativos, como:

- maior atenção ao valor moral
- maior dificuldade de justificar a mentira
- mudança na percepção de responsabilidade
- preferência por uma regra simples em um ambiente complexo
- diferença na interpretação da tarefa

2.8 Exemplo aplicado ao trading

Considere uma decisão sob incerteza:

- $a_1$: respeitar o stop planejado
- $a_2$: ampliar o stop ou adicionar à posição
- $S$: movimento futuro do mercado

O trader pode acreditar que manter a posição aumenta a chance de recuperação, mesmo quando sua estimativa objetiva não sustenta essa crença.

A sensação de controle pode aparecer como:

“Se eu gerenciar ativamente a posição, consigo evitar a perda.”

A relação causal real pode ser diferente:

$$
P(R\mid do(a_1))<P(R\mid do(a_2))
$$

para o evento $R$ de recuperação até o ponto de saída, enquanto o risco de perda extrema aumenta sob $a_2$.

A ação ativa pode produzir mais sensação de controle e menos controle real.

Esse exemplo mostra uma distinção entre:

- controle percebido, associado a ações visíveis e intervenções frequentes
- controle causal, associado à alteração real da distribuição dos resultados

No trading, a incerteza pode induzir uma ação moral, uma ação ritualizada ou uma ação operacional excessiva. O mecanismo psicológico é semelhante quando o agente tenta reduzir ansiedade por meio de comportamento que não altera o processo subjacente.

2.9 Incerteza factual e normativa

Considere uma decisão sobre uma política pública.

Há incerteza factual sobre o efeito de uma medida:

$$
P(Y\mid do(A=a))
$$

Há também incerteza normativa sobre a forma de valorar os resultados:

$$
U(Y)
$$

A decisão depende de ambas:

$$
EU(a)=\sum_y P(Y=y\mid do(A=a))U(y)
$$

Se o agente não sabe qual distribuição é correta, existe incerteza factual.

Se o agente não sabe qual função de utilidade moral adotar, existe incerteza normativa.

Misturar as duas produz erros de raciocínio. Dados empíricos podem atualizar crenças sobre efeitos. Eles não determinam sozinhos a função de valor moral.

2.10 Limites da explicação

A explicação baseada em ansiedade e controle possui limites.

Primeiro, uma ação moral pode ser escolhida por razões normativas conscientes, e não por ansiedade.

Segundo, uma pessoa pode enfrentar incerteza sem apresentar comportamento moral adicional.

Terceiro, o efeito pode depender do tipo de moralidade envolvida. Honestidade, compartilhamento e recusa da ganância não são comportamentos idênticos.

Quarto, uma decisão moral em laboratório contém incentivos e regras artificiais. As consequências no mundo real possuem relações sociais, reputacionais e institucionais mais complexas.

2.11 Erros comuns

Confundir correção moral com eficácia causal

Uma ação pode ser moralmente recomendável sem alterar o resultado incerto.

Interpretar comportamento moral como evidência de crença religiosa

O experimento não demonstra que os participantes acreditavam em karma, justiça cósmica ou intervenção moral no resultado. Essas são interpretações possíveis, não observações diretas.

Tratar o princípio de dominância como descrição universal do comportamento

A dominância é uma propriedade normativa de certos modelos de decisão. As pessoas podem violá-la em situações reais.

Confundir ansiedade com irracionalidade completa

A ansiedade pode alterar a ponderação de objetivos sem eliminar todas as formas de raciocínio.

Inferir que toda incerteza melhora a moralidade

O estudo identifica uma condição específica. O efeito depende do tipo de tarefa, da moralidade envolvida e de quem enfrenta a incerteza.

2.12 Evidência, hipótese, modelo e interpretação

Evidência empírica: os participantes relataram menos frequentemente a opção mais lucrativa em condições incertas do que em condições determinísticas equivalentes.

Hipótese: a ansiedade associada à incerteza aumenta a busca de controle e favorece comportamentos morais.

Modelo: a utilidade total inclui utilidade material e valor subjetivo da sensação de controle:

$$
U(a,s)=M(a,s)+\lambda C(a,s)
$$

Interpretação filosófica: a decisão moral pode ser analisada como conflito entre consequências, regras, responsabilidade e significado da ação. Essa interpretação não é uma conclusão experimental direta.

2.13 Perguntas de revisão

1. O que o princípio de dominância afirma?

Se uma ação produz resultado pelo menos tão bom quanto outra em todos os estados possíveis e resultado melhor em pelo menos um estado, a primeira ação domina a segunda.

Em modelos tradicionais de decisão, a ação dominante deve ser escolhida independentemente das probabilidades.

2. Como uma pessoa pode sentir controle sem possuir controle causal?

Ela pode acreditar que sua ação altera a distribuição dos resultados, mesmo quando:

$$
P(Y\mid do(A=a_1))=P(Y\mid do(A=a_0))
$$

A sensação de controle é uma propriedade da representação subjetiva do agente. O controle causal é uma propriedade do mecanismo do mundo.

3. Por que é necessário distinguir incerteza factual de incerteza normativa?

Porque fatos e valores ocupam funções diferentes na decisão. A incerteza factual afeta as probabilidades dos resultados. A incerteza normativa afeta a avaliação desses resultados. Mais dados podem reduzir a primeira sem resolver a segunda.

Síntese da sessão

A incerteza pode alterar o comportamento moral mesmo quando as consequências objetivas das ações permanecem iguais.

O artigo analisado encontrou menor frequência de mentira em ambientes incertos. Os autores propõem que ansiedade, complexidade e busca de controle ajudam a explicar o padrão.

A estrutura conceitual da sessão é:

$$
\text{incerteza factual} \neq \text{incerteza normativa}
$$

e:

$$
\text{controle percebido} \neq \text{controle causal}
$$

Essa distinção é útil em decisões éticas, políticas públicas, aprendizagem e trading. Uma ação pode gerar sensação de controle sem alterar o processo gerador dos resultados. Uma ação pode ser moralmente recomendável sem produzir vantagem material imediata. A análise adequada exige separar evidência, hipótese, modelo e interpretação normativa.

Artigo recomendado

Chen, Y., & Zhong, S. (2025). People Are More Moral in Uncertain Environments. Econometrica, 93(2), 439–462. Texto integral aberto. [Wiley Online Library]
