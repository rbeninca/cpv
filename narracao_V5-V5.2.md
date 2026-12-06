# Roteiro de narração — Controle Passivo de Vibrações (slideV5 e slideV5.2)

**Como usar este roteiro**
- O texto está em primeira pessoa, no jeito que você vai falar. Não precisa decorar: entenda a ideia de cada slide e fale com naturalidade.
- **(avançar)** marca o momento de apertar a seta para revelar o próximo fragmento/animação.
- Os slides marcados **🔵 [Extra V5.2]** só existem no `slideV5.2.html` (pontos fixos e PEG). Se você apresentar o `slideV5.html` (versão curta), pule esses e siga direto do slide "M–K" para o "Laboratório 7".
- Terminologia a manter na fala: **neutralizador dinâmico de vibração (NDV)**, **GDL** (graus de liberdade), **antirressonância**, **FRF** (função resposta em frequência).
- Tempo sugerido: V5 completo ≈ 15 a 18 min; V5.2 completo ≈ 25 a 30 min.

---

## Slide 1 — Capa: Controle Passivo de Vibrações / Neutralizadores

"Bom dia a todos. Nossa apresentação é sobre **controle passivo de vibrações**, com foco nos **neutralizadores dinâmicos de vibração**. Eu sou o Romulo, apresento com a Mariana, e este é o trabalho da disciplina do professor Bavastri, no PPGEM da UFPR. A ideia central que vamos desenvolver é simples de enunciar e rica de explicar: como **reduzir a vibração de uma estrutura sem gastar energia**, apenas acoplando um dispositivo bem projetado."

> Transição: "Para chegar lá, primeiro precisamos situar onde o controle passivo se encaixa."

---

## Slide 2 — Parte 1: Tipos de controle de vibração

"Controlar vibração é, no fundo, gerenciar energia. Existem três grandes caminhos. (avançar) O **controle ativo** usa sensores, um controlador e atuadores que injetam força em tempo real: é poderoso, mas depende de energia externa e eletrônica, e pode falhar. (avançar) O **controle semiativo** ajusta propriedades, por exemplo um amortecedor magnetorreológico, gastando pouca energia. (avançar) E o **controle passivo**, que é o nosso: nenhum sensor, nenhuma energia externa. Você adiciona massa, rigidez e amortecimento bem escolhidos e a própria física faz o trabalho. É robusto, barato e não falha, em troca de ser **sintonizado** para uma faixa de operação."

> Transição: "Dentro do passivo, o protagonista é o neutralizador."

---

## Slide 3 — Controle passivo: o neutralizador dinâmico

"O **neutralizador dinâmico de vibração** é um sistema secundário, massa mais mola mais amortecimento, que a gente pendura na estrutura que vibra. (avançar) A sacada é sintonizá-lo na frequência problemática: quando a estrutura tenta vibrar ali, o neutralizador entra em contrafase e **rouba a energia** daquele movimento. É como um 'ladrão de energia' que oscila no lugar da estrutura principal. Ao longo da apresentação vamos construir essa ideia da física simples até o projeto real, feito no software do grupo."

> Transição: "Mas antes de controlar a vibração, precisamos descrevê-la. Começa pelo tijolo básico: o sinal harmônico."

---

## Slide 4 — O sinal harmônico e o modelo complexo

"Toda vibração periódica pode ser decomposta em **harmônicos**, senos e cossenos de várias frequências. Por isso estudamos primeiro a excitação mais simples: uma força harmônica, F zero vezes cosseno de ômega t. (avançar) O truque que usamos o tempo todo é o **modelo complexo**: representamos esse cosseno como a parte real de um número complexo girando. Isso transforma equações diferenciais em **equações algébricas**: derivar vira multiplicar por i ômega. Com isso, a resposta também é um complexo, que carrega de uma vez só a **amplitude** e a **fase** da vibração. É essa álgebra que nos deixa falar de função resposta em frequência."

> Transição: "Com o sinal descrito, vamos ao sistema mais simples que ressoa."

---

## Slide 5 — O sistema de 1 GDL e a FRF

