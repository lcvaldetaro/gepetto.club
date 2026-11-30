# Configurando a rede

## As três funções
Você pode usar mais de um dispositivo na sua rede local. Cada dispositivo tem uma destas três funções:

* **Câmera**: Este dispositivo fica fixado sobre a linha de partida/chegada da pista. Ele detecta os carros nas zonas de detecção. Ele envia os dados da corrida para os outros dispositivos.
* **Steward**: Um segundo celular, tablet ou computador na mesma rede. O fiscal de corrida usa o Steward para controlar a corrida. Por exemplo, ele inicia e para baterias e faz chamadas de pista (Track Calls).
* **Painel**: Uma exibição para telas grandes e Smart TVs. O Painel recebe dados ao vivo da Câmera. Ele mostra aos pilotos as classificações, os tempos de volta, as melhores voltas e a rotação das baterias.

### Configurar mais de um dispositivo

1. Conecte todos os dispositivos (Câmera, Steward e Painel) ao mesmo roteador Wi-Fi.
2. No dispositivo da Câmera, abra o aplicativo. Depois abra a tela **Câmera**.
3. No dispositivo Steward ou Painel, abra o aplicativo. Depois abra a tela **Steward** ou **Painel**. O dispositivo encontra a Câmera e se conecta automaticamente.
4. Um navegador web não consegue encontrar a Câmera automaticamente. No navegador, digite o endereço IP e a porta da Câmera. A tela da Câmera mostra esses valores (por exemplo, `192.168.1.50:8080`). Para uma conexão manual, a porta da Câmera não pode ser 0. Veja "Conexão em Redes Wi-Fi Públicas".
5. Quando as outras telas mostrarem os dados da corrida, fixe o celular da Câmera sobre a pista. Depois deste passo, você não precisa tocar no celular da Câmera para pausar, reiniciar ou configurar a corrida.

### Recomendações

* **Velocidade**: Para o menor atraso entre a Câmera e a TV, use uma banda Wi-Fi de 5 GHz. Você também pode usar um roteador local sem conexão com a internet, só para a sala de autorama.
* **Som**: O aplicativo fala anúncios e dados das voltas. Se você usar mais de um dispositivo, conecte o dispositivo Steward ou a TV ao sistema de som da sala. Assim todos os pilotos ouvem os anúncios.

### Mais de uma pista na mesma rede Wi-Fi

Se houver mais de uma pista na mesma rede Wi-Fi, cada pista tem sua própria Câmera, seu próprio Steward e sua própria TV.

Dê a cada pista seu próprio nome de serviço. Defina-o no campo **Nome** das **Configurações**. Assim as telas da Pista 1 não se conectam à Câmera da Pista 2.

1. Em todos os dispositivos da Pista 1 (Câmera 1, Steward 1, TV 1), abra as **Configurações**. Defina o campo **Nome** como `_track1._tcp` (ou `_pistavrm._tcp`).
2. Em todos os dispositivos da Pista 2 (Câmera 2, Steward 2, TV 2), abra as **Configurações**. Defina o campo **Nome** como `_track2._tcp` (ou `_pistaazul._tcp`).
3. Nas **Configurações**, defina um **Nome da Pista** para cada pista (por exemplo, "Oval Principal" ou "Pista da Colina"). Todos os placares mostram esse nome. Assim cada pessoa vê a qual pista o seu dispositivo está conectado.
4. Se você usar um navegador web, digite o endereço IP e a porta da Câmera dessa pista. Por exemplo, `192.168.1.50:8080` para a Pista 1 e `192.168.1.51:8081` para a Pista 2.
