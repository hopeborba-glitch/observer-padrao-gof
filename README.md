# Padrões de Desenvolvimento: Observer (Observador)

**Disciplina:** Engenharia de Software II
**Categoria:** Padrão comportamental (GoF)
**Integrante:** Hope Borba

## A história: a fornada da Dona Lurdes

### 1. Personagem e cenário
Dona Lurdes é doceira em Pelotas. Ela faz pastel de Santa Clara, e a fornada só fica pronta em horários que ninguém sabe ao certo: depende da massa, do forno, do dia. O pastel só vale a pena quente, então quem quer comprar precisa chegar na hora certa.

### 2. O problema
No começo, só os vizinhos apareciam. Aí a fama cresceu. A cafeteria da esquina quer uma caixa assim que sair. O Seu Raul, que faz entregas, quer saber para sair de moto. A Dona Cida só quer saber se a fornada foi grande, para encomendar para a festa. Todo mundo quer saber do mesmo acontecimento: **saiu a fornada**. Só que cada um quer fazer uma coisa diferente com a notícia.

### 3. A tentativa ingênua
Primeiro, os clientes ficam passando na porta para perguntar: "Já saiu?". Dona Lurdes para de trabalhar para responder, e a maioria das visitas é em vão. Cansada, ela muda de estratégia e passa a ligar para cada um quando a fornada sai, lembrando de cada pedido: "para a cafeteria, falo isso; para o Seu Raul, aquilo; para a Dona Cida, aquilo outro". Conforme chegam clientes, a lista de quem ligar e do que dizer vira uma bagunça dentro da cabeça dela. Cada cliente novo exige mexer no jeito como ela trabalha, e ela esquece gente.

### 4. A virada
Dona Lurdes pendura um **caderno de avisos** na parede. Quem quer ser avisado anota seu nome. Quando a fornada sai, ela só faz uma coisa: percorre o caderno e avisa todo mundo. Ela não precisa saber o que cada um vai fazer com o aviso: a cafeteria manda buscar uma caixa, o Seu Raul pega a moto, a Dona Cida anota a quantidade. Quem desiste risca o nome. Quem chega novo escreve o nome embaixo. A rotina da Dona Lurdes não muda nunca.

### 5. A revelação
Isso é o padrão **Observer**: um objeto (a doceira) mantém uma lista de interessados e avisa todos automaticamente quando algo muda, sem saber quem são nem o que fazem com a notícia.

#### Tabela de ligação

| Na história | No padrão |
|---|---|
| Dona Lurdes e sua fornada | Subject (sujeito / publicador) |
| "Saiu a fornada" | Mudança de estado do Subject |
| O caderno de avisos | Lista de observers dentro do Subject |
| Anotar o nome no caderno | `attach` / `subscribe` |
| Riscar o nome | `detach` / `unsubscribe` |
| Percorrer o caderno e avisar todo mundo | `notify()` |
| "Alguém que aceita ser avisado" (qualquer um) | Interface Observer (método `update`) |
| Cafeteria, Seu Raul, Dona Cida | Observers concretos |
| Cada um reagir do seu jeito | Implementação própria de `update` em cada observer concreto |
| Clientes perguntando na porta toda hora | Polling, a solução sem o padrão |
| Dona Lurdes ligando para cada um, com regras diferentes | Subject acoplado a cada interessado (solução sem o padrão) |

### 6. A moral
**Onde aparece em software de verdade:**
- Interfaces gráficas: o clique de um botão avisa quem se registrou como ouvinte (listeners).
- Notificações de aplicativo: quando algo muda, todos os inscritos são avisados.
- Sistemas de eventos e mensageria, planilhas (célula muda, gráficos e fórmulas se atualizam) e frameworks reativos.
- Observabilidade e monitoramento, em que métricas e alertas reagem a eventos do sistema.

**Quando vale usar:** quando uma mudança num objeto precisa disparar reações em outros, o conjunto de interessados muda com o tempo e o objeto não deve conhecer quem são.