"Aqui está o sistema de **um grau de liberdade**: uma massa, uma mola e um amortecedor. A equação do movimento é massa vezes aceleração, mais amortecimento vezes velocidade, mais rigidez vezes deslocamento, igual à força. (avançar) Passando para o domínio da frequência, obtemos a **FRF**, a função resposta em frequência: ela diz, para cada frequência de excitação, o quanto a estrutura amplifica ou atenua. (avançar) O ponto crítico é a **ressonância**: quando a frequência de excitação se aproxima da frequência natural, a amplitude dispara, limitada só pelo amortecimento. É exatamente esse pico que o neutralizador vai atacar. Guardem essa curva: ela é o 'vilão' que queremos derrubar."

> Transição: "Uma massa e mola é didático, mas a nossa peça real é uma placa. Vamos vê-la no ANSYS."

---

## Slide 6 — Análise modal da placa em elementos finitos (ANSYS)

"Esta é a nossa estrutura de estudo: uma **placa de aço** de 480 por 320 milímetros, com 7 milímetros de espessura, **engastada em uma extremidade**, como um trampolim. Aço comum: módulo de 210 gigapascal, densidade 7850, Poisson 0,3. (avançar) No ANSYS, fizemos a **análise modal**, que encontra as frequências naturais e as formas de vibrar da placa. (avançar) Esta animação em 3D, que é de elaboração própria, reproduz o que o ANSYS mostra: a placa praticamente plana, **colorida pela magnitude** do deslocamento. Reparem que a cor **pulsa com a onda**: quando a placa passa pela posição reta, fica toda azul; no pico da oscilação, abre o gradiente até o vermelho na ponta livre. O engaste, ao fundo, fica azul porque não se move. Vou passar pelos seis modos com os botões para vocês verem cada forma."

> Dica: use os botões 1 a 6 para alternar os modos ao vivo, ou pode girar a placa com o mouse para mostrar o ângulo.
> Transição: "Agora os modos reais, direto do ANSYS, com os números."

---

## Slides 7 a 12 — Formas modais 1 a 6 (vídeos do ANSYS)

**Fale uma vez a lógica geral e depois comente modo a modo rapidamente:**

"Cada vídeo é uma **forma modal** da placa, direto do ANSYS, com a frequência natural correspondente. A cor é a deformação total: azul parado, vermelho máximo."

- **Modo 1 — 25,5 Hz (1ª flexão):** "O **modo fundamental**: a placa dobra como um trampolim, a ponta livre sobe e desce. É a **menor frequência natural** e o **principal alvo** do neutralizador, porque é o mais fácil de excitar."
- **Modo 2 — 85,5 Hz:** "Entra a **torção**: a placa gira em torno do eixo longitudinal, um canto sobe enquanto o outro desce."
- **Modo 3 — 158,4 Hz:** "A **segunda flexão**, com uma linha nodal atravessando a placa: aparece uma região parada no meio."
- **Modo 4 — 288,3 Hz:** "Modo de ordem mais alta, combinando flexão e torção, com mais linhas nodais."
- **Modo 5 — 393,9 Hz** e **Modo 6 — 453,7 Hz:** "Modos cada vez mais complexos e de frequência mais alta. Na prática, quanto mais alto o modo, mais difícil de excitar e menos crítico. Por isso nosso projeto mira os primeiros."

> Transição: "Conhecida a estrutura e seus modos, vamos ao coração do trabalho: como um neutralizador derruba um desses picos. Começo pela versão mais simples, sem amortecimento."

---

## Slide 13 — O neutralizador não amortecido (M–K)

