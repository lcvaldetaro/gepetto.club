# Instruções de Configuração da Corrida usando um dispositivo

Siga estas etapas para realizar uma corrida de autorama com sucesso usando o Contador de Voltas para Autorama Gepetto.

### 1. Registrar Pilotos
Usando o dispositivo que será usado para a câmera (um celular ou um computador com uma webcam), toque no ícone **Pilotos** e adicione todos os pilotos que possam participar dos seus eventos de corrida.
Isso só precisa ser feito uma vez e é opcional.

### 2. Configurar a Pista
Toque no ícone **Pista** para:
*   Definir o tipo de bateria (**Treino**, **Bateria por Tempo** ou **Bateria por Voltas**).
*   Definir o **Número de Voltas** ou **Duração da Bateria**.
*   Definir as **Cores** para cada fenda.
*   Configurar o **Tempo Mínimo de Volta** e o **Tempo Máximo de Volta** para garantir uma detecção precisa e evitar falsos positivos.
*   Configure o **Aviso de tempo (segundos)** (segundos antes do final da bateria) para corridas por tempo (ou 0 para desativar).
*   Ative **Voltas Finais Fracionadas** para creditar a última volta parcial ao fim da bateria; ative o **Cálculo Automático** para calculá-la pelos tempos de volta (desligado: manual) e, com ele ativo, ative **Permitir Chegada** para manter a pista ligada até cada carro cruzar a linha mais uma vez ou até terminar um tempo limite de segurança. Em uma **Bateria por Voltas**, o aplicativo não espera pelo vencedor.

### 3. Configurar a Corrida
Toque no ícone **Corrida**:
*   Insira o **Nome da Corrida** (ex: "Corrida Proxy do Texas") e a **Data**.
*   Defina o **Número de Baterias**.
    *   *Nota: Você pode ver um erro até que os pilotos sejam selecionados. O número total de baterias deve ser um múltiplo do número de pilotos.*
*   Toque no ícone **Pilotos** dentro desta tela para selecionar os competidores específicos para este evento.
    *   O número de competidores pode exceder o número de fendas; o aplicativo irá embaralhar e gerar a rotação justa de baterias automaticamente.
    *   Você também pode simplesmente escolher o número de pilotos, para uma corrida com pilotos sem nome.
*   **Ativar/Desativar Pistas**: Toque em qualquer círculo numerado de pista para ativar ou desativar fendas específicas.
    *   Se for correr com menos competidores do que o total de pistas físicas (ex: 3 competidores em 4 pistas), ou precisar desativar uma fenda com defeito, basta desativar as pistas não utilizadas.
    *   Os pilotos farão a rotação justa alternando apenas entre as pistas ativas.
    *   Pistas desativadas são completamente ignoradas durante a prova — a câmera não contará voltas nem tocará sons nelas, e elas ficam esmaecidas no cabeçalho da corrida.

### 4. Posicionar a Câmera
Navegue até a tela da **Câmera** no dispositivo:
*   Monte o dispositivo com segurança sobre a pista.
*   Posicione a câmera de modo que cada fenda esteja alinhada com sua respectiva **Zona de Detecção Amarela**.
*   A zona de detecção deve ser colocada um pouco *à frente* da linha física de largada/chegada.

### 5. Iniciar e Gerenciar a Corrida pela Câmera
Abra a tela da **Câmera**:
*   **Foto de Referência (Snap)**: Certifique-se de que não haja carros na pista e toque no botão com ícone de câmera (**Foto**) na barra inferior. Você ouvirá o som do obturador e o ícone mostrará a bandeira **Antes da largada** (vermelha por padrão).
*   **Iniciar Corrida**: Toque na bandeira para iniciar a contagem regressiva de 5 segundos. Quando a contagem terminar com o sinal sonoro de largada, a corrida começa e o ícone mostra a bandeira **Em andamento** (verde por padrão).
*   **Controle de Corrida e Chamadas de Pista (Pausar/Retomar)**: Toque em **Controle de Corrida** para acompanhar voltas e classificações em tempo real. Se um carro sair da fenda ou houver algum problema na pista, toque no ícone do **Botão Liga/Desliga** para pausar (Chamada de Pista / Track Call) — isso corta a energia da pista (se o relé inteligente estiver configurado), pausa a detecção óptica e congela o cronômetro sem perder voltas. Toque no botão Liga/Desliga novamente para retomar com a contagem de 5 segundos.
*   **Conclusão da Bateria**: Quando a meta de voltas ou tempo for atingida, a bateria termina automaticamente, exibindo a **Bandeira Quadriculada**.
    *   A classificação geral soma as voltas de cada piloto em todas as baterias. Para as regras, consulte **Exibição de Resultados e Classificação** na aba **Voltas Fracionadas**.
*   **Limpar Voltas**: Se desejar reiniciar ou apagar as voltas da corrida atual, toque em **Limpar Voltas** na barra inferior e confirme na janela de diálogo.

