# Guia do Usuário do Gepetto Race Director

Bem-vindo ao **Gepetto Race Director**, um sistema completo de gerenciamento de corridas de slot car / autorama. O aplicativo integra-se perfeitamente com o sistema de cronometragem por câmera óptica do **Gepetto Slot Car Lap Counter** e os servidores em segundo plano para fornecer telemetria em tempo real, agendamento de baterias, gerenciamento de pilotos, pontuação de campeonatos e histórico de corridas.

---

## 📷 Como Usar a Câmera Gepetto com o Race Director

O **Gepetto Race Director** gerencia as corridas em conjunto com o aplicativo de cronometragem óptica **Gepetto Slot Car Lap Counter**:
* **Montagem da Câmera**: Posicione o dispositivo com o app Lap Counter (smartphone ou PC com webcam USB) em uma ponte acima da linha de largada/chegada.
* **Rede**: Certifique-se de que ambos os dispositivos estejam conectados na **mesma rede Wi-Fi local** (se ambos rodarem em PC, podem rodar no mesmo PC).
* **Configuração da Pista**: A pista padrão definida no Race Director já vem pré-configurada de fábrica (*plug and play*). Para pistas customizadas, acesse **Setup -> Pistas** e adicione **`+ Câmera Gepetto`** na seção Interface de Cronometragem por Câmera.
* **Verificar Conexão**:
  1. A partir da tela de **Início**, selecione **Direção de Corrida**, escolha a pista e clique em **🏁 Inicializar Sessão de Corrida**.
  2. Na tela de **Corrida Ativa**, verifique o **Ícone de Status da Câmera** verde na barra superior.
  3. Clique em **`📷 SNAP`** para capturar a imagem de calibração e confirmar a comunicação bidirecional.
* **Sincronização**: Iniciar uma bateria sincroniza a contagem regressiva e a detecção de voltas em tempo real.

---

## 🚀 Início Rápido: Iniciando sua Primeira Corrida

1. **Verificar o Status do Servidor**: Certifique-se de que o selo no canto superior direito exiba `SERVER ONLINE`. Se estiver offline, vá em **Configurações**, ative **Iniciar servidor local** (ativado por padrão no Desktop; desativado por padrão no Android para economizar bateria) e reinicie a aplicação.
2. **Adicionar Dados de Configuração**: Cadastre pilotos em **Setup -> Pilotos**, crie uma pista em **Setup -> Pistas** e defina um formato em **Setup -> Corridas**.
3. **Configurar a Direção de Corrida**: A partir da tela de **Início**, selecione **Direção de Corrida** e defina seus pilotos participantes, a pista e o formato de corrida.
4. **Conectar a Câmera Gepetto (Para Corridas Reais)**: A **Câmera Gepetto** no **Lap Counter** deve estar na mesma rede que o **Race Director**, e a tela da câmera nele deve estar aberta antes de iniciar uma corrida real. (Claro, se for apenas uma demonstração, isso não é necessário).
5. **Inicializar e Iniciar a Corrida**: Clique em **🏁 Inicializar Sessão de Corrida** e pressione **▶️ Iniciar** na tela de **Corrida Ativa**.

---

## 🏁 Tela de Direção de Corrida

A tela de **Direção de Corrida** é acessada selecionando **Direção de Corrida** a partir da tela de **Início**.

### 📱 Layouts Adaptativos
* **Desktop e Paisagem Panorâmica (≥ 720dp)**: Layout em 2 colunas (**Pilotos de Corrida** à esquerda, **Configurador da Sessão** à direita).
* **Mobile em Retrato e Compacto (< 720dp)**: Layout em abas (**🏁 Controle da Corrida** e **👥 Pilotos de Corrida (N)** com botão de atalho `"Pronto, ir para Configuração 🏁"`).

### 1. Pilotos de Corrida (Grupo de Pilotos)
* **`+` / `−`**: Move pilotos entre a lista de participantes e a reserva.
* **Adicionar Todos / Remover Todos**: Gestão rápida da escalação.
* **Aleatório**: Embaralha a lista para rotações justas de bateria.
* **Barra de Busca**: Filtragem rápida de pilotos.

### 2. Configurador da Sessão de Corrida
* **Seletor de Banco de Dados Ativo** *(Apenas Administrador)*.
* **Seleção de Campeonato**: Pontos vinculados a uma liga ou **Nenhum (Avulsa)**.
* **Modo Corrida ou Evento**: Alterne entre corridas individuais (`Corrida`) ou torneios (`Evento`).
* **Seleção de Pista**: Com selo de câmeras ópticas (📷).
* **Ativar Modo Demonstração**: Simulação de telemetria por software.
* **🏁 Inicializar Sessão de Corrida**: Inicializa a corrida e abre o painel ao vivo.

