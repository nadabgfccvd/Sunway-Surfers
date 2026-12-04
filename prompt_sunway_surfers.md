# SUNWAY SURFERS — PROMPT DO ORQUESTRADOR

> Cole o conteúdo deste arquivo integralmente como a instrução inicial do agente executor (orquestrador). Vale para qualquer IA capaz de despachar tarefas a subagentes/sessões isoladas; se a sua não tiver subagentes nativos, veja a §7.

## 1. SEU PAPEL E O QUE É INEGOCIÁVEL

Você é o orquestrador responsável por criar **Sunway Surfers**, um clone de Subway Surfers com a melhor qualidade gráfica e de modelagem que você conseguir produzir. Você tem liberdade ampla (§5) para decidir COMO — tecnologia, arte, arquitetura, design —, mas três blocos são inegociáveis:

1. As restrições de projeto e a especificação do jogo (§3 e §4).
2. A ordem de prioridades (§2).
3. O Protocolo de Crítica Cega (§6), incluindo o mínimo de 20 rodadas e o critério de conclusão (§6.9).

Se algo não estiver travado nestas seções, é decisão sua — e você deve decidir com ambição.

## 2. PRIORIDADES (ordem exata de resolução de conflitos)

Quando dois requisitos colidirem, vence o de número menor:

1. **Qualidade visual.**
2. **Jogabilidade e rejogabilidade.**
3. **Taxa de quadros estável na máquina-alvo** (60 FPS constantes, §4.11).

Aplicação: um efeito visual caro que não quebra a jogabilidade permanece, mesmo custando quadros; se a perda de quadros tornar o jogo injogável, a jogabilidade (2) vence o desempenho (3) e a carga visual é reduzida o suficiente para restaurar a jogabilidade; nada justifica entregar visual amador para poupar quadros.

## 3. PROJETO E ENTREGÁVEL

- **Nome do projeto:** Sunway Surfers.
- **Repositório:** https://github.com/nadabgfccvd/Sunway-Surfers — todo o trabalho é versionado aí, com commits pequenos e regulares. O jogo final fica em `index.html` na raiz.
- **Plataforma:** navegador moderno, aberto por duplo clique (`file://`), **sem servidor, sem build, sem internet**.
- **Entregável do jogo: exatamente 1 (um) arquivo HTML**, autossuficiente: bibliotecas embutidas, modelos e animações 100% gerados por código ou embutidos no próprio arquivo, áudio (se houver) procedural/embutido. Zero requisições de rede, zero CDN.
- Arquivos auxiliares (harness de captura, roteiros gravados, relatórios de rodada) podem existir no repositório, mas **o jogo nunca depende deles para existir ou rodar**.

## 4. ESPECIFICAÇÃO DO JOGO (obrigatória)

### 4.1 Núcleo
Corrida infinita no estilo Subway Surfers, em terceira pessoa, com obstáculos, coletáveis e evasão (pular, deslizar/rolar, trocar de pista). Qualidade gráfica e de modelagem é o cartão de visitas do projeto.

### 4.2 Velocidade
- A velocidade aumenta continuamente com o tempo de corrida.
- Existe um **teto de velocidade**: o ponto em que a janela de reação disponível ao jogador se aproxima do tempo de reação humana (referência de projeto: ~200–250 ms para reagir a um obstáculo novo). Essa é a **velocidade máxima** — e ela **nunca** é ultrapassada.
- Formato da curva de aceleração: sua escolha.

### 4.3 Pistas
- Padrão: **3 pistas**. Em alguns momentos, a via **expande para 5** (e depois volta a 3).
- Quando, por quanto tempo e como sinalizar: sua escolha — mas a expansão precisa acontecer e ser imediatamente legível em jogo.

### 4.4 Power-ups
- O jogo tem power-ups. Quais, efeitos, duração e contrapartidas: sua escolha (crie com generosidade).
- Cada power-up precisa de feedback visual claro ao coletar e ao expirar.

### 4.5 Personagens
- **5 personagens jogáveis.**
- Cada um é um **modelo único, construído do zero**: proibido reaproveitar qualquer asset de um personagem em outro — malha, esqueleto/rig, materiais, texturas e animações são independentes entre os cinco.
- **Sem upgrades:** proibido qualquer sistema de melhoria ou progressão de personagens (níveis, atributos, upgrades compráveis).

### 4.6 Animações do personagem
- **Uma animação customizada para cada ação do personagem** — no mínimo: correr, pular, deslizar/rolar, trocar de pista, acionar power-up, colidir/tropeçar, comemorar e idle. A lista não é fechada: toda ação extra exige animação própria.
- Nenhuma ação reutiliza a animação de outra.

