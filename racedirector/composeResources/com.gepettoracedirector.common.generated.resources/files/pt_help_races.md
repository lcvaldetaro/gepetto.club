# 🏁 Setup de Corridas (`Setup -> Corridas`)

A tela de **Setup de Corridas** define modelos reutilizáveis de regras, formatos de pontuação, parâmetros de cronometragem e rotações de baterias. Ao criar ou editar um formato (+ Adicionar Formato), as configurações estão organizadas em três abas: **Geral**, **Tempo e Voltas** e **Pontuação e Regras**.

---

## 1. Configurações Gerais (`Aba 1`)

* **Nome do Formato**: Nome descritivo para o modelo de corrida (ex.: *"Club GT3 20 Voltas"*, *"Classificação Cronometrada 3 Minutos"*).
* **Pista Associada**: Seleciona a pista vinculada a este formato, estabelecendo o número de fendas físicas (1 a 8 fendas) e propriedades da pista.
* **Sessão de Treino**: Quando ativado, a corrida roda como treino livre sem pontuação e não soma pontos para as tabelas de campeonato.

### Estilos de Rotação de Baterias
As rotações definem como os pilotos participantes são distribuídos nas baterias e designados para as fendas físicas da pista. O Race Director suporta **9 mecanismos de rotação**:

1. **Round Robin (`RoundRobin`)**:
   * **Como funciona**: O formato padrão e equitativo. Cada piloto corre sequencialmente em todas as fendas da pista (1 → 2 → 3 → ... até 8 fendas).
   * **Descansos**: Quando há mais pilotos do que fendas, os pilotos se revezam em descansos periódicos numa rotação cíclica equilibrada.
   * **Ideal para**: Corridas de clube competitivas e campeonatos oficiais onde todo piloto deve correr em todas as fendas.

2. **Friendly Round Robin (`FriendlyRoundRobin`)**:
   * **Como funciona**: Formato de Round Robin social para corridas com mais pilotos do que fendas. Inverte a ordem dos pilotos em descanso para evitar pausas consecutivas e confrontos repetidos contra os mesmos adversários.
   * **Ideal para**: Corridas amigáveis, noites de clube e grupos com níveis mistos de pilotagem.

3. **European Round Robin (`EuropeanRoundRobin`)**:
   * **Como funciona**: Rotação alternada seguindo as regras tradicionais dos clubes europeus de automodelismo slot. Os pilotos alternam entre fendas ímpares em ordem crescente e fendas pares em ordem decrescente (ex.: 1 → 3 → 4 → 2 em pista de 4 fendas; 1 → 3 → 5 → 6 → 4 → 2 em pista de 6 fendas).
   * **Ideal para**: Transições suaves entre fendas internas, externas e centrais.

4. **Bateria Única (`SingleHeat`)**:
   * **Como funciona**: Formato de tiro único (sprint/mata-mata). Os pilotos são distribuídos igualmente entre as baterias e cada piloto compete em **exatamente uma** bateria.
   * **Ideal para**: Sprints rápidos, baterias preliminares e finais diretas.

5. **Bateria Única Solo (`SingleHeatSolo`)**:
   * **Como funciona**: Tomada de tempo individual ou classificação. É gerada uma bateria por piloto em uma fenda designada (**Solo Lane Index**). As outras fendas ficam vazias.
   * **Ideal para**: Classificação em fenda única, testes de velocidade máxima e acerto de carros.

6. **Bateria Única Solo - Todas as Fendas (`SingleHeatSoloAllLanes`)**:
   * **Como funciona**: Treino solo onde o piloto é atribuído a **todas as fendas simultaneamente**. As voltas são registradas em qualquer sensor que o carro cruzar.
   * **Ideal para**: Treino livre, calibração de sensores e testes de pista.

