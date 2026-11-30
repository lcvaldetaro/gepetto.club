# Gepetto Club Contador e Cronômetro de Voltas para Autorama

Gepetto realmente ama corridas de autorama. Ele criou este aplicativo para ter um cronômetro e contador de voltas confiável para corridas de autorama. Não requer registro e é uma solução baseada puramente no telefone.

Os componentes principais: uma Câmera, um componente Steward, um componente Piloto e um componente Painel. Todos podem ser executados em um único dispositivo ou distribuídos em vários dispositivos (telefones, tablets, computadores e TVs) na sua rede local.

*   **A Câmera**: Deve ser colocada em cima de uma ponte de largada com vista para a pista.
*   **O Componente Steward**: Usado para iniciar ou parar uma corrida e ver classificações, tempos de volta, etc.
*   **O Componente Piloto**: Destinado a um único corredor, mostra os tempos de volta do corredor, o número de voltas e a melhor volta. Também pode, opcionalmente, anunciar os tempos de volta.
*   **O Componente Painel**: Destinado à exibição em uma tela grande, mostra as classificações atuais da corrida e os resultados parciais da bateria atual dinamicamente.

Esses componentes se comunicam através da sua rede local: a Câmera funciona como servidor e os outros componentes se conectam a ela automaticamente. Isso significa que os dispositivos devem estar na mesma rede wifi.

## O Componente Câmera
O Componente Câmera é a parte mais importante do sistema. Você começa tirando uma foto de referência da pista. A câmera detecta quando os carros passam à sua frente comparando dinamicamente a transmissão ao vivo com esta foto de referência.

Posicione seu telefone (ou sua webcam conectada a um computador) em cima da ponte de largada/chegada e toque no ícone da Câmera. Você deverá ver uma imagem da pista com sobreposições amarelas, que representam as zonas de detecção. Depois disso, tire a foto de referência. O ícone da bandeira mudará de cinza para vermelho, significando que você está pronto para começar. Se você tocar na bandeira vermelha, ela ficará verde e começará a contar e cronometrar as voltas.

Você pode fazer o gesto de pinça para dar zoom até que cada fenda esteja alinhada dentro das guias mostradas na visualização da câmera. Isso funciona melhor se o seu telefone suportar uma câmera grande-angular; caso contrário, você pode ter que posicionar seu telefone mais alto. Você pode ajustar as zonas de detecção amarelas para torná-las mais precisas. A granularidade das voltas cronometradas é de aproximadamente 1/30 de segundo, dependendo do desempenho do seu telefone.

## O Componente Steward
O componente Steward pode ser iniciado em outro dispositivo. Basta tocar no ícone da bandeira quadriculada para iniciá-lo. Levará alguns segundos para se conectar com o componente Câmera. Uma vez conectado, você pode tirar a foto de referência, iniciar ou parar a corrida e ver os contadores de voltas e classificações para todas as pistas diretamente do segundo dispositivo. Tocar em uma pista específica abrirá o componente Piloto para aquela fenda.

## O Componente Piloto
Você pode abrir o componente Piloto tocando nos ícones coloridos na tela principal ou selecionando uma fenda dentro do componente Steward. No componente Piloto, você verá grande parte das mesmas informações disponíveis no componente Steward, mas não poderá iniciar ou parar a corrida. Você pode opcionalmente tocar no ícone do alto-falante para que o dispositivo leia os tempos das voltas em voz alta. Recomenda-se o uso de fones de ouvido.

## O Componente Painel
Quando executado em um dispositivo Android TV, Google TV ou Android TV (e em breve FireTV), ele permite a exibição das classificações parciais da corrida e das classificações parciais da bateria atual. Ele também permite que um componente Piloto seja executado em uma tela grande. O componente Painel também pode ser executado em qualquer dispositivo Android grande, como um tablet grande ou um laptop Chromebook. Você também pode usar um computador Mac ou Windows.

## Executando vários componentes em um único dispositivo
Embora não seja a configuração ideal, você pode executar os componentes Câmera e Steward lado a lado. Para fazer isso, coloque seu telefone na orientação paisagem na ponte e configure o componente Câmera. Quando estiver pronto, toque no ícone **Controle de Corrida** para abrir o componente Steward em uma visualização de tela dividida.

Da mesma forma, se você quiser executar os componentes Câmera e Piloto lado a lado, configure a câmera como descrito acima e depois toque na área de informações da pista desejada para iniciar o componente Piloto ao lado da transmissão da câmera.
