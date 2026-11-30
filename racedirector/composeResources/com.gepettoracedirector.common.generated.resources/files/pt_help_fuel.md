# ⛽ Simulação de Combustível e Paradas nos Boxes

O Race Director simula o consumo de combustível e reabastecimento em paradas nos boxes para corridas de autorama (slot car).

---

## 1. Visão Geral

O sistema de simulação de combustível inclui:
* **Consumo por Tempo de Volta**: Voltas rápidas consomem mais combustível; voltas lentas consomem menos combustível.
* **Detecção de Boxes por Câmera**: As paradas nos boxes são detectadas automaticamente ao cruzar a linha de chegada quando usada a câmera do Lap Counter.
* **Regra de Pane Seca**: Carros que esgotam o combustível recebem bandeira preta e suas voltas deixam de ser pontuadas.
* **Manutenção de Combustível entre Baterias**: Opção para transferir o combustível restante para a próxima bateria ou restaurar o tanque cheio ao início de cada bateria.

---

## 2. Parâmetros de Configuração

A simulação de combustível é configurada em **Setup -> Corridas**:
1. Selecione um formato de corrida e clique em **Editar** (ou clique em **Criar Formato de Corrida**).
2. Abra a aba **"Pontuação e Regras"**.
3. Role até o cartão **"Simulação de Combustível e Paradas nos Boxes"** e ligue a opção **Ativar Simulação de Combustível**.

### Parâmetros

* **Capacidade do Tanque (unidades)**: Capacidade total do tanque de combustível. Padrão: `100.0`.
* **Tempo de Volta de Ref. (s)**: Duração da volta de referência. Andando nesse ritmo, o carro consome exatamente o valor de referência. Padrão: `6.0` segundos.
* **Consumo de Volta de Ref. (unidades)**: Unidades de combustível consumidas em uma volta no tempo de referência. Padrão: `4.0` unidades.
* **Reserva Mínima no Box (unidades)**: Nível máximo de combustível que autoriza o reabastecimento. Acima deste nível, o carro não pode parar nos boxes. Padrão: `25.0` unidades.
* **Tempo Mínimo de Parada no Box (s)**: Tempo de volta mínimo para registrar parada no box. Voltas mais rápidas contam como voltas normais de corrida. Padrão: `10.0` segundos.
* **Tempo Máximo de Parada no Box (s)**: Tempo de volta que concede reabastecimento a 100% do tanque. Voltas mais lentas são tratadas como saídas de pista (sem reabastecimento). Padrão: `16.0` segundos.

---

## 3. Consumo de Combustível por Volta

O combustível consumido em cada volta válida depende do tempo de volta:
* Voltas rápidas exigem mais aceleração e consomem mais combustível.
* Voltas lentas consomem menos combustível.
* O sistema impõe um limite mínimo de consumo igual a 10% da taxa de referência (0.1 × Consumo de Volta de Ref.), garantindo que mesmo voltas lentas consumam combustível.
* O nível de combustível nunca fica negativo.

---

## 4. Paradas nos Boxes e Reabastecimento (Câmera Lap Counter)

Em pistas com a câmera do Lap Counter, as paradas nos boxes são detectadas ao cruzar a linha de chegada:

1. **Checagem de Reserva**: O combustível atual do carro deve estar igual ou abaixo da **Reserva Mínima no Box**.
2. **Janela de Boxes**: O tempo da volta deve ficar entre o **Tempo Mínimo de Parada no Box** e o **Tempo Máximo de Parada no Box**.
3. **Consumo de Pista**: O combustível padrão consumido na volta é descontado.
4. **Reabastecimento**: O tanque é preenchido proporcionalmente ao tempo transcorrido na janela dos boxes:
   * No **Tempo Mínimo de Parada no Box**, nenhum combustível adicional é abastecido.
   * No **Tempo Máximo de Parada no Box**, o tanque é totalmente preenchido a 100% da **Capacidade do Tanque**.
   * Entre o tempo mínimo e máximo, o abastecimento é linear:
     `Combustível Abastecido = (Capacidade do Tanque - Combustível Atual) * (Tempo de Volta - Tempo Mínimo Boxes) / (Tempo Máximo Boxes - Tempo Mínimo Boxes)`