7. **Bateria Única Solo - Todas as Fendas Acumuladas (`SingleHeatSoloAllLanesAccumulate`)**:
   * **Como funciona**: Similar ao formato *Todas as Fendas*, mas voltas e pontuações acumulam progressivamente ao longo de várias sessões consecutivas.
   * **Ideal para**: Desafios de resistência solo e tomadas de tempo cumulativas.

8. **Sequência Personalizada (Round Robin) (`CustomRoundRobin`)**:
   * **Como funciona**: Rotação cíclica seguindo uma ordem física de fendas personalizada (ex.: 1 → 3 → 2 → 4), permitindo descansos programados (`0`) para tarefas de recolocador de carros.
   * **Editor**: Construtor visual interativo para ordenar fendas, com opções para salvar e carregar padrões pré-definidos.
   * **Ideal para**: Clubes com progressões não convencionais ou escalas de fiscais obrigatórias.

9. **Matriz Personalizada (Tabela de Participantes) (`Custom`)**:
   * **Como funciona**: Utiliza tabelas pré-configuradas (como tabelas USRA, ISRA ou de clube) com designações exatas bateria por bateria conforme o número de participantes.
   * **Editor**: Seleção de tabelas correspondentes ao número de fendas e atalho para o designer de matrizes em Rotações Personalizadas.
   * **Ideal para**: Campeonatos oficiais com regulamentos estritos de formação de baterias.

---

## 2. Tempo e Voltas (`Aba 2`)

Configura o critério de término das baterias, a atuação da alimentação elétrica e a classificação interna de cada bateria.

### Método de Término da Bateria
* 🏁 **Por Voltas (`Lap`)**: A bateria termina quando um piloto atinge o número especificado de voltas.
* ⏱ **Por Tempo (`Timed`)**: A bateria dura uma contagem regressiva fixa em segundos.

### Valor de Término (Voltas / Duração)
* **Contagem de Voltas** (Por Voltas): Quantidade de voltas para concluir a bateria (ex.: `15` voltas).
* **Duração da Corrida** (Por Tempo): Duração total em segundos (ex.: `180` segundos = 3 minutos). O editor exibe o tempo formatado em minutos e segundos em tempo real.

### Voltas Fracionárias Finais (Fractional Last Laps)
Controla como voltas incompletas são pontuadas e se os carros retardatários podem completar a volta em curso ao término da bateria. Utiliza o sistema unificado de 3 interruptores do Lap Counter:

* **Voltas Fracionárias Finais** (Interruptor):
  - **DESLIGADO**: Voltas fracionárias desativadas. Apenas voltas completas contam. A energia da pista é cortada instantaneamente em todas as fendas.
  - **LIGADO**: Voltas incompletas são creditadas como frações decimais (0..99 centésimos de volta).
* **Cálculo Automático** (Interruptor, visível quando Voltas Fracionárias Finais está LIGADO):
  - **DESLIGADO (Entrada Manual)**: A energia é cortada imediatamente ao final da bateria. Um diálogo com botões `-10 / -1 / +1 / +10` (0..99) abre em todas as telas do Race Director e do Lap Counter para que os fiscais registrem as posições observadas.
  - **LIGADO (Automático)**: O sistema calcula as frações automaticamente com base nos dados de cronometragem.
* **Permitir Terminar (Allow Finish)** (Interruptor, visível quando Cálculo Automático está LIGADO):
  - **DESLIGADO (Corte Imediato)**: A energia corta imediatamente. As frações são estimadas pelo tempo ativo e volta média.
  - **LIGADO (Completar Volta em Curso)**: A energia permanece ligada sob bandeira quadriculada até que cada carro cruze a linha mais uma vez para computar a fração exata.

### Classificação e Desempate da Bateria
* **Método de Classificação da Bateria**: Critério para ordenar os pilotos dentro da bateria:
  * `LAP_COUNT`: Pelo número de voltas completadas (da maior para a menor).
  * `FASTEST_LAP`: Pela melhor volta rápida registrada na bateria (menor tempo primeiro).
  * `TOTAL_TIME`: Pelo tempo total de corrida decorrido.
