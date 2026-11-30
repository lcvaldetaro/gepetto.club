# 📷 Como Usar a Câmera Gepetto com o Race Director

O **Gepetto Race Director** funciona de forma totalmente integrada como aplicativo companheiro do **Gepetto Slot Car Lap Counter**. Nessa configuração, o aplicativo Lap Counter transforma a câmera de um dispositivo (smartphone, tablet ou PC com webcam USB) em uma ponte de sensores ópticos de contagem de voltas, enquanto o Race Director gerencia as regras de corrida, rotações de baterias, placares e toda a telemetria.

---

## 🏗️ 1. Montagem Física da Câmera

1. **Posicionamento da Câmera**: Posicione o dispositivo com câmera (smartphone ou PC com webcam USB em ponte elevada) diretamente acima da linha de largada/chegada, apontando perpendicularmente para baixo sobre as fendas.
2. **Iluminação**: Garanta uma iluminação uniforme e constante sobre a área de detecção para maximizar a precisão da leitura óptica.
3. **Iniciar o App de Câmera**: Abra o aplicativo **Gepetto Slot Car Lap Counter** e ative o modo de cronometragem óptica / ponte de câmera.

---

## 🌐 2. Conexão de Rede e Descoberta

1. **Mesma Rede Local**: Certifique-se de que ambos os dispositivos (o computador/dispositivo com o **Race Director** e o dispositivo com o **Lap Counter**) estejam conectados à **mesma rede Wi-Fi** ou sub-rede local. (Nota: Se tanto o Lap Counter quanto o Race Director estiverem rodando em PCs, eles também podem rodar no mesmo PC.)
2. **Descoberta Automática**: A câmera do Lap Counter anuncia automaticamente sua presença na rede local usando mDNS e WebSockets de alta velocidade.

---

## 🛠️ 3. Configuração da Câmera na sua Pista

> **Dica**: A **pista padrão** definida no Race Director já vem pré-configurada para a **Câmera Gepetto** pronta para uso (*plug and play*)! Basta que ambos os dispositivos estejam conectados na mesma rede local.

No entanto, caso queira alterar configurações, adicionar câmeras extras ou criar uma nova pista personalizada:
1. Acesse **Setup -> Pistas** no Race Director.
2. Selecione a sua pista e clique em **Editar Pista** (ou crie uma nova em **`+ Adicionar Pista`**).
3. Na seção **Interface de Cronometragem por Câmera**, clique em **`+ Câmera Gepetto`**.
4. Defina o nome do serviço ou mantenha o valor padrão para descoberta automática.
5. Clique em **Salvar Pista**.

---

## 🔍 4. Como Verificar se Estão Conectados

Siga estes passos para confirmar que o Race Director e a Câmera Gepetto estão conectados e comunicando-se perfeitamente:

1. **Inicializar uma Corrida**:
   - Selecione **Direção de Corrida** (a partir do menu superior no Desktop ou na barra de navegação no Mobile/Tablet).
   - Selecione a pista configurada e adicione os pilotos participantes.
   - Clique em **🏁 Inicializar Sessão de Corrida**.
2. **Verificar a Barra de Ferramentas da Corrida Ativa**:
   - Quando a tela de **Corrida Ativa** abrir, observe o **Ícone de Status da Câmera** na barra superior. Um ícone de câmera verde ou o selo `CONNECTED` indica que a conexão WebSocket está ativa e transmitindo dados.
3. **Testar Captura de Calibração (`📷 SNAP`)**:
   - Clique no botão **`📷 SNAP`** na barra de ferramentas.
   - O Race Director enviará um comando ao dispositivo de câmera para capturar uma nova imagem de fundo para calibração.
   - A captura bem-sucedida comprova a comunicação bidirecional ativa entre o Race Director e a câmera.

---

## 🏎️ 5. Realizando Baterias e Cronometragem ao Vivo

* **Largadas Sincronizadas**: Clique em **▶️ Iniciar** no Race Director (ou inicie diretamente pelo aplicativo Lap Counter). A contagem regressiva e os cronômetros iniciam em perfeita sincronia.
* **Detecção Instantânea de Voltas**: Conforme os carros cruzam a linha de chegada sob a câmera, os impulsos ópticos são enviados ao Race Director em tempo real.
* **Telemetria ao Vivo**: O Race Director calcula imediatamente tempos de volta, melhores voltas, intervalos em relação ao líder e atualiza todos os painéis e placares para espectadores.

---

## ⏱️ 6. Sincronização de Voltas Fracionadas e Prioridade

* **Sincronização Automática**: O Race Director sincroniza automaticamente o modo de voltas fracionadas (`NoneAutoSegments`, `SingleLap`, `NoneManualSegments`) com a câmera no início da corrida.
* **Retenção de Configuração**: A câmera mantém essas configurações mesmo após desconectar do Race Director.
* **Uma Câmera por Pista**: A sincronização de voltas fracionadas suporta uma câmera por pista.
* **Compatibilidade de Versões**: Versões antigas da câmera sem suporte a voltas fracionadas reportam com segurança a fração `0` ao Race Director.
* **Regra de Prioridade**: Em modos automáticos, se a câmera e o Race Director concordam com o número de voltas completadas de uma fenda, o Race Director utiliza a fração fornecida pela câmera. Caso haja discordância no número de voltas, o Race Director utiliza seu próprio cálculo.