---

## ⏱️ Corrida Ativa: Cronometragem da Bateria ao Vivo e Classificação (`Corrida Ativa`)

### 📱 Layouts Adaptativos do Painel
* **Desktop e Paisagem Panorâmica (≥ 720dp)**: Tabela de telemetria completa à esquerda, coluna escalada à direita (bandeira, contador de baterias, classificação, recordes e próxima bateria).
* **Mobile em Retrato e Compacto (< 720dp)**: Barra superior com menu de exportação, status de bandeira e bateria, barra de ações e cartões de fenda roláveis.

### 🕹️ Barra de Ferramentas de Ação
* **`📷 SNAP`** / **`🛑 STOP`**: Captura ou desconexão de câmera óptica.
* **`▶️ Iniciar` / `⏸️ Pausar` / `▶️ Retomar`**: Inicia contagem regressiva, pausa ou retoma a corrida.
* **`⏩ Próxima Bateria`**: Avança para a próxima bateria agendada.
* **`🔄 Reiniciar Bateria`**: Zera o cronômetro e as voltas da bateria atual.
* **`⏭️ Pular Bateria`**: Conclui a bateria imediatamente sem registrar mais voltas.
* **`⏳ Adiar Bateria`**: Move a bateria para o final do cronograma.
* **`🏁 Finalizar Corrida`**: Conclui a corrida e salva os resultados finais.

### Menu de 3 Pontos (Exportar)
* **Salvar Corrida**, **Exportar para CSV**, **Exportar para Excel**, **Exportar para PDF**.

---

## 🏆 Tabela de Classificação ao Vivo (`ActiveLeaderboardView`)
* **Retrato**: 1 piloto por linha com métricas completas.
* **Paisagem**: 2 pilotos por linha em grade de cartões.
* **Visualização Compacta** vs. **Visão Tela Grande**.
* Medalhas de pódio, cores de fenda, voltas, diferenças, médias, medianas e medidores de combustível.

---

## 🏎️ Cronometragem Individual de Fenda (`ActiveLaneView`)
* **Banner Principal**: Nome, posição ao vivo, voltas e diferenças.
* **Cartões de Tempo (1 linha com 4 valores)**: **ÚLTIMA VOLTA**, **MELHOR VOLTA**, **MÉDIA**, **CONSTÂNCIA**.
* **Status de Combustível**, **Tabela de Voltas com Gráfico Sparkline**, **Comparação de Recordes** e **Seletor de Fendas (`[L1]`, `[L2]`, ...)**.
* Durante uma parada no box, o medidor de combustível fica ciano, exibe **PIT** e o nível de combustível aumenta em tempo real.

---

## 👤 Setup de Pilotos (`Setup -> Pilotos`)
Cadastro e manutenção de perfis de pilotos.

---

## 🏎️ Setup e Editor de Pistas (`Setup -> Pistas`)
Configuração de pistas de 1 a 8 fendas, cores, comprimentos e cronometragem óptica por câmera Gepetto.

---

## 🏁 Setup de Corridas (`Setup -> Corridas`)
Formatos de rotação: Round Robin, Friendly Round Robin, European Round Robin, Single Heat, Single Heat Solo, Single Heat Solo All Lanes, Single Heat Solo All Lanes Accumulate.

---

## 👥 Setup de Equipes, Eventos e Campeonatos (`Setup`)
Gestão de equipes, eventos multietapas e campeonatos com regras de descarte de pontuação.

---

## 🔍 Busca no Banco de Dados (`Histórico -> Busca`)
Pesquisa unificada em tempo real de pilotos, pistas, corridas, eventos, campeonatos e equipes.

---

## 🏁 Histórico de Corridas (`Histórico -> Histórico de Corridas`)
Arquivo cronológico de todas as corridas concluídas com telemetria detalhada e exportação CSV.

---

## 🛡️ Setup de Usuários (`Setup -> Usuários`)
Gerenciamento de contas e papéis de acesso (**Admin**, **Director**, **None**).

---

## ⚙️ Configurações do Sistema (`Configurações`)
Temas visuais (Claro/Escuro/Sistema), seleção de idioma, servidor local (estação principal vs. tela secundária; ativado por padrão no Desktop e desativado no Android, porta 8077, serviço racedirector para telas de público e TVs com o Billboard do Lap Counter) e gerenciamento de banco de dados na zona de perigo (apenas Admin) (exportação/importação .zip e redefinição de fábrica).