"Aqui acoplamos à massa principal, m um e k um, um **segundo sistema** só de massa e mola, m dois e k dois, **sintonizado**: a frequência própria dele, raiz de k dois sobre m dois, é igualada à frequência natural da estrutura. (avançar) Olhem o numerador da resposta X um: ele contém o termo 'menos ômega quadrado m dois mais k dois'. Na frequência de sintonia, **esse numerador zera**. Resultado: X um igual a zero, a massa principal fica **parada**. O pico de ressonância vira um **vale**: é a **antirressonância**. (avançar) No modelo, cada parâmetro tem um papel: k dois fixa a sintonia, m dois dá a massa que faz o cancelamento. (avançar) À direita está a **FRF real** da nossa placa com o neutralizador, medida no software: os pontos vermelhos são as novas frequências naturais **com NDV**, e as linhas pontilhadas são as naturais **sem NDV**. Reparem no essencial: o modo 1, que era um pico único em 25,5 hertz, **se dividiu em dois** modos amortecidos, em torno de 20,8 e 28,4 hertz, e o pico original foi cancelado. Esse é o preço da versão sem amortecimento: cancela num ponto, mas **cria dois picos vizinhos**. É isso que o amortecimento vai resolver."

> Transição (para V5.2): "E se eu adicionar amortecimento ao neutralizador? É aí que entra a teoria clássica de projeto."
> Transição (para V5, versão curta): **pule os 8 extras** e vá direto ao Laboratório 7: "Na prática, tudo isso é feito num software. Deixa eu mostrar."

---

## 🔵 [Extra V5.2] Slide 14 — O neutralizador amortecido (M–C–K)

"Agora acrescentamos um **amortecedor**, c dois, em paralelo com a mola do neutralizador. A resposta fica mais rica. (avançar) Esta animação varre o amortecimento c dois de quase zero até muito alto. Observem uma coisa notável: **todas as curvas**, para qualquer valor de c dois, passam por **dois pontos fixos**, que chamamos de **P** e **Q**. (avançar) Cada elemento tem seu papel: m dois controla a razão de massas e a largura; k dois fixa a sintonia; e **c dois define a altura** com que as curvas passam por P e Q. Sem amortecimento, temos o cancelamento perfeito, mas dois picos infinitos; com amortecimento, abrimos mão do zero perfeito e **rebaixamos os picos**, cobrindo uma banda. (avançar) A pergunta de projeto nasce sozinha: existe um c dois, e uma sintonia, que deixem os dois picos **o mais baixo possível**? A resposta é a Teoria dos Pontos Fixos."

> Transição: "Essa é a teoria do Den Hartog. Vamos vê-la funcionando."

---

## 🔵 [Extra V5.2] Slide 15 — Laboratório 3: Teoria dos Pontos Fixos (Den Hartog)

"Este é o resultado clássico de **Den Hartog**. (mostre o gráfico) As curvas finas são vários amortecimentos; todas cruzam em **P** e **Q**, não importa o c dois. A ideia do projeto ótimo tem dois passos. Primeiro, a **sintonia ótima**: escolher a frequência do neutralizador para que P e Q fiquem na **mesma altura**. Isso dá alfa ótimo igual a um sobre um mais mu. Segundo, o **amortecimento ótimo**: escolher c dois para que os picos passem por P e Q com **tangente horizontal**, ou seja, bem no topo. Isso dá a fórmula do csi dois ótimo. (mexa no slider de mu ao vivo) Reparem: aumentando a razão de massas mu, o **pico ótimo cai**. Com mu de 10 por cento, o pico fica em torno de 4,6 vezes a resposta estática, contra as dezenas de vezes do sistema sem controle. Um detalhe de notação: nos scripts do professor o amortecimento é referido ao neutralizador, não à estrutura, daí o fator um mais mu, mas o c dois físico é o mesmo."

> Transição: "Esse mu que acabei de mexer é a variável de projeto mais importante. Vale um slide só pra ela."

---

## 🔵 [Extra V5.2] Slide 16 — A razão de massas μ, o grande compromisso

"A **razão de massas** mu é a massa do neutralizador dividida pela massa da estrutura. Ela é o grande compromisso do projeto. (avançar) **Mu maior**: picos ótimos mais baixos, banda mais larga, menos sensível a erro de sintonia. Mas é mais massa pendurada na estrutura. (avançar) **Mu menor**: leve e compacto, porém controle fraco, banda estreita e muito sensível ao ajuste. (avançar) A fórmula do pico ótimo, raiz de um mais dois sobre mu, mostra isso de forma direta: quanto maior o mu, menor o pico. Na prática trabalhamos entre 1 e 25 por cento. (avançar) A analogia é a do **passageiro ideal**: um neutralizador pesado demais atrapalha a estrutura; leve demais não segura nada. Buscamos o meio-termo."