* **Desempate da Bateria**: Critério aplicado em caso de empate:
  * `FASTEST_LAP_TIME`: A volta individual mais rápida desempata.
  * `MEDIAN_LAP_TIME`: O tempo de volta mediano desempata (insensível a acidentes isolados).
  * `AVERAGE_LAP_TIME`: A média de tempo por volta na bateria desempata.

---

## 3. Pontuação e Regras (`Aba 3`)

Configura o cálculo da classificação geral da corrida, descartes de baterias e regras de contagem regressiva de hardware.

### Configuração da Classificação Geral
* **Método de Classificação Geral**: Determina como os resultados de todas as baterias são combinados na classificação final da corrida:
  * `LAP_COUNT`: Total acumulado de voltas de todas as baterias.
  * `FASTEST_LAP`: Volta mais rápida absoluta registrada ao longo de toda a prova.
  * `TOTAL_TIME`: Tempo total acumulado de corrida.
  * `AVERAGE_LAP`: Média geral dos tempos de volta nas baterias pontuadas.
* **Desempate Geral**: Critério de desempate para a classificação final (`FASTEST_LAP_TIME`, `MEDIAN_LAP_TIME` ou `AVERAGE_LAP_TIME`).
* **Descarte de Baterias (Dropped Heats)**: Quantidade das piores baterias a serem descartadas para cada piloto no cálculo final (ex.: `1` pior bateria descartada).

### Regras de Cronometragem e Largada (Segundos)
* **Volta Mínima (s)**: Filtro contra disparos falsos de sensores (ex.: `2,0` s). Qualquer passagem detectada abaixo desse tempo é descartada como ruído elétrico ou reflexo óptico.
* **Tempo de Largada (s)**: Duração da contagem regressiva em segundos do momento que Iniciar é acionado até a bandeira verde (ex.: `5,0` s).
* **Aleatorizador de Largada (s)**: Variação aleatória máxima somada à contagem de largada (ex.: `2,0` s) para evitar que pilotos queimem a largada.
* **Tempo de Relargada (s)**: Contagem regressiva ao retomar a corrida após uma pausa ou interrupção (ex.: `3,0` s).
* **Aleatorizador de Relargada (s)**: Variação aleatória máxima na relargada.
* **Avanço Automático (Auto Advance) (s)**: Tempo de intervalo entre baterias. Se for maior que `0`, o sistema avança automaticamente para a próxima bateria e inicia a largada quando o intervalo expirar.

### Simulação de Combustível e Paradas nos Boxes
Simula o consumo de combustível e paradas nos boxes para corridas analógicas.
* **Ativar Simulação de Combustível**: Liga ou desliga a simulação de combustível na corrida.
* **Capacidade do Tanque (unidades)**: Quantidade máxima de combustível que o carro pode comportar (padrão: `100.0`).
* **Tempo de Volta de Ref. (s)**: Duração da volta de referência que consome exatamente a taxa de consumo de referência (padrão: `6.0`).
* **Consumo de Volta de Ref. (unidades)**: Combustível consumido em uma volta no tempo de referência (padrão: `4.0`). Voltas mais rápidas gastam mais combustível.
* **Reserva Mínima no Box (unidades)**: Nível máximo de combustível que autoriza a entrada nos boxes (padrão: `25.0`). O carro não reabastece se estiver com nível acima deste valor.
* **Tempo Mínimo de Parada no Box (s)**: Duração mínima da volta para registrar parada no box (padrão: `10.0`).
* **Tempo Máximo de Parada no Box (s)**: Duração da volta que concede reabastecimento completo a 100% (padrão: `16.0`). Voltas mais lentas são tratadas como saídas de pista e não reabastecem.
* **Detecção por Câmera**: Em pistas usando a câmera do Lap Counter, os pit stops são detectados automaticamente quando os tempos de volta caem na janela dos boxes. Durante a parada no box, as telas de combustível mostram o reabastecimento em tempo real. Veja o guia **Combustível e Pit Stops**.