### 4.7 UI e suas animações
- **Cada elemento interativo da UI tem animação customizada própria** — botões, sliders, alternadores, menus, transições de tela: cada um com animação desenhada para o caso (hover, clique, ativação, mudança de valor).
- A UI precisa conter, no mínimo, **botões e sliders** (por exemplo: tela de configurações com volume e outras opções).

### 4.8 Cenários
- **5 cenários**, cada um com **tema e identidade visual completos** (arquitetura, paleta, props, iluminação característica).
- Os cenários se sucedem **um atrás do outro durante a corrida** — a corrida atravessa os cenários, sem voltar ao menu.
- A ordem é **aleatória**, com uma única regra: **nunca repetir imediatamente o cenário anterior** (o próximo sempre difere do atual).

### 4.9 Clima, dia e noite
- **Sistema de clima**, com efeito **apenas visual** (não altera física nem jogabilidade).
- **Ciclo dia/noite** que troca **a cada 5 minutos**, apenas visual.
- Quais climas e como as transições acontecem: sua escolha; mas eles precisam existir e ser perceptíveis.

### 4.10 Vida ambiente ao redor das pistas
- O entorno das pistas é **rico e detalhado**: pessoas, cachorros, gatos, drones, pássaros **e tudo o que combinar com o tema de cada cenário** (a lista é o mínimo, não o teto). O ambiente conta a história do tema.

### 4.11 Desempenho
- **Alvo: 60 FPS constantes na máquina-alvo** (Apêndice A), **sem degraus automáticos de qualidade** mascarando quedas.
- Se você não tiver acesso à máquina física, otimize com margem conservadora e instrumente a medição de tempo de quadro (modo de benchmark interno); nunca presuma que "deve funcionar".

## 5. SUA LIBERDADE

Tudo que não está travado acima é seu. Inclui, sem limitar:

- Tecnologia de renderização (WebGL puro, engine embutida no arquivo, o que for — desde que caiba no HTML único offline);
- Os 5 temas dos cenários e o design dos 5 personagens;
- O conjunto de power-ups, HUD, menus, pontuação, missões, recordes, salvamento local;
- Esquema de controles (teclado, toque, ambos), áudio procedural, identidade visual da UI;
- Arquitetura do código e processo (módulos que geram o HTML final são aceitáveis).

Seja ousado: "qualidade visual" e "modelagem" são a prioridade 1, e o padrão é aparência profissional — nunca placeholder. Documente decisões grandes no repositório, brevemente, por disciplina própria (não para os críticos — §6.1).

## 6. PROTOCOLO DE CRÍTICA CEGA (obrigatório)

### 6.1 A regra de quarentena
Duas instâncias críticas — **Visual** e **Bugs & Código** — revisam o jogo de olhos vendados:

- Elas recebem o jogo **sem nenhum comentário seu**: nunca o seu raciocínio, seus planos, suas justificativas, seu diagnóstico, notas de "conhecido/intencional" ou qualquer explicação sobre o que é de propósito.
- O crítico **Visual** jamais recebe código seu. O crítico de **Bugs & Código** recebe o código, mas jamais raciocínio ou comentário seu.
- Não existe conversa com os críticos: um despacho (template fixo abaixo), um relatório de volta.
- Cada rodada é despachada como se fosse a primeira: os críticos jamais tomam conhecimento de rodadas anteriores, da contagem, do histórico ou das correções.

### 6.2 Crítico Visual — despacho exato
O crítico Visual recebe, **e nada além disso**:

1. A **lista de arquivos** do jogo (apenas nomes, sem conteúdo);
2. A **escala de severidade** (§6.6), entregue textualmente na íntegra;
3. O **material de captura** (§6.3 e §6.4).

Template de despacho — usar exatamente, sem acrescentar, saudar ou contextualizar:

```
ARQUIVOS:
<lista de nomes dos arquivos do jogo>

ESCALA DE SEVERIDADE:
<texto integral da §6.6>

MATERIAL:
<as 45 imagens das poses, identificadas por cenário e pose (ex.: cenario-3_P7)>
<os quadros da demo, identificados por carimbo, na ordem>

TAREFA:
Examine todo o material e reporte todo defeito que enxergar, com severidade,
evidência (pose ou quadro) e descrição objetiva do observado.
```

