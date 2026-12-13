---
sessao: 25
data: 2026-12-11
titulo: "Normas sociais, escassez percebida e cooperação em dilemas coletivos"
fonte: "ChatGPT — Estudo diário interdisciplinar"
extraido_em: 2026-12-13
nota_de_fidelidade: "Extraído pela aba logada e desembrulhado de JSON; fórmulas reconstruídas em LaTeX; links de citação sem URL, DOIs preservados no texto."
---

# Sessão de estudo 25

## Tema

Normas sociais, escassez percebida e cooperação em dilemas coletivos

Campo principal: comportamento e ambiente.

Conexões: economia comportamental, psicologia social, teoria dos jogos e decisão sob incerteza.

## 1. Artigo para leitura

### Referência

Título: Scarcity and Cooperation: The Modulation of Social Norms

Autores: Qiuling Luo, Changjin Qiu, Sihan Dong, Ronghui Tang e Chunhua Kang

Periódico: Behavioral Sciences, volume 15, número 7, artigo 913

Data de publicação: 4 de julho de 2025

Texto integral em acesso aberto: MDPI

Texto integral alternativo: PubMed Central

DOI: 10.3390/bs15070913

O artigo é um estudo empírico revisado por pares e está disponível legalmente em acesso aberto. [MDPI +1]

### Problema de pesquisa

A literatura sobre escassez percebida e cooperação apresenta resultados divergentes. Uma hipótese comum afirma que a escassez aumenta a competição e reduz a cooperação. Outra possibilidade é que a escassez aumente a dependência mútua e, sob determinadas normas sociais, estimule comportamentos cooperativos.

O estudo pergunta:

> O efeito da escassez percebida sobre a cooperação depende das normas sociais vigentes no ambiente?

### Método

Os participantes foram distribuídos aleatoriamente entre condições de mentalidade de escassez ou abundância. Depois, participaram de um jogo de bens públicos.

O experimento também manipulou o contexto normativo em duas dimensões:

- normas descritivas, relacionadas ao comportamento que as pessoas percebem como comum
- normas injuntivas, relacionadas ao comportamento que as pessoas percebem como socialmente aprovado

As condições normativas representavam expectativas pró-sociais altas ou baixas. O principal desfecho foi a quantidade contribuída para o bem público. [MDPI +1]

### Resultados principais

Participantes submetidos à mentalidade de escassez cooperaram mais que participantes submetidos à mentalidade de abundância.

Participantes expostos a normas pró-sociais fortes também cooperaram mais que participantes expostos a normas pró-sociais fracas.

A interação foi o resultado mais relevante. Em condições de baixa expectativa pró-social, a cooperação não diferiu de forma significativa entre os grupos de escassez e abundância. Em condições de alta expectativa pró-social, a escassez produziu cooperação significativamente maior.

O resultado sugere que a escassez percebida não possui um efeito fixo sobre o comportamento. O efeito depende da estrutura normativa em que a escassez é interpretada. [EBSCO OpenURL]

### Argumento central

A escassez altera a interpretação de interdependência. Quando o ambiente comunica que a cooperação é comum e aprovada, a percepção de recursos limitados pode aumentar a contribuição para o grupo.

Quando as normas pró-sociais são fracas, a mesma escassez não produz o mesmo efeito cooperativo.

A variável relevante não é apenas:

$$
\text{escassez percebida}
$$

mas:

$$
\text{escassez percebida} \times \text{normas sociais}
$$

### Limitações

O estudo utiliza manipulação experimental de mentalidade de escassez. Isso não equivale necessariamente à experiência prolongada de privação material.

O jogo de bens públicos é uma representação simplificada de cooperação. Ele não reproduz integralmente relações familiares, instituições, mercados ou conflitos políticos.

O comportamento observado é uma contribuição monetária em laboratório. A generalização para decisões reais exige estudos de campo.

A amostra, a cultura dos participantes e a forma específica de manipulação normativa limitam a transferência dos resultados para outras populações.

O artigo identifica uma interação experimental, mas não estabelece que a mesma interação opere com igual intensidade em todos os ambientes de escassez.

### Classificação epistemológica

