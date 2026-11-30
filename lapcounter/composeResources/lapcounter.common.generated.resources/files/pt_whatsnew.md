# Novidades no Gepetto Slot Car Lap Counter

Bem-vindo à atualização mais recente! Apresentamos o aplicativo companheiro Race Director Race Management System (RMS), juntamente com melhorias no controle remoto na TV, voltas fracionadas, avisos de tempo, bandeiras personalizáveis, interruptores inteligentes e direção de corrida. Confira o que mudou:

---

## 🏁 Race Director: Aplicativo Companheiro de Gerenciamento de Corridas (RMS)
* **Gerenciamento Completo de Corridas**: O Gepetto Race Director é o aplicativo companheiro oficial de Gerenciamento de Corridas (RMS) para a câmera do Lap Counter.
* **Sincronização Automática com a Câmera**: O Race Director conecta-se diretamente à sua câmera do Lap Counter pela rede Wi-Fi local. A câmera realiza a detecção óptica e cronometragem das voltas, enquanto o Race Director gerencia formatos de corrida, alocação de pistas e pontuação.
* **Rotações Avançadas de Pilotos**: Realize eventos com múltiplos pilotos com rotações automáticas entre todas as pistas, incluindo Round Robin, Round Robin Europeu, Round Robin Amigável e rotações personalizadas.
* **Campeonatos e Bancos de Dados**: Gerencie pilotos, equipes, temporadas, campeonatos por pontos e histórico detalhado das corridas com exportação para Excel e CSV.
* **Telemetria ao Vivo e Telas de Espectadores**: Transmita tabelas de classificação ao vivo e telemetria para TVs, tablets, computadores e navegadores web na rede local.
* **Disponível Agora**: Instale em dispositivos Android pelo Google Play ou execute no Computador (macOS e Windows). Toque no banner do Race Director na tela inicial para saber mais!

---

## 📺 Controle de Corrida pelo Controle Remoto na Android TV e Painel Interativo
* **Controle Total pelo Controle Remoto**: Inicie baterias e acione paradas de pista diretamente do controle remoto da sua Android TV ou Fire TV na tela Painel.
* **Botões Play e Pause**: Pressione Play para iniciar a contagem regressiva de 5 segundos até a largada; pressione Pause ou Stop para acionar imediatamente a bandeira amarela com corte de energia.
* **Alternância Inteligente em Tecla Única**: Controles com botão único Play/Pause iniciam baterias quando parado, acionam bandeira amarela durante a corrida, retomam quando pausado e cancelam contagens em andamento.
* **Atalhos Rápidos de Limpar e Foto**: Pressione Retroceder (<<) para limpar a bateria e Avanço Rápido (>>) para capturar uma nova foto de referência quando a corrida estiver parada.
* **Barra Universal com D-Pad**: Controles minimalistas sem teclas de reprodução (como o Chromecast com Google TV) podem navegar até os botões Iniciar/Parada de Pista, Limpar e Foto usando o D-Pad para baixo.
* **Aviso Visível de Parada de Pista**: Faixa amarela de alta visibilidade "BANDEIRA AMARELA - PARADA DE PISTA" surge no Painel sempre que ocorrer uma interrupção.
* **Anúncios de Voz Localizados**: Ouça alertas sonoros falados em inglês, português, espanhol, alemão, francês ou italiano.
* **Nova Aba "TV" no Guia**: Visite a nova aba "TV" no Guia do Usuário para ver as instruções completas do controle remoto.

---

## 📷 Principais Inovações na Câmera e Controle de Corrida

### 1. Voltas Finais Fracionadas: Pontuação Precisa para Todos os Pilotos
* **Resolução em centésimos de volta**: Os pilotos agora recebem pontuação pela fração incompleta de sua última volta, calculada e exibida na precisão de centésimos de volta (resolução de 1/100 de volta, de 0% a 99%), gerando pontuações exatas como **9.58 voltas**. Em uma bateria por voltas, isso vale para todos os pilotos, exceto o vencedor. Em uma bateria por tempo, vale para todos os pilotos, incluindo o líder.
* **Cálculo automático ou entrada manual**: Ative **Voltas Finais Fracionadas** na **Configuração da Pista** para calcular as frações automaticamente (com ou sem a opção **Permitir Chegada**) ou atribuí-las através dos botões passo a passo `-10 / -1 / +1 / +10` (de 0 a 99) no diálogo ao final da bateria.
* **Classificação**: A classificação geral e os painéis ordenam os pilotos pelo total de voltas de todas as baterias, em centésimos de volta. Se dois pilotos têm o mesmo total, fica à frente o piloto com o menor tempo total. Quando o Race Director controla a corrida, o painel do **Race Director** mostra a classificação do Race Director, que pode usar outras regras de classificação.
* **Guia dedicado**: Visite a aba **Voltas Fracionadas** no Guia do Usuário para ver todos os detalhes, fórmulas de cálculo e regras de classificação.