**Quando atrapalha:** com um ou dois interessados fixos, o caderno é exagero. Os avisos podem chegar em ordem imprevisível, é difícil rastrear quem reagiu a quê, e um observer esquecido na lista pode causar vazamento de memória ou reações inesperadas.

## Como fica sem o padrão e com o padrão (mesmo cenário)

**Sem o padrão:**
- Os clientes perguntam toda hora (polling), gastando tempo da doceira e fazendo viagens à toa.
- Ou a doceira avisa um por um, e o código dela passa a conhecer cada cliente e o que ele quer. Cliente novo ou mudança de gosto exige mexer nela.

**Com o padrão:**
- A doceira só mantém a lista e avisa todo mundo de uma vez.
- Cada cliente decide sozinho o que fazer.
- Entrar ou sair da lista não muda nada na rotina dela.

## Pontos fortes
- **Baixo acoplamento:** o Subject só conhece a interface do Observer, não as classes concretas.
- **Aberto a extensão:** novos observers entram sem alterar o Subject (princípio aberto/fechado).
- **Relações dinâmicas:** observers entram e saem em tempo de execução.
- **Broadcast automático:** uma única notificação atinge todos os interessados, sem polling.

## Pontos fracos
- **Ordem de notificação imprevisível:** não dá para contar com a ordem em que os observers são avisados.
- **Vazamento de memória:** observers que não são removidos (o "lapsed listener") continuam referenciados pelo Subject.
- **Atualizações em cascata:** um observer que muda outro Subject pode gerar uma corrente difícil de depurar.
- **Custo de notificação:** com muitos observers, avisar todo mundo pode ficar caro, mesmo para quem não se importa com aquela mudança.
- **Complexidade desnecessária:** para poucos casos fixos, vira burocracia.

## Roteiro dos slides (uma palavra no máximo por slide, sem texto)

| # | O que aparece | Palavra | O que o grupo conta |
|---|---|---|---|
| 1 | Uma doceria pequena de bairro, fachada simpática | — | Momento 1: Dona Lurdes, doceira em Pelotas, e seu pastel de Santa Clara |
| 2 | Um pastel dourado saido do forno | quente | O pastel só vale a pena quente, e a fornada sai em horário incerto |
| 3 | Três figuras na porta: uma velinha, um entregador e uma cafeteria | — | Cafeteria, Seu Raul e Dona Cida: todos querem saber da mesma coisa, cada um para fazer algo diferente |
| 4 | Fila de gente na porta, cara de ansiosa | — | Momento 2: a fama cresce e todos aparecem perguntando "já saiu?" |
| 5 | Doceira com cara de cansada, telefone na mão | — | Momento 3: ela tenta ligar para cada um, com regras diferentes, e se perde |
| 6 | Relógio com ponteiros | Quando? | O problema: ninguém sabe a hora, todos perdem tempo |
| 7 | Um caderno aberto | Caderno | Momento 4: a virada, o caderno de avisos |
| 8 | Um telefone tocando, duas pessoas reagindo de formas diferentes | — | Ela avisa todos de uma vez; cada um faz o que quiser com o aviso |
| 9 | Alguém escrevendo ou riscando o nome | — | Entrar e sair não muda a rotina dela |
| 10 | O caderno com o sino por cima | Observer | Momento 5: a revelação, e a tabela de ligação dita em voz alta |
| 11 | Uma planilha  | — | Momento 6: onde aparece em software, como eventos de interface, notificações e monitoramento |
| 12 | Uma balança | Quando? | Quando vale usar e quando atrapalha |
| 13 | Créditos | — | Integrante e link do repositório |

## Fontes das imagens

| Slide | Origem |
|-------|--------|
|   1   | Canva |
|   2   |https://cdn.pingodoce.pt/wp-content/uploads/2025/02/pasteis-de-santa-clara.jpg |
|   2   | Canva |
|   4   | Canva |
|   5   | Canva |
|   6   | Canva |
|   7   | Canva |
|   8   | Canva |
|   9   | Canva |
|  10   | Canva |
|  11   | Canva |
|  12   | Canva |
|  13   | Canva |
