# ⏱️ Corrida Ativa: Cronometragem da Bateria ao Vivo & Classificação (Leaderboard)

A tela de **Corrida Ativa** é o centro de comando principal com **Cronometragem da Bateria ao Vivo (Heat Live Timing)** e a **Classificação (Leaderboard)**:

---

## 📱 Painel de Cronometragem da Bateria ao Vivo

* **Desktop e Paisagem Larga (≥ 720dp)**:
  - **Área Esquerda (Expandida)**: **Tabela de Cronometragem da Bateria ao Vivo** com dados das fendas (número, cor, piloto, voltas, melhor volta, última volta, tempo total e medidor com porcentagem de combustível ao vivo quando a simulação de combustível está ativa). Clicar em uma linha abre a **Cronometragem Individual de Fenda** (`ActiveLaneView`).
  - **Área Direita (Coluna)**:
    1. **Painel de Bandeiras**: Bandeira de corrida animada (`GREEN`, `YELLOW`, `RED`, `WHITE`, `FINISH`).
    2. **Contador de Baterias**: Progresso (`HEAT X OF Y`).
    3. **Classificação Vertical**: Resumo ao vivo com a porcentagem de combustível de cada piloto quando a simulação está ativa. Clicar abre a **Classificação Completa** (`ActiveLeaderboardView`).
    4. **Painel de Recordes**: Recorde de volta de todos os tempos, melhor pontuação, melhor volta da corrida e da bateria.
    5. **Prévia da Próxima Bateria**: Pilotos e fendas escalados.
* **Mobile Retrato e Compacto (< 720dp)**:
  - **Barra de Cabeçalho**: Nome da corrida, status, menu de 3 pontos e botão **"Toque para Classificação Completa ↗"**.
  - **Linha de Status**: Bandeira e contador de baterias lado a lado.
  - **Barra de Ações**: Botões de controle de prova.
  - **Cartões de Cronometragem da Bateria**: Cartões deslizáveis por fenda com medidor e porcentagem de combustível quando a simulação está ativa.

---

## 🕹️ Controles da Barra de Ações

* **`📷 SNAP`** *(com Câmera Gepetto conectada)*: Captura uma imagem de referência para calibração.
* **`🛑 STOP`** *(com Câmera Gepetto conectada)*: Durante o período de permitir terminar, o botão **Parar (Câmera)** encerra a bateria imediatamente e atribui uma fração de `0` aos carros que ainda não cruzaram a linha de chegada. Nos demais estados, interrompe o processamento óptico.
* **`▶️ Iniciar` / `⏸️ Pausar` / `▶️ Retomar`**:
  - `Iniciar`: Inicia a contagem regressiva para a bateria atual.
  - `Pausar`: Pausa o cronômetro e ativa a bandeira amarela sem enviar comando de parada à câmera (permitindo que as finalizações na câmera continuem).
  - `Retomar`: Retoma uma bateria pausada.
* **`⏩ Próxima Bateria`**: Conclui a bateria atual e avança para a próxima.
* **`🔄 Reiniciar Bateria`**: Zera o cronômetro e voltas para reiniciar a bateria.
* **`⏭️ Pular Bateria`**: Encerra a bateria sem registrar mais voltas.
* **`⏳ Adiar Bateria`**: Move a bateria atual para o final da programação.
* **`🏁 Encerrar Corrida`**: Finaliza toda a corrida e abre os resultados finais.

### Diálogo Manual de Voltas Fracionadas
Quando `NoneManualSegments` está ativo, uma janela modal se abre automaticamente ao término da bateria em todas as telas do Race Director e na câmera. Os comissários ajustam as porcentagens (0..99) usando botões passo a passo `-10 / -1 / +1 / +10`. O primeiro envio a partir de qualquer cliente ou da câmera resolve a bateria.

---

## 🏆 Classificação / Leaderboard (`ActiveLeaderboardView`)

* **Layouts**:
  - **Retrato**: 1 piloto por linha com métricas completas.
  - **Paisagem**: 2 pilotos por linha em grade de cartões.
* **Modos de Exibição**:
  - **Visão Compacta**: Densidade máxima de pilotos visíveis.
  - **Visão em Cartões**: Cartões amplos de alto contraste para telões de boxes.

---

## 🏎️ Cronometragem Individual de Fenda (`ActiveLaneView`)

Clicar em um cartão ou linha de fenda abre a **Cronometragem Individual de Fenda**:
* **Painel de Desempenho**: Nome do piloto, equipe, cor da fenda, posição e intervalos.
* **Métricas**: Última volta, melhor volta, média e consistência.
* **Combustível**: Nível do tanque e taxa de consumo em tempo real. Durante uma parada no box, o cartão de combustível fica ciano, exibe **PIT** e o nível de combustível aumenta em tempo real.
* **Tabela de Voltas & Sparkline**: Tabela cronológica de voltas com gráfico de tendência de ritmo.

> **📱 Android — Arquivos Exportados:**
> Todos os arquivos exportados são salvos diretamente na pasta **Downloads** do seu dispositivo:
> - CSV: `{NomeCorrida}_export.csv`
> - Excel: `{NomeCorrida}_export.xlsx`
> - Relatório: `{NomeCorrida}_report.html`