> Transição: "Com a teoria na mão, deixa eu mostrar o projeto acontecendo, fase a fase."

---

## 🔵 [Extra V5.2] Slide 17 — O projeto, fase a fase, dos dois picos ao ótimo

"Este slide é o **algoritmo dos pontos fixos animado**. Vou rodar as quatro fases e a tabela vai preenchendo. (rodar) **Fase 1**: só a estrutura, um pico altíssimo, da ordem de 50 vezes, é o alvo a derrubar. (avançar) **Fase 2**: acoplo o neutralizador sem amortecimento; o pico vira um vale, mas aparecem **dois picos infinitos**. (avançar) **Fase 3**: aplico a **sintonia ótima**, alfa igual a 0,909; agora P e Q ficam **na mesma altura**. (avançar) **Fase 4**: aplico o **amortecimento ótimo**, csi dois igual a 0,185; os picos passam por P e Q com tangente horizontal e a resposta cai para cerca de **4,6 vezes**. Em quatro movimentos, saímos de um pico perigoso para o menor pico possível. As curvas finas, de novo, são amortecimentos variados: todas cruzam em P e Q."

> Transição: "Quem gosta da dedução, aqui está a conta, como no quadro."

---

## 🔵 [Extra V5.2] Slide 18 — A conta como no quadro, do modelo ao ótimo

"Para fechar a teoria, a dedução passo a passo. (avançar) **Passo 1**: o equilíbrio das duas massas em regime harmônico, duas equações acopladas. (avançar) **Passo 2**: resolvendo para X um sem amortecimento, para enxergar a ideia, aparece aquele numerador que zera na antirressonância. (avançar) **Passo 3**: com amortecimento, mostra-se que existem dois valores de frequência onde a resposta **independe do amortecimento**, são os pontos P e Q. (avançar) **Passo 4**: igualar as alturas de P e Q dá a **sintonia ótima**, alfa igual a um sobre um mais mu. (avançar) **Passo 5**: impor tangente horizontal dá o **amortecimento ótimo** e, com ele, o pico mínimo raiz de um mais dois sobre mu. Nos dados da nossa placa, isso dá um neutralizador de cerca de 19 gramas, uma rigidez k dois da ordem de 14 mil newtons por metro, e um pico final de 4,6 vezes. São exatamente as duas fórmulas em caixa que os scripts do professor implementam."

> Transição: "A teoria de Den Hartog é ótima para um modo. Mas estruturas reais têm muitos modos. Para isso existe uma ferramenta mais poderosa: os PEG. E ela começa com uma pergunta de impedância."

---

## 🔵 [Extra V5.2] Slide 19 — A semente: impedância mecânica na base

"Antes de definir os PEG, uma pergunta: o que a estrutura **sente** no ponto onde o dispositivo é fixado? (mostre a fórmula) Ela sente uma **rigidez dinâmica complexa**, o K de base, que já depende da frequência. (avançar) E aqui está a sacada, no quadro roxo: esse K de base pode ser **reinterpretado** como uma **massa mais um amortecedor equivalentes**, dependentes da frequência, ligados à própria coordenada da estrutura, **sem adicionar grau de liberdade**. (mostre a animação) Reparem na curva: perto da sintonia do dispositivo, a rigidez que a base sente **dispara**. É essa reinterpretação, de 'dispositivo acoplado' para 'parâmetros equivalentes somados à estrutura', que é a semente dos **Parâmetros Equivalentes Generalizados**."

> Transição: "Vamos formalizar essa ideia: o neutralizador que desaparece."

---

## 🔵 [Extra V5.2] Slide 20 — A ideia dos PEG, o neutralizador "desaparece"

