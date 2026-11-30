# Instruções de Configuração da Corrida usando múltiplos dispositivos

Siga estas etapas para realizar uma corrida de autorama com sucesso usando o Contador de Voltas para Autorama Gepetto. Haverá um dispositivo para executar a Câmera, outro para executar o Steward. Opcionalmente, cada piloto pode usar seu próprio dispositivo para executar o módulo do Piloto.

### 1. Registrar Pilotos
Isso só precisa ser feito uma vez e é opcional.

#### 1.1 Usando um celular como câmera
Usando o celular que será usado como câmera, toque no ícone **Pilotos** e adicione todos os pilotos que possam participar dos seus eventos de corrida.

#### 1.2 Usando uma webcam conectada a um computador
Usando o computador que possui a webcam conectada, clique no ícone **Pilotos** e adicione todos os pilotos que possam participar dos seus eventos de corrida.

#### 1.3 Usando um computador para inserir os nomes dos pilotos no dispositivo da câmera remotamente.
Pode ser difícil digitar nomes em um celular pequeno. Portanto, siga estas etapas:
*   No celular que será usado como Câmera, toque no ícone **Câmera** e abra a câmera.
*   No computador, clique no ícone **Pilotos**. Quando a tela de pilotos aparecer, aguarde até que a mensagem na parte inferior mostre que o computador está conectado à câmera.
*   Insira os nomes, e eles serão armazenados no celular usado como câmera.

### 2. Configurar a Pista
No mesmo dispositivo, toque no ícone **Pista** para:
*   Definir o tipo de bateria (**Treino**, **Bateria por Tempo** ou **Bateria por Voltas**).
*   Definir o **Número de Voltas** ou **Duração da Bateria**.
*   Definir as **Cores** para cada fenda.
*   Configurar o **Tempo Mínimo de Volta** e o **Tempo Máximo de Volta** para garantir uma detecção precisa e evitar falsos positivos.
*   Configure o **Aviso de tempo (segundos)** (segundos antes do final da bateria) para corridas por tempo (ou 0 para desativar).
*   Ative **Voltas Finais Fracionadas** para creditar a última volta parcial ao fim da bateria; ative o **Cálculo Automático** para calculá-la pelos tempos de volta (desligado: manual) e, com ele ativo, ative **Permitir Chegada** para manter a pista ligada até cada carro cruzar a linha mais uma vez ou até terminar um tempo limite de segurança. Em uma **Bateria por Voltas**, o aplicativo não espera pelo vencedor.

### 3. Configurar a Corrida
No mesmo dispositivo, toque no ícone **Corrida**:
*   Insira o **Nome da Corrida** (ex: "Corrida Proxy do Texas") e a **Data**.
*   Defina o **Número de Baterias**.
    *   *Nota: Você pode ver um erro até que os pilotos sejam selecionados. O número total de baterias deve ser um múltiplo do número de pilotos.*
*   Toque no ícone **Pilotos** dentro desta tela para selecionar os competidores específicos para este evento.
    *   O número de competidores pode exceder o número de fendas; o aplicativo irá embaralhar e gerar a rotação justa de baterias automaticamente.
*   **Ativar/Desativar Pistas**: Toque em qualquer círculo numerado de pista para ativar ou desativar fendas específicas.
    *   Se for correr com menos competidores do que o total de pistas físicas (ex: 3 competidores em 4 pistas), simplesmente desative as pistas não utilizadas.
    *   Os pilotos farão a rotação justa alternando apenas entre as pistas ativas.
    *   Pistas desativadas são completamente ignoradas durante a prova — a câmera não contará voltas nem tocará sons nelas, e elas ficam esmaecidas no cabeçalho da corrida.

### 4. Posicionar a Câmera
No dispositivo da Câmera, navegue até a tela da **Câmera**:
*   Monte o dispositivo com segurança sobre a pista.
*   Posicione a câmera de modo que cada fenda esteja alinhada com sua respectiva **Zona de Detecção Amarela**.
*   A zona de detecção deve ser colocada um pouco *à frente* da linha física de largada/chegada.

### 5. Iniciar e Gerenciar a Corrida pelo Dispositivo do Steward
Em um **segundo dispositivo**, abra a tela do **Steward**:
*   **Verificar Conexão**: Você deverá ver uma mensagem verde indicando que o dispositivo está conectado com sucesso à câmera via WebSockets.
*   **Foto de Referência (Snap)**: Certifique-se de que não haja carros na pista e toque em "Foto" para capturar a imagem de referência. Você deverá ouvir um som de obturador vindo do dispositivo da câmera.
*   **Iniciar Corrida**: Toque no botão "Iniciar". Você ouvirá uma contagem regressiva de 5 segundos seguida por um sinal de largada!
*   **Chamadas de Pista (Pausar/Retomar)**: Durante a bateria, use o **Botão Liga/Desliga** para Chamadas de Pista (Track Calls). Ao tocar, a corrida pausa temporariamente, a energia da pista é cortada (se o relé inteligente estiver conectado), a detecção óptica para e o tempo congela. Ao tocar novamente, inicia-se uma contagem de 5 segundos para religar a pista com segurança e retomar a corrida sem perder voltas.
*   **Conclusão da Bateria**: Quando a meta de voltas ou tempo for atingida, a bateria se encerra automaticamente e os resultados são salvos e transmitidos a todos os dispositivos conectados (Steward, Pilotos, Billboard).
    *   A classificação geral soma as voltas de cada piloto em todas as baterias. Para as regras, consulte **Exibição de Resultados e Classificação** na aba **Voltas Fracionadas**.