Evidência empírica: participantes em condição de escassez cooperaram mais quando normas pró-sociais eram fortes.

Hipótese: normas sociais moderam o efeito da escassez sobre a cooperação.

Modelo: um jogo de bens públicos com interação entre estado subjetivo de recursos e estrutura normativa.

Interpretação filosófica: a cooperação não depende somente de interesses individuais. Ela depende também da interpretação compartilhada sobre o que os outros fazem e aprovam.

## 2. Aula: normas descritivas, normas injuntivas e cooperação

### Objetivo de aprendizagem

Ao final da sessão, você deverá ser capaz de:

1. distinguir normas descritivas e injuntivas
2. representar um dilema de bens públicos em termos matemáticos
3. explicar por que escassez e cooperação não possuem relação fixa
4. interpretar uma interação estatística
5. aplicar o conceito a equipes, finanças pessoais e trading

## 3. Pré-requisitos

São úteis:

- teoria dos jogos em nível introdutório
- valor esperado
- média e variância
- interação entre variáveis em regressão
- diferença entre correlação e efeito causal

## 4. O dilema de bens públicos

Considere $n$ participantes. Cada participante recebe uma dotação $e$ e decide quanto contribuir para um fundo coletivo.

A contribuição do participante $i$ é $c_i$, com:

$$
0 \leq c_i \leq e
$$

O fundo total é:

$$
C = \sum_{i=1}^{n} c_i
$$

Cada participante recebe um retorno coletivo proporcional ao fundo:

$$
\pi_i = e - c_i + rC
$$

onde $r$ é o retorno individual gerado por unidade contribuída ao fundo.

Se:

$$
\frac{1}{n} < r < 1
$$

então existe um dilema:

- o grupo se beneficia quando todos contribuem
- cada indivíduo recebe incentivo privado para contribuir menos que os demais

A contribuição é custosa para quem paga, mas o benefício é distribuído entre todos.

## 5. Normas descritivas e injuntivas

### Norma descritiva

Uma norma descritiva é uma crença sobre o comportamento típico:

> “A maioria das pessoas contribui pouco.”

Ela informa o que parece comum.

### Norma injuntiva

Uma norma injuntiva é uma crença sobre o comportamento aprovado ou reprovado:

> “As pessoas devem contribuir para o fundo comum.”

Ela informa o que parece moralmente ou socialmente esperado.

As duas normas podem divergir.

Exemplo:

- comportamento comum: pouca contribuição
- comportamento aprovado: contribuição alta

Essa divergência produz conflito entre expectativa empírica e regra social.

## 6. Por que normas alteram o jogo

A teoria dos jogos clássica representa o retorno material da ação. Pessoas reais também respondem a expectativas sobre os outros.

Uma função de utilidade mais ampla pode ser escrita como:

$$
U_i = \pi_i + \alpha N_i - \beta D_i
$$

onde:

- $\pi_i$ é o retorno material
- $N_i$ é a satisfação por cumprir uma norma
- $D_i$ é o desconforto por violá-la
- $\alpha, \beta \geq 0$ são pesos psicológicos

Quando a norma pró-social é forte, o custo subjetivo de não cooperar aumenta.

A cooperação pode então ser racional em relação à utilidade total, mesmo quando não maximiza o retorno monetário imediato.

## 7. Escassez percebida como mudança de contexto

Escassez percebida não é simplesmente uma quantidade baixa de recursos. É uma representação de que os recursos são insuficientes diante das demandas.

Duas pessoas podem possuir a mesma quantidade objetiva de dinheiro e perceber níveis diferentes de escassez por causa de:

- dívidas
- incerteza de renda
- obrigações futuras
- comparação social
- volatilidade das despesas

A escassez pode produzir duas respostas concorrentes:

1. competição defensiva
2. cooperação por interdependência

O ambiente normativo ajuda a determinar qual resposta predomina.

## 8. Interação estatística

Considere um modelo:

$$
Y = \beta_0 + \beta_1 S + \beta_2 N + \beta_3 (S \times N) + \varepsilon
$$

onde:

- $Y$ é a cooperação
- $S$ indica escassez
- $N$ indica força da norma pró-social
- $S \times N$ é a interação
- $\beta_3$ mede quanto o efeito da escassez muda conforme a norma

O efeito marginal da escassez é:

$$
\frac{\partial Y}{\partial S} = \beta_1 + \beta_3 N
$$

Se $N = 0$, o efeito da escassez é $\beta_1$.

Se $N = 1$, o efeito é:

$$
\beta_1 + \beta_3
$$

Se $\beta_3 > 0$, a norma pró-social aumenta o efeito cooperativo da escassez.

Esse é o ponto estatístico central do artigo.

## 9. Exemplo numérico de interação

Suponha:

$$
\beta_1 = -2
$$
$$
\beta_3 = 6
$$

Em um ambiente com norma pró-social baixa, $N = 0$:

$$
\frac{\partial Y}{\partial S} = -2
$$

A escassez reduz a cooperação em 2 unidades.

Em um ambiente com norma pró-social alta, $N = 1$:

$$
\frac{\partial Y}{\partial S} = -2 + 6 = 4
$$

A escassez aumenta a cooperação em 4 unidades.

A mesma variável, escassez, produz efeitos de sinais opostos dependendo do contexto normativo.

## 10. Conexão com economia comportamental

O modelo de agente puramente material prevê contribuição baixa no jogo de bens públicos quando não há punição ou recompensa suficiente.

A economia comportamental acrescenta:

- reciprocidade
- aversão à desigualdade
- preferência por justiça
- identidade de grupo
- reputação
- conformidade

A contribuição pode aumentar quando o agente acredita que os demais cooperam e que a cooperação é aprovada.

A norma modifica a expectativa sobre o comportamento dos outros. Essa expectativa altera o valor percebido da própria ação.

## 11. Conexão com teoria dos jogos repetidos

Em um jogo único, a cooperação pode ser difícil de sustentar.

Em um jogo repetido, o agente considera consequências futuras:

$$
U_i^{\text{total}} = \sum_{t=0}^{T} \delta^t u_{it}
$$

onde:

- $\delta$ é o fator de desconto
- $u_{it}$ é o retorno no período $t$

Normas sociais funcionam como mecanismos de coordenação e reputação. Elas alteram as expectativas sobre interações futuras.

Em uma equipe, contribuir hoje pode preservar confiança e reciprocidade amanhã.

## 12. Aplicação a equipes e trabalho

Considere uma equipe em que parte das tarefas não é observada diretamente.

A escassez de tempo pode produzir dois resultados:

- cada pessoa protege apenas a própria agenda
- as pessoas coordenam esforços porque percebem dependência mútua

A segunda resposta depende de uma norma explícita, como:

- comunicar atrasos cedo
- compartilhar informações relevantes
- registrar decisões
- não transferir custos silenciosamente para os demais

Sem norma pró-social, a escassez pode aumentar competição interna.

Com norma pró-social forte, a escassez pode aumentar coordenação.

## 13. Aplicação a finanças pessoais e trading

A escassez financeira pode alterar a percepção de risco e o comportamento cooperativo.

No trading, a escassez de capital pode produzir:

- proteção mais cuidadosa do capital restante
- busca de risco elevado para recuperar perdas
- redução do horizonte temporal
- menor tolerância a resultados normais

O comportamento depende das normas internas que orientam a decisão.

Uma norma individual de preservação pode ser escrita como:

> “Depois de atingir o limite de perda, não aumentar exposição para recuperar o dia.”

Essa norma modifica o jogo interno entre ganho imediato e sobrevivência financeira.

Sem uma norma estável, a escassez percebida pode aumentar decisões impulsivas.

Com regras claras, a mesma escassez pode aumentar disciplina e cooperação entre diferentes partes do sistema pessoal:

- capital operacional
- reserva
- pagamento de dívidas
- despesas básicas

A aplicação é uma analogia conceitual. O experimento estudado não avaliou trading nem finanças pessoais.

## 14. Limites e erros comuns

### Confundir escassez objetiva e escassez percebida

O estudo manipula uma mentalidade. Isso não equivale a medir pobreza, dívida ou privação prolongada.