"A ideia dos **PEG** é elegante. (mostre o esquema) O neutralizador real, de um grau de liberdade próprio, **some** e vira dois termos somados à própria coordenada do primário: uma **massa equivalente** e um **amortecimento equivalente**, ambos dependentes da frequência, **sem grau de liberdade extra**. (avançar) As fórmulas mostram a massa e o amortecimento equivalentes em função da frequência e das propriedades do material. (avançar) E aqui está o **pulo do gato**: perto da sintonia, a massa equivalente fica **negativa**. O neutralizador 'empurra contra' o movimento e **cancela** a resposta. A antirressonância, que antes explicávamos geometricamente, agora está embutida numa massa efetiva negativa. (avançar) A FRF do primário vira a de **um grau de liberdade modificado**, com massa e amortecimento corrigidos. (avançar) E o ganho decisivo: em sistemas de **muitos graus de liberdade**, vários neutralizadores viram somas nas matrizes de massa e amortecimento. O dispositivo **some nas equações** e o número de equações **não cresce**. Por isso os PEG são a ferramenta para estruturas com muitos modos."

> Transição: "Isso parece bom demais. Vamos provar numericamente que funciona."

---

## 🔵 [Extra V5.2] Slide 21 — Laboratório 5: o neutralizador vira m_eq e c_eq

"Este é o exercício 7: comparar a FRF de um sistema de dois graus de liberdade de duas formas, pelo modelo **clássico** e pelo modelo **equivalente**, com massa e amortecimento equivalentes. (mostre o gráfico de cima) À esquerda, os parâmetros vistos pelo primário: a curva roxa é a massa equivalente, que de fato fica **negativa** perto da sintonia; a verde é o amortecimento equivalente. (mostre o gráfico de baixo) E à direita, a prova: a curva azul, do PEG com um grau de liberdade, e a tracejada vermelha, do modelo exato de dois graus, são **idênticas**. Ou seja, o método **reduz o problema sem perder física**. Podem mexer nos controles de mu, sintonia e amortecimento: as duas curvas continuam coincidindo."

> Transição: "Teoria pronta. Agora o que importa para a engenharia: fazer isso num software de verdade. Entra o Laboratório 7."

---

## Slide 22 — Laboratório 7: Projetar o neutralizador, na prática

"Todo esse arcabouço está implementado no **LAVIBS-ND**, o software do grupo GVIBS da UFPR. (avançar, revelando os passos) O fluxo tem cinco passos: parte da **estrutura** e seus modos, define o **neutralizador**, roda a **otimização** por algoritmo genético, escolhe o **material** viscoelástico e entrega o **resultado**, a FRF controlada. O caso real que vamos mostrar é uma **linha de transmissão**. (avançar) O princípio que amarra tudo: um único neutralizador viscoelástico, bem sintonizado, atenua **vários picos ao mesmo tempo**, sem energia externa."

> Transição: "Vou abrir o software e percorrer cada aba."

---

## Slide 23 — Passo 0: Inicialização (aba Inicialization)

"Começamos na aba **Inicialization**. (avançar, 1) Aqui eu aponto o **arquivo de entrada**, com a extensão ponto ent, que traz a geometria, os nós e os dados do projeto. (avançar, 2) Depois aponto os **parâmetros modais vindos do ANSYS**, os arquivos ponto eig e ponto rst: é aqui que as frequências e formas modais que calculamos entram no software. (avançar, 3) Em seguida escolho o **tipo de projeto do neutralizador**: no nosso caso, otimizar os parâmetros **informando a posição** do NDV. (avançar, 4) E, por fim, a **execução**: otimização do neutralizador mais cálculo da FRF. Com isso o projeto está armado."

> Transição: "Próxima aba: descrever a estrutura."

---

## Slide 24 — Passo 1: a estrutura e seus modos

"Na aba de **dados da estrutura**, informamos as propriedades e carregamos os **modos** que vêm da análise modal. (acompanhe os destaques animados) É o elo direto com o que mostramos no ANSYS: as frequências naturais e as formas modais da estrutura que queremos tratar."

> Transição: "Com a estrutura descrita, definimos o dispositivo."