---

### 2. Aviso de Voz com Tempo Restante em Baterias por Tempo
* **Aviso de Áudio Antecipado**: Em corridas por tempo (`HeatType.TIME`), o aplicativo agora anuncia por voz o tempo restante (ex.: *"Faltam 30 segundos!"* ou *"Falta 1 minuto!"*) antes do término da bateria.
* **Granularidade em Segundos e Atalhos Rápidos**: Na tela **Configuração da Pista**, insira qualquer valor em segundos (precisão de 1 segundo até 10 minutos) ou toque em um dos botões de atalho rápido (`15s`, `30s`, `45s`, `60s`, `90s`, `120s` ou `Desativado` para desligar).
* **Controle nas Configurações**: Uma opção independente em **Configurações (⚙️) -> Notificações de Voz -> Anúncio de aviso do tempo da bateria** permite ativar ou silenciar o aviso mantendo os demais anúncios ativos.
* **Sincronização em Rede**: O aviso sonoro é transmitido de forma autoritativa pela Câmera para todas as telas conectadas de Steward, Billboard e Controle de Corrida via WebSocket.

---

### 3. Bandeiras da Corrida Personalizáveis e Gestão de 5 Estados
Agora você pode personalizar as cores das bandeiras para todos os cinco estados da bateria (Antes da Largada, Em Corrida, Pausado, Última Volta e Finalizado) diretamente em **Configuração da Pista -> Bandeiras da Corrida**. Esta atualização introduz detecção automática de "Última Volta" com bandeira branca e avisos de voz tanto para baterias por voltas quanto por tempo, novos visuais de bandeira tremulando com contorno preto de alto contraste e sincronização contínua das bandeiras nas telas da Câmera, Controle de Corrida, Steward e Billboard.

---

### 4. Automação de Energia da Pista com Tomada Inteligente
* **Compatibilidade com Shelly**: Compatível com interruptores e tomadas inteligentes Shelly de 1ª e 4ª Geração (ex.: Shelly 1, Shelly Plus 1, Shelly Plug).
* **Configuração Fácil via Wi-Fi**: Instale e conecte o dispositivo à sua rede local usando o aplicativo oficial da Shelly e descubra seu endereço IP local atribuído diretamente no aplicativo.
* **Configuração no Aplicativo**: Insira o IP em **Configurações (⚙️) -> Interruptor Inteligente**, toque em **Testar Interruptor** e veja o status online em tempo real.
* **Automação Completa da Corrida**: A energia da pista é ligada aos 0 segundos da contagem regressiva de largada, desligada instantaneamente na pausa de Chamada de Pista e cortada automaticamente ao final da bateria.
* **Guida Dedicado no Manual**: Consulte a nova aba **Interruptor Inteligente** no Guia do Usuário para instruções passo a passo detalhadas.

---

### 5. Controle de Corrida Integrado na Câmera e Telemetria ao Vivo
* **Telemetria Direto na Câmera**: Toque no botão **Controle de Corrida** (ícone de velocímetro) diretamente na tela da Câmera para abrir o painel de classificação ao vivo.
* **Classificação em Tempo Real**: Acompanhe voltas, melhores voltas e diferenças entre pilotos sem precisar de um dispositivo Fiscal/Steward separado.

---

### 6. Ajuste Fino das Zonas de Detecção e Seletores de Sensibilidade
* **Seletor de Altura Uniforme**: Ajuste a altura de todas as zonas de detecção simultaneamente pelo chip na tela (`📐 Altura: [ − ] 20% [ + ]`).
* **Controle Granular de Sensibilidade**: Regule a sensibilidade em incrementos de 1% (`⚡ Sensibilidade: [ − ] 10% [ + ]`) para eliminar voltas falsas ou detectar carros escuros em pistas escuras.
* **Posicionamento Livre**: Arraste as zonas de detecção livremente pela tela para alinhar com linhas de chegada curvas ou desalinhadas.
* **Redefinir Detecção com Diálogo de Confirmação**: A barra inferior traz o botão **Redefinir Detecção** (↺) com caixa de confirmação de segurança (*"Tem certeza de que deseja redefinir a detecção?"*), restaurando com segurança zonas, altura, sensibilidade e linha de base sem riscos de toques acidentais.

