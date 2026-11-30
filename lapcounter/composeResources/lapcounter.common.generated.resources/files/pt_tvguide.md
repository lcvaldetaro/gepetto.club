# Guia de Controle da Corrida pelo Controle Remoto da Android TV e Fire TV

Transforme sua TV de tela grande em um painel interativo de telemetria para espectadores e console de direção de prova. Ao executar o Gepetto Slot Car Lap Counter na **Android TV** ou no **Amazon Fire TV**, você pode visualizar a telemetria ao vivo e controlar as baterias diretamente usando o controle remoto da sua TV.

---

## 📺 Visão Geral e Conexão com a Pista

* **Painel de Espectadores ao Vivo**: A tela Painel exibe classificações ao vivo em tela cheia, voltas do líder, telemetria dos pilotos, tempos de volta e animações das bandeiras da corrida.
* **Conexão Wi-Fi Automática**: Quando conectada à mesma rede Wi-Fi local do dispositivo da Câmera, a TV descobre e se conecta à pista automaticamente via WebSockets (mDNS / Bonjour) sem necessidade de configuração manual.
* **Automação de Energia da Pista**: Quando pareada com um Smart Switch Shelly, os comandos do controle remoto ligam e desligam a energia da pista automaticamente durante largadas, paradas de pista e finais de bateria.

---

## 🎮 Controlando Corridas com o Controle Remoto da TV

Na tela Painel, você pode controlar a corrida usando os botões padrão de reprodução do controle remoto da TV, sem precisar tocar no celular ou mouse:

| Botão do Controle | Ação | Comportamento e Descrição |
|---|---|---|
| **Reproduzir / Play (▶)** | **Iniciar / Retomar Bateria** | Inicia a contagem regressiva sonora de 5 segundos (5... 4... 3... 2... 1...). Em 0 segundos, a energia é ligada e a corrida começa. Se a bateria estiver pausada em bandeira amarela, pressionar Play inicia a contagem de 5 segundos para retomar. |
| **Pausar (⏸) / Parar (⏹)** | **Parada de Pista (Bandeira Amarela)** | Interrompe a corrida imediatamente, corta a energia elétrica da pista, aciona a bandeira amarela e emite o anúncio de voz localizado (*"Bandeira amarela, parada de pista!"*). Se pressionado durante uma contagem regressiva, cancela a contagem. |
| **Play / Pause (⏯)** | **Alternância Inteligente** | Controles com tecla única combinada de Play/Pause se adaptam inteligentemente ao estado atual da corrida: inicia a bateria se estiver parado; aciona bandeira amarela se estiver correndo; retoma se estiver pausado; cancela a contagem se estiver em andamento. |
| **Retroceder (⏮ / <<)** | **Limpar Voltas da Bateria** | Limpa as voltas e cronômetros da bateria atual (`CLEAN`). Estritamente desabilitado durante corridas, pausas ou contagens regressivas. |
| **Avanço Rápido (⏭ / >>)** | **Capturar Foto de Referência** | Captura uma nova foto de linha de base na Câmera (`TAKE_PICTURE`). Estritamente desabilitado durante corridas, pausas ou contagens regressivas. |

---

## 🎯 Chromecast e Controles Minimalistas (Barra Universal com D-Pad)

Controles minimalistas (como o controle do **Chromecast com Google TV**) não possuem botões dedicados de Play, Pause, Retrocesso ou Avanço Rápido.

Para garantir controle completo em qualquer dispositivo de TV:
1. Pressione **D-Pad Para Baixo** no controle remoto para mover o foco para a barra de controle inferior na tela Painel.
2. Use **D-Pad Esquerda / Direita** para navegar entre:
   * **Iniciar / Parada de Pista**: Botão verde de Play para iniciar/retomar; botão amarelo de Pause para chamar bandeira amarela; botão vermelho para cancelar a contagem.
   * **Limpar Voltas**: Limpa o progresso da bateria atual quando a corrida estiver parada.
   * **Capturar Foto**: Captura a referência dos sensores ópticos quando a corrida estiver parada.
3. Pressione **Centro / Selecionar** no controle para acionar o botão em foco. Os botões em foco exibem uma borda ciano de alto contraste e escala ampliada.

---

## 🔒 Travas de Segurança e Integridade da Corrida

Para proteger o progresso da sua corrida contra toques acidentais nos botões:
* **Proteção Durante a Corrida**: Os botões de Limpar e Capturar Foto (tanto atalhos do controle quanto botões na tela) são estritamente desabilitados enquanto uma bateria estiver em andamento (`started == true`).
* **Proteção Durante Parada de Pista**: Quando uma bateria estiver pausada em bandeira amarela, Limpar e Capturar Foto continuam completamente bloqueados para evitar perda de dados enquanto os carros são reposicionados na pista.
* **Bloqueio na Contagem Regressiva**: Limpar e Capturar Foto ficam bloqueados durante contagens ativas de 5 segundos.
