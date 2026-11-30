# Guia do Interruptor Inteligente (Smart Switch): Controle Automatizado de Pista

O Lap Counter pode se conectar diretamente a um relé ou interruptor inteligente na sua rede Wi-Fi local para automatizar o controle de energia da sua pista de autorama (slot car).

---

## ⚡ Requisitos de Hardware

> **IMPORTANTE:** O interruptor inteligente **deve ser um Shelly Switch (1ª Geração ou 4ª Geração / Gen 1 ou Gen 4)**.

### Dispositivos Compatíveis:
* **Shelly 1ª Geração (Gen 1)**: Shelly 1, Shelly 1PM, Shelly Plug, Shelly Plug US/EU (firmware Gen 1).
* **Shelly 4ª Geração (Gen 4 / Plus / Pro series)**: Shelly Plus 1, Shelly Plus 1PM, Shelly Plus Plug, Shelly Pro 1 e relés compatíveis com Gen 4.
* Outros modelos ou tomadas inteligentes de terceiros que não implementam a API REST HTTP local padrão da Shelly Gen 1 / Gen 4 não são suportados.

---

## 🏎️ Como Funciona a Automação de Energia da Pista

Após configurado, o Lap Counter gerencia a energia da pista de forma 100% automática durante as corridas:

1. **Largada da Bateria (Contagem Regressiva)**:
   * Ao tocar na bandeira para iniciar uma bateria, inicia-se uma contagem regressiva de 5 segundos com bips de aviso sonoro (5... 4... 3... 2... 1...).
   * A energia da pista permanece **DESLIGADA** durante a contagem para evitar largadas falsas (queima de largada).
   * Aos 0 segundos (luz Verde / bip agudo), a energia da pista é instantaneamente **LIGADA** e a cronometragem óptica de voltas começa.

2. **Track Call (Pausa / Bandeira Amarela)**:
   * Tocar no **ícone de botão Liga/Desliga (Power)** na tela da Câmera aciona um Track Call emergencial (ex.: quando um carro sai da fenda ou precisa de recolocação).
   * A energia da pista é cortada instantaneamente (**DESLIGADA**) para parar todos os carros imediatamente.
   * A detecção de voltas é pausada e o cronômetro é congelado, sem perder voltas registradas e sem avançar baterias.

3. **Retomada do Track Call**:
   * Tocar novamente no ícone de Power aciona a contagem regressiva de 5 segundos para retomada.
   * Aos 0 segundos, a energia da pista é novamente **LIGADA** e a corrida continua de onde parou.

4. **Fim da Bateria (Bandeira Quadriculada)**:
   * Quando uma bateria termina (voltas concluídas ou tempo esgotado), a energia da pista é instantaneamente **DESLIGADA**.
   * Isso paralisa os carros imediatamente, evitando batidas após a linha de chegada.

5. **Limpeza / Reinicialização da Corrida**:
   * Limpar a corrida ou reiniciar a bateria garante que a energia da pista permaneça desligada com total segurança.

---

## 🔌 Instalação e Configuração (Usando o Aplicativo do Interruptor)

### Passo 1: Fiação Física

> **ATENÇÃO:** DESLIGUE A ENERGIA ELÉTRICA ANTES DE CONECTAR OS FIOS. ALGUNS RELÉS SHELLY FUNCIONAM COM TENSÃO DA REDE ELÉTRICA. A TENSÃO DA REDE PODE MATAR. SE NÃO TIVER CERTEZA DE COMO CONECTAR O RELÉ, PEÇA AJUDA A UM ELETRICISTA QUALIFICADO.

* Para relés com contatos secos (como o Shelly 1 ou Shelly Plus 1), conecte os terminais **`I` (Entrada)** e **`O` (Saída)** em série com a linha DC positiva entre a fonte de alimentação e os trilhos da pista ou controladores.
* Alternativamente, se usar uma tomada inteligente Shelly Plug, conecte a fonte da pista / transformador diretamente na tomada.

### Passo 2: Instale o Interruptor Usando o Aplicativo Dele
* Baixe e abra o aplicativo oficial do interruptor (ex.: o aplicativo **Shelly Smart Control** para iOS/Android).
* Siga as instruções na tela do aplicativo do interruptor para adicionar o novo dispositivo e conectá-lo à sua rede Wi-Fi local de 2.4 GHz.

### Passo 3: Descubra o Endereço IP no Aplicativo do Interruptor
* Assim que a instalação estiver concluída, use o próprio aplicativo do interruptor para descobrir o endereço IP atribuído a ele:
  1. Abra o dispositivo dentro do aplicativo Shelly.
  2. Acesse **Configurações (Settings)** -> **Informações do Dispositivo (Device Information)** / **Rede (Network)** (ou configurações de Wi-Fi).
  3. Localize o **endereço IP** (por exemplo: `192.168.1.120`).
* **Dica:** Recomendamos configurar um IP estático ou fixar a reserva DHCP no seu roteador ou nas configurações do interruptor para que o endereço IP nunca mude.

---

## 📱 Configuração no Lap Counter

1. Abra o Lap Counter e vá para a **Tela Inicial**.
2. Toque no ícone de **Configurações** (⚙️) na barra superior.
3. Em Configurações, vá até a seção **Interruptor Inteligente** e toque em **Configurar Interruptor**. Use o campo **Endereço IP do Interruptor**.
4. Digite o endereço IP do interruptor descoberto através do aplicativo dele (por exemplo: `192.168.1.120`).
5. Toque no botão **Testar Interruptor**.
6. O aplicativo se comunicará diretamente com o interruptor (`http://<ip>/shelly`):
   * **Online (Verde)**: A conexão foi bem-sucedida. O Lap Counter exibe o ID do dispositivo detectado (ex.: `shellyplus1-a0a3b3`) e salva o IP automaticamente.
   * **Inacessível (Vermelho)**: Não foi possível se conectar ao interruptor. Verifique se o endereço IP corresponde ao indicado pelo aplicativo do interruptor e se ambos os dispositivos estão na mesma rede Wi-Fi.

---

## 🛠️ Solução de Problemas e Dicas

* **O interruptor aparece como "Inacessível"**:
  * Verifique se você consegue abrir `http://<ip>/shelly` no navegador do mesmo aparelho onde roda o Lap Counter.
  * Certifique-se de que o isolamento de clientes (AP Isolation) esteja desativado no roteador.
  * Verifique se o IP do dispositivo não foi alterado pelo roteador via DHCP.
* **Confirmação da Geração do Modelo**:
  * Certifique-se de que seu modelo é da **1ª Geração (Gen 1)** ou **4ª Geração (Gen 4)** da Shelly.
* **Latência de Rede**:
  * Garanta uma boa cobertura de sinal Wi-Fi próximo à pista para acionamento imediato do relé.