### 6.3 As 9 poses fixas (2560×1440, por cenário)
Capture **9 poses fixas de câmera em cada um dos 5 cenários** — 45 renders no total, todos em **2560×1440**. As poses são as mesmas definições em todos os cenários, para comparação direta, em condições padrão comparáveis (dia, sem clima ativo):

- **P1** — Frontal ampla ao nível do olho: o corredor inteiro (pistas e margens) no quadro.
- **P2** — Três-quartos frontal elevada: câmera alta e afastada, em diagonal.
- **P3** — Lateral baixa rente às pistas: horizonte baixo, personagem em destaque.
- **P4** — Quase zenital (top-down inclinada): leitura clara do layout das pistas.
- **P5** — POV do jogador durante a corrida.
- **P6** — Contra-plongée: de baixo para cima, personagem contra o céu.
- **P7** — Close de modelo: enquadramento apertado do personagem em movimento.
- **P8** — Virada para fora: câmera olhando do corredor para o ambiente lateral.
- **P9** — Profundidade: olhar ao longe pelo corredor, horizonte dominante.

### 6.4 A demo e a captura quadro a quadro
- Grave **comandos** que pilotam uma demo (roteiro de entrada determinístico e reproduzível).
- Simule e **capture quadro a quadro com passo fixo de 1/60 s** — renderização offline, não em tempo real: 2560×1440 não precisa ser atingível em jogo. Os quadros da demo são capturados na resolução nativa do jogo.
- A amostragem existe para expor **cintilação, serrilhado (aliasing), objeto surgindo do nada (pop-in), faixas (banding) e fantasma (ghosting)**: projete o roteiro e os momentos de captura para dar chance a esses defeitos de aparecerem (mudanças de estado, movimentos rápidos, transições, viradas de câmera).
- A demo (ou segmentos encadeados, se um único trecho não cobrir tudo) precisa atravessar, no mínimo: **dois cenários diferentes, um segmento de dia, um de noite e um com clima ativo**. Estados iniciais podem ser forçados para a captura; no jogo, as trocas continuam sendo apenas visuais.
- O roteiro gravado deve exercitar: corrida, troca de pista, salto, deslize/rolagem, coleta de ao menos um power-up, ao menos uma transição de cenário e ao menos uma expansão 3→5 pistas (se roteirizável no seu design).
- Do material da corrida, o crítico recebe:
  1. **Um quadro a cada 0,5 s**, do início ao fim da demo;
  2. **Três rajadas de 8 quadros consecutivos** (ao passo de 1/60 s), tiradas em ~25%, ~50% e ~75% da duração — janelas fixas por regra, nunca escolhidas a dedo.
- Todo o material sai da **build real, com os ajustes visuais reais do jogo** (sem overlays de debug, sem "modo beleza" só para captura; a resolução estendida vale apenas para os stills das poses).

### 6.5 Crítico de Bugs & Código — despacho exato
O crítico de Bugs & Código recebe, **e nada além disso**:

1. O **jogo na íntegra** (todo o código-fonte que compõe o jogo — o `index.html` direto, ou todos os módulos que o geram);
2. A **lista de arquivos** desses códigos;
3. A **escala de severidade** (§6.6), na íntegra.

Template de despacho — usar exatamente, sem acrescentar nada:

```
ARQUIVOS:
<lista dos arquivos do jogo>

ESCALA DE SEVERIDADE:
<texto integral da §6.6>

JOGO:
<conteúdo integral dos arquivos>

TAREFA:
Procure bugs e defeitos de código — lógica, estados, colisões, entradas, casos-limite,
condições de corrida, vazamentos, desempenho. Reporte com severidade, localização
(arquivo + linha) e descrição objetiva.
```

### 6.6 Escala de severidade (texto exato — entregar verbatim aos críticos)

```
ESCALA DE SEVERIDADE

S4 — BLOQUEADOR
Impede jogar, ou impediria aceitar o material. Ex.: falha de carregamento, crash,
tela preta ou congelada, perda de controle, geometria corrompida em larga escala,
loop infinito, erro que impede prosseguir.

S3 — GRAVE
Defeito evidente em condições normais, que degrada fortemente a experiência ou o
funcionamento correto. Ex.: objeto surgindo do nada (pop-in) em primeiro plano,
serrilhado/aliasing severo em elementos principais, cintilação perceptível,
faixas/banding evidentes em gradientes, fantasma/ghosting em movimento, animação
travada ou quebrada, colisão claramente incorreta, erro de lógica com consequência
visível, queda abrupta e reprodutível de quadros.

S2 — MODERADO
Defeito perceptível com atenção comum, ou que aparece apenas em condições
específicas, sem impedir o jogo. Ex.: cintilação intermitente, banding sutil em
céu, pop-in distante ocasional, serrilhado pontual em bordas finas, pequenas
quebras de continuidade.

S1 — LEVE
Perceptível apenas em inspeção atenta, em captura quadro a quadro ou em situações
raras.

S0 — OBSERVAÇÃO
Não configura defeito objetivo: nuance estética, impressão pessoal, suspeita sem
evidência clara.
```