5. **Proteção contra Saídas de Pista**: Voltas superiores ao **Tempo Máximo de Parada no Box** são tratadas como saídas de pista ou atrasos. Nenhum combustível é adicionado.

### Exibição de Combustível em Tempo Real Durante uma Parada no Box

A câmera do Lap Counter não vê o box. O sistema calcula o reabastecimento quando o carro cruza a linha de chegada. Durante a parada no box, as telas de combustível mostram o combustível que o carro recebe se cruzar a linha naquele momento:

* A exibição começa quando o tempo desde a última passagem pela linha atinge o **Tempo Mínimo de Parada no Box** e o combustível está igual ou abaixo da **Reserva Mínima no Box**. O indicador de combustível fica ciano e exibe **PIT**.
* No **Tempo Mínimo de Parada no Box**, o valor primeiro diminui pelo combustível gasto em uma volta de pista. Em seguida, o valor aumenta até o **Tempo Máximo de Parada no Box**. Nesse momento, o tanque fica cheio.
* Quando o carro cruza a linha de chegada, ele mantém o valor exibido na tela.
* Se o carro não cruzar a linha antes do **Tempo Máximo de Parada no Box**, o sistema não adiciona combustível. A tela volta a mostrar o nível de combustível anterior à parada no box.
* O tempo de volta inclui o tempo para dirigir do box até a linha de chegada. Portanto, saia do box antes de a tela mostrar 100%.
* Um carro que para na pista (por exemplo, após uma saída de fenda) também exibe **PIT** se o combustível estiver igual ou abaixo da **Reserva Mínima no Box**. Se esse carro cruzar a linha dentro da janela de boxes, ele recebe combustível.
* Se você pausar a corrida durante uma parada no box, a exibição na tela para. A câmera continua cronometrando a volta. Assim, o combustível na linha de chegada pode ser diferente do valor exibido.

---

## 5. Comportamento em Pane Seca

Quando o combustível do carro chega a zero:
* A fenda recebe o status **BANDEIRA PRETA** (BLACK).
* Pela regra padrão `DO_NOT_COUNT_LAPS`, as passagens subsequentes pela linha de chegada são rejeitadas e não contam na classificação até o carro reabastecer.

---

## 6. Telemetria e Telas de Usuário

* **Corrida Ativa (`ActiveRaceView`)**:
  - Cada linha de fenda ocupada exibe uma coluna ou selo de combustível com barra de progresso e porcentagem.
  - Durante uma parada no box, o indicador fica ciano e exibe **PIT** enquanto o nível de combustível aumenta. Isso ocorre em paradas por sensores, paradas no modo Demo e paradas com a câmera do Lap Counter (veja a Seção 4).
  - A classificação vertical exibe um selo ⛽ com a porcentagem de combustível de cada piloto.
* **Visão de Fenda Individual (`ActiveLaneView`)**:
  - Cartão exclusivo de combustível com barra gráfica.
  - Exibe o nível atual e a porcentagem em relação à capacidade do tanque.
  - Indicadores coloridos: **Verde** (> 40%), **Amarelo** (15%–40%), **Vermelho** (≤ 15%) e **Ciano** durante uma parada no box.
  - Durante uma parada no box, o cartão de combustível exibe **PIT** e o nível de combustível aumenta em tempo real.
  - Estimativa de voltas restantes com base no consumo recente.
* **Classificação (`ActiveLeaderboardView`)**:
  - Cartões completos de piloto mostram um bloco com a porcentagem de combustível.
  - Cartões compactos mostram o ícone ⛽ com a porcentagem de combustível.