### Tratar normas como propriedades individuais fixas

Normas dependem de grupo, contexto e história de interação.

### Inferir causalidade de uma correlação simples

O estudo utiliza manipulação experimental, mas a magnitude do efeito depende do desenho específico.

### Ignorar a reciprocidade

A cooperação pode depender da expectativa de que outros cooperarão. Uma norma pró-social sem credibilidade pode ter efeito fraco.

### Confundir cooperação com conformidade

Contribuir porque todos contribuem não é necessariamente o mesmo que agir por compromisso moral ou preocupação com o bem coletivo.

### Extrapolar laboratório para instituições

Instituições reais incluem punição, reputação, desigualdade, contratos e relações de poder ausentes em um jogo simples.

### Interpretar uma interação sem examinar efeitos simples

Um coeficiente de interação não deve ser interpretado isoladamente. É necessário calcular os efeitos da escassez em cada nível da norma.

## 15. Diferenciação epistemológica

Evidência empírica: a escassez aumentou a cooperação em ambientes com normas pró-sociais fortes.

Hipótese: normas sociais moderam a relação entre escassez e cooperação.

Modelo: jogo de bens públicos com utilidade material e normativa.

Interpretação filosófica: a obrigação de cooperar depende em parte da estrutura compartilhada de expectativas. Uma regra social pode transformar uma situação de competição em uma situação de coordenação.

## 16. Perguntas de revisão

### 1. O que é uma interação entre escassez e norma social?

É a situação em que o efeito da escassez sobre a cooperação muda conforme a intensidade da norma social.

A escassez pode reduzir a cooperação sob normas fracas e aumentar a cooperação sob normas fortes. O efeito não é constante.

### 2. Por que a norma injuntiva pode aumentar a cooperação?

Porque ela informa o que é aprovado ou esperado. Isso altera o custo subjetivo de não cooperar, a expectativa sobre os outros e o valor reputacional da contribuição.

### 3. A cooperação em um jogo de bens públicos prova altruísmo?

Não. A contribuição pode resultar de altruísmo, reciprocidade, reputação, conformidade, aversão à desigualdade ou expectativa de interações futuras.

O comportamento observado é compatível com vários mecanismos. Para distingui-los, seriam necessários desenhos adicionais.

## 17. Exercício de aplicação

Considere o modelo:

$$
Y = 10 - 3S + 5N + 7(S \times N)
$$

onde $S = 1$ indica escassez e $N = 1$ indica norma pró-social forte.

### Escassez com norma fraca

$$
Y = 10 - 3 = 7
$$

### Abundância com norma forte

$$
Y = 10 + 5 = 15
$$

### Escassez com norma forte

$$
Y = 10 - 3 + 5 + 7 = 19
$$

O efeito da escassez sob norma fraca é:

$$
7 - 10 = -3
$$

O efeito da escassez sob norma forte é:

$$
19 - 15 = 4
$$

A interação muda o sinal do efeito.

## 18. Síntese final

O artigo mostra que a escassez percebida não tem uma relação única com a cooperação. O resultado depende das normas sociais que estruturam a interpretação do ambiente.

A formalização central é:

$$
\text{efeito da escassez} = \beta_1 + \beta_3 \, \text{norma}
$$

Quando a norma pró-social é forte, a escassez pode aumentar a coordenação. Quando a norma é fraca, a escassez pode favorecer proteção individual ou competição.

A lição geral é que comportamento econômico não depende apenas de recursos e incentivos materiais. Depende também de expectativas compartilhadas sobre o comportamento dos outros.

No trabalho, nas finanças pessoais e no trading, regras explícitas podem modificar a forma como um sistema reage à restrição de recursos. Essa aplicação é uma extensão conceitual, não um resultado direto do experimento.

## Histórico atualizado

Sessão 25:

- Tópico: normas sociais, escassez percebida e cooperação
- Artigo: Luo, Qiu, Dong, Tang e Kang, 2025
- Campo principal: comportamento e ambiente
- Conexões: economia comportamental, psicologia social, teoria dos jogos e decisão sob incerteza
- Artigo em acesso aberto: Behavioral Sciences, MDPI e PubMed Central