---

## Slide 25 — Passo 2: o neutralizador

"Aqui definimos o **neutralizador**: tipo, posição de fixação e as propriedades iniciais. (acompanhe os destaques) É o dispositivo físico, massa e material viscoelástico, que vai ser otimizado em seguida. A posição importa: o neutralizador precisa estar onde o modo que queremos controlar tem **amplitude**, nunca num nó."

> Transição: "Definido o dispositivo, deixamos o algoritmo encontrar o ótimo."

---

## Slide 26 — Passo 3: otimização por algoritmo genético

"Este é o passo que generaliza o Den Hartog. Como em muitos modos não existe fórmula fechada, usamos um **algoritmo genético** para encontrar os parâmetros ótimos do neutralizador. (acompanhe) O algoritmo busca minimizar o **maior pico** da FRF na banda de interesse, testando muitas combinações de sintonia e amortecimento até convergir para a melhor. É a versão numérica, para muitos graus de liberdade, do 'rebaixar os picos' que vimos na teoria."

> Transição: "O algoritmo diz qual amortecimento precisamos. Esse amortecimento vem de um material."

---

## Slide 27 — Passo 4: o material viscoelástico

"O amortecimento ótimo não é um número abstrato: ele precisa ser entregue por um **material viscoelástico** real. (acompanhe) O software usa o **nomograma** do material, que dá o módulo e o **fator de perda** em função de frequência e temperatura. A chave é que o fator de perda necessário é duas vezes o csi dois ótimo. Escolhemos a borracha, por exemplo butílica, cuja **zona de transição** entrega esse fator de perda na frequência e temperatura de trabalho. Assim um simples disco de borracha funciona como **mola e freio num só elemento**."

> Transição: "Com tudo definido, o resultado."

---

## Slide 28 — Passo 5: resultado, redução dos picos de ressonância

"E este é o **resultado**. (mostre as curvas) Em azul, a FRF da estrutura **sem** neutralizador, com os picos de ressonância bem altos. Em vermelho, a FRF **com** o neutralizador otimizado: os picos foram **achatados** de forma expressiva. Um único dispositivo passivo, bem projetado, reduziu a vibração na banda de interesse **sem nenhuma energia externa**. É a confirmação prática de toda a teoria que construímos."

> Transição: "Vamos às conclusões."

---

## Slide 29 — Conclusões e referências

"Para fechar, as mensagens principais. (avançar conforme os pontos) Primeiro: o controle passivo por neutralizador é **robusto, barato e não gasta energia**, em troca de precisar de **sintonia**. Segundo: a **Teoria dos Pontos Fixos** dá o projeto ótimo para um modo, com fórmulas fechadas para sintonia e amortecimento. Terceiro: os **PEG** generalizam isso para muitos modos, representando o neutralizador como massa e amortecimento equivalentes, sem aumentar o número de equações. Quarto: na prática, o **LAVIBS-ND** junta tudo, do ANSYS ao material real, e entrega os picos achatados. As referências clássicas, Den Hartog e os trabalhos do grupo, estão listadas."

> Transição: "Muito obrigado."

---

## Slide 30 — Obrigado!

"Era isso. Muito obrigado pela atenção. Ficamos à disposição para perguntas. Agradecemos ao professor Bavastri pela orientação."

---

## Resumo de tempo e cortes

- **Versão curta (slideV5, 22 slides):** pule os 8 slides 🔵. O fio é: problema → sinal → 1 GDL → placa/modos → neutralizador M–K → Laboratório 7 → conclusões. Foca no **o quê** e no **resultado prático**.
- **Versão completa (slideV5.2, 30 slides):** inclui os 8 slides 🔵. O fio ganha o **porquê** e o **como** do projeto ótimo: M–C–K, pontos fixos, razão de massas, dedução e os PEG. Recomendada se houver tempo e público técnico.
- Nos slides com gráfico interativo (Lab 3, projeto fase a fase, Lab 5, impedância), **mexa nos controles ao vivo**: o efeito visual vale mais que qualquer frase.