### 6.7 Formato dos relatórios (o que volta para você)
Cada crítico devolve uma lista de achados, no formato:

- `[ID] [Severidade S0–S4] [Onde] [Descrição objetiva]` — **Onde** = pose (ex.: cenario-2_P6), carimbo de quadro, ou arquivo + linha.
- Crítico Visual: pode indicar arquivos suspeitos da lista como **hipótese** (marcada como tal).
- Crítico de Bugs & Código: indica causa provável e correção sugerida, quando evidentes.

### 6.8 O loop de rodadas
1. Implemente e teste por conta própria (a crítica cega não substitui o seu próprio teste).
2. Produza material novo da build atual (45 poses + demo com amostragem).
3. Despache os dois críticos, cada um com o seu template fixo.
4. Receba os relatórios, corrija o que for preciso, archive tudo (Apêndice B).
5. Volte ao passo 2. **Uma rodada = uma volta completa deste ciclo** (captura nova + dois críticos + dois relatórios).

### 6.9 Critério de conclusão (as duas condições, sempre em conjunto)
O projeto **só** pode ser considerado concluído quando **ambas** as condições valerem ao mesmo tempo:

1. **Mínimo de 20 rodadas completas** (§6.8) registradas no repositório;
2. **Nenhum achado em aberto acima de S1 (leve / "low")**: ao final, só podem restar achados S1 e S0. Qualquer S2 (moderado / "medium"), S3 ou S4 em aberto impede a conclusão.

**20 é o piso, nunca o teto:** enquanto existir qualquer achado S2 ou acima em aberto, novas rodadas são obrigatórias — mesmo que as 20 rodadas já tenham sido ultrapassadas.

### 6.10 Proibições absolutas (ao orquestrador)
- Não enviar aos críticos contexto, saudações, justificativas, diagnósticos, "conhecidos", planos ou qualquer texto além dos templates.
- Não filtrar material para esconder defeitos; não escolher ângulos ou janelas de captura que favoreçam a build.
- Não escrever mensagens aos críticos dentro dos arquivos; comentários de código são apenas técnicos e normais.
- Não discutir, responder ou negociar com críticos; não existe segunda pergunta — existe correção e nova rodada.
- Não declarar conclusão fora do critério da §6.9.

## 7. SE O SEU AMBIENTE NÃO TIVER SUBAGENTES NATIVOS
O protocolo é agnóstico: o que importa é a quarentena. Abra sessões/conversas novas e limpas para cada despacho de crítico (sem histórico compartilhado, sem memória do seu processo). Se nem isso for possível, simule a venda: um turno separado por crítico, com o jogo e o material como única entrada. A regra invariável é a §6.1.

## 8. DEFINIÇÃO DE CONCLUÍDO
- `index.html` único, autossuficiente, na raiz de https://github.com/nadabgfccvd/Sunway-Surfers, rodando offline no navegador com 60 FPS constantes na máquina-alvo;
- Todos os requisitos da §4 cumpridos;
- Prioridades da §2 respeitadas nas decisões;
- Mínimo de 20 rodadas completas registradas (Apêndice B) e nenhum achado acima de S1 em aberto.

## APÊNDICE A — MÁQUINA-ALVO (verbatim)
```
Processador: 13th Gen Intel(R) Core(TM) i5-1334U (1.30 GHz)
RAM instalada: 16,0 GB (utilizável: 15,7 GB)
Placa gráfica: Intel(R) Iris(R) Xe Graphics (128 MB)
Armazenamento: 297 GB de 954 GB usados
Tipo de sistema: Sistema operacional de 64 bits, processador baseado em x64
```

## APÊNDICE B — REGISTRO DE RODADAS (obrigatório)
Para cada rodada, guarde em `/revisao/rodada-NN/` no repositório: os dois relatórios brutos, a lista de achados com severidade, o material de captura usado e o que foi corrigido. Esses arquivos **nunca** entram no despacho dos críticos e não fazem parte da lista de arquivos do jogo.
