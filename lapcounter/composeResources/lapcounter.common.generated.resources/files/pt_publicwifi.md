# Conexão em Redes Wi-Fi Públicas

## Por que os dispositivos não se encontram em redes Wi-Fi públicas

Ao levar sua pista de slot car para um local público—como um hotel, clube, centro comunitário, escola ou cafeteria—é comum conectar o celular da Câmera e as telas secundárias (como tablet, notebook ou Smart TV) à mesma rede Wi-Fi pública, e perceber que eles não conseguem se conectar entre si.

Isso acontece porque as redes públicas são configuradas com barreiras rigorosas de privacidade para proteger os usuários uns dos outros:
- **Barreiras invisíveis entre dispositivos**: Mesmo que todos os aparelhos mostrem que estão conectados à mesma rede Wi-Fi, a rede pública bloqueia a comunicação direta entre eles. Os dispositivos só têm permissão para acessar a internet, e não para conversar com outros celulares ou tablets no mesmo ambiente.
- **Anúncios bloqueados**: Os aparelhos do LapCounter normalmente se encontram de forma automática enviando avisos locais pela rede. Redes públicas bloqueiam esses avisos para poupar largura de banda sem fio.

Felizmente, existem três maneiras simples de conectar os aparelhos da sua pista em qualquer lugar.

---

## Alternativa 1: Transformar seu celular em um Ponto de Acesso Móvel (Recomendado)

Este é o método mais fácil, rápido e confiável ao correr fora de casa. Em vez de depender do Wi-Fi do local, um dos seus celulares cria sua própria rede sem fio privada.

Um ponto de acesso móvel (roteador Wi-Fi do celular) funciona exatamente como um roteador residencial: ele não possui barreiras de privacidade entre seus aparelhos, permitindo que a câmera e as telas se encontrem instantaneamente e funcionem sem nenhum atraso. **Nem mesmo é necessário ter dados móveis (internet)**—os aparelhos se comunicam localmente via Wi-Fi.

### Como configurar:

#### Passo 1: Ative o Ponto de Acesso no seu celular
- **No Android**:
  1. Abra o aplicativo **Configurações** do celular.
  2. Toque em **Rede e internet** (ou **Conexões** em aparelhos Samsung).
  3. Toque em **Ponto de acesso e tethering** e escolha **Ponto de acesso Wi-Fi** (ou Roteador Wi-Fi).
  4. Ative a chave.
  5. Anote o **Nome da rede** e a **Senha** exibidos na tela.
- **No iPhone / iPad**:
  1. Abra o aplicativo **Ajustes**.
  2. Toque em **Acesso Pessoal**.
  3. Ative a opção **Permitir que Outros se Conectem**.
  4. Anote a **Senha do Wi-Fi** exibida na tela.

#### Passo 2: Conecte os outros aparelhos ao Ponto de Acesso
1. Nos outros aparelhos (como o tablet do Comissário/Steward ou a tela do Painel/Billboard), abra as **Configurações de Wi-Fi**.
2. Selecione o nome do ponto de acesso do seu celular na lista de redes disponíveis.
3. Digite a senha e conecte-se.

#### Passo 3: Abra o LapCounter
- Abra o LapCounter em todos os aparelhos. As telas do Steward e Billboard detectarão automaticamente sua Câmera e se conectarão imediatamente!

---

## Alternativa 2: Conectar manualmente pelo Endereço IP e Porta

Se precisar continuar na rede Wi-Fi do local, você pode contornar a busca automática digitando diretamente o endereço de rede exato da câmera (o endereço IP e o número da Porta) nos outros aparelhos.

Cada aparelho em uma rede Wi-Fi recebe um endereço digital exclusivo chamado **Endereço IP** (como `192.168.1.50`), e a câmera aguarda conexões em um canal específico chamado **Porta** (como `8080`).

> **Aviso importante sobre a Porta 0:** Por padrão, o LapCounter define a porta da câmera como `0`. Uma porta `0` indica ao aparelho que escolha uma porta temporária aleatória e a anuncie por busca automática (mDNS). No entanto, como o Wi-Fi público bloqueia essa busca automática, os outros aparelhos não conseguem localizá-la e a porta `0` não pode ser usada para conexão manual. Por isso, você deve primeiro definir um número de porta fixo no celular da Câmera antes de configurar as outras telas.

### Como configurar:

#### Passo 1: Defina uma Porta fixa no celular da Câmera
1. Abra o LapCounter no **aparelho da Câmera**.
2. Toque no ícone de **Configurações** (ícone de engrenagem).
3. Role até os campos **Nome**, **Endereço IP** e **Porta**. Em uma TV, esses campos ficam na seção **WebSockets da Câmera**.
4. Localize o campo **Porta**. Se estiver exibindo `0`, altere para um número de porta fixo, como `8080`.
5. Saia das Configurações.

#### Passo 2: Anote o Endereço IP e a Porta da Câmera
1. No aparelho da Câmera, acesse a tela da **Câmera**.
2. Veja na parte superior da tela (ou no banner de informações da câmera). Você verá o endereço de rede local exibido neste formato:
   `192.168.1.50:8080`
   - Os números antes dos dois pontos (`192.168.1.50`) são o **Endereço IP**.
   - O número após os dois pontos (`8080`) é a **Porta**.

#### Passo 3: Digite o endereço no aparelho do Steward ou Billboard
1. Abra o LapCounter no aparelho secundário (controlador Steward ou tela Billboard).
2. Toque no ícone de **Configurações** (ícone de engrenagem).
3. Role até os campos **Nome**, **Endereço IP** e **Porta**. Em uma TV, esses campos ficam na seção **WebSockets da Câmera**.
4. No campo **Endereço IP**, digite o endereço IP da câmera (ex.: `192.168.1.50`).
5. No campo **Porta**, digite o mesmo número de porta configurado na câmera (ex.: `8080`).
6. Saia das Configurações. O aparelho agora tentará se conectar diretamente à câmera sem precisar da busca automática.

*Observação: Se o Wi-Fi público do local bloquear completamente a comunicação direta entre aparelhos, a conexão não se completará mesmo com o IP digitado. Nesse caso, utilize a Alternativa 1 (Ponto de Acesso Móvel) ou a Alternativa 3 (Roteador Portátil).*

---

## Alternativa 3: Usar um Roteador Portátil de Viagem

Se você costuma correr em clubes, lojas ou eventos com frequência, um mini roteador de viagem é um excelente acessório para seu kit de corrida.

Um roteador portátil é um pequeno dispositivo Wi-Fi econômico que se conecta a uma tomada ou a uma bateria portátil USB (power bank). Ele cria uma rede Wi-Fi privativa e independente exclusivamente para sua pista:
- Nenhuma conexão com a internet é necessária—o LapCounter precisa apenas do Wi-Fi local entre os aparelhos.
- Garante velocidade máxima e resposta instantânea, sem nenhuma interferência de outras pessoas no local.

### Como configurar:
1. Ligue o roteador portátil na tomada ou bateria USB.
2. Conecte seu celular Câmera, o tablet do Steward e a tela do Billboard à rede Wi-Fi do roteador.
3. Abra o LapCounter em todos os aparelhos. Tudo se conectará automaticamente com o melhor desempenho possível!
