# Guia de Configuração da Câmera e Detecção Óptica

O **Gepetto Slot Car Lap Counter** utiliza a câmera do seu dispositivo para transformar o movimento óptico em contagem e cronometragem precisas de voltas. Siga este guia para obter a melhor confiabilidade de detecção.

---

## 1. Posicionamento e Orientação da Câmera

* **Montagem**: Posicione seu smartphone (ou webcam USB do computador) no alto em uma ponte de largada, apontando diretamente para baixo na linha de largada/chegada.
* **Orientação**: Mantenha o dispositivo na orientação **paisagem (horizontal)** para enquadrar todas as fendas da pista uniformemente.
* **Iluminação**: Forneça uma iluminação clara, uniforme e estável sobre a área de detecção. Evite luzes direcionais que projetem sombras longas dos carros nas pistas vizinhas.

---

## 2. Posicionamento das Zonas de Detecção (Movimentação Livre)

Ao abrir a tela da Câmera, você verá retângulos amarelos numerados correspondentes a cada fenda ativa. Estas são as **Zonas de Detecção**.

* **Movimentação Livre**: As zonas de detecção podem ser arrastadas **livremente para qualquer lugar da tela** -- tanto horizontalmente entre as faixas quanto verticalmente ao longo da pista. Elas não estão presas a limites fixos de fendas.
* **Alinhamento**: Toque e arraste cada zona para posicioná-la diretamente sobre a respectiva fenda.
* **Linhas de Chegada Desalinhadas**: Se a sua pista tiver marcações curvas ou desalinhadas de largada/chegada, basta deslizar cada zona individualmente ao longo da pista para corresponder à marcação exata daquela faixa.

---

## 3. Ajuste de Altura da Zona de Detecção (Controle Uniforme por Passos)

* **Chip de Ajuste de Altura**: Localizado diretamente sobre a imagem da câmera (`📐 Altura: [ − ] 20% [ + ]`).
* **Ajuste Uniforme**: Tocar em `+` ou `−` ajusta a altura de **todas as zonas de detecção simultaneamente** em passos de 2% (de 10% a 60%). Todas as faixas mantêm sempre exatamente a mesma altura uniforme.
* **Ancoragem Central**: Ao redimensionar, a caixa de cada faixa expande ou contrai ao redor de seu próprio centro, preservando qualquer desalinhamento vertical ou inclinação de perspectiva ao longo da pista.
* **Recomendação**: Mantenha a zona alta o suficiente para garantir que carros rápidos sejam capturados em pelo menos um quadro de vídeo, mas compacta o suficiente para não sobrepor detalhes da pista. A altura padrão de 20% funciona muito bem para a maioria das pistas.

---

## 4. Controle de Sensibilidade de Detecção (Ajuste por Etapas)

Você pode ajustar a sensibilidade de detecção diretamente na sobreposição da câmera usando o **Chip Seletor de Sensibilidade** (`⚡ Sensibilidade: [ − ] 10% [ + ]`), variando de **3% a 40%** (o padrão é **10%**).

* **Ajuste Gradual na Câmera**: Toque em `+` ou `−` para ajustar a sensibilidade em incrementos precisos de **1%**. Os botões contam com áreas de toque ampliadas para facilitar o acionamento em telas de toque e desktop.
* **Salvo Automaticamente**: Qualquer ajuste de sensibilidade é salvo imediatamente e mantido entre as sessões do aplicativo.
* **Número Menor = Mais Sensível**:
  * Porcentagens menores (ex.: **3% a 8%**) detectam alterações sutis de contraste de pixels.
  * Porcentagens maiores (ex.: **15% a 30%**) exigem variações maiores de cor e contraste para registrar a volta.
* **Recomendações de Ajuste**:
  * **Aumentar Sensibilidade (Número Menor %)**: Se os carros passarem pela linha sem registrar volta (especialmente carros muito velozes ou com cores parecidas com a superfície da pista).
  * **Diminuir Sensibilidade (Número Maior %)**: Se notar voltas falsas causadas por reflexos de luz, sombras móveis ou pequenas vibrações na câmera.
* Comece com o valor padrão de **10%**, faça algumas voltas de teste e ajuste conforme as condições da sua pista.

---

## 5. Redefinindo as Configurações de Detecção para o Padrão

Se precisar restaurar a detecção da câmera para os padrões de fábrica:
* **Botão Redefinir Detecção e Confirmação**: Toque no botão **Redefinir Detecção** (↺) na barra de ações flutuante inferior. Uma caixa de diálogo de confirmação será exibida (*"Tem certeza de que deseja redefinir a detecção? Todas as zonas de detecção, altura e sensibilidade voltarão aos padrões."*).
* **O que é Redefinido**:
  * Todas as zonas de detecção retornam às suas posições centrais padrão.
  * A altura das zonas é redefinida para o padrão de **20%**.
  * A sensibilidade de detecção é redefinida para o padrão de **10%**.
  * A foto de linha de base óptica é apagada para permitir uma nova calibração limpa.
* Somente ao confirmar em **Redefinir Detecção** os ajustes serão restaurados, prevenindo toques acidentais durante um evento.

---

## 6. Captura da Imagem de Linha de Base ("Foto") e Início da Corrida

A câmera detecta os carros comparando cada quadro de vídeo ao vivo com uma foto de referência da pista vazia (a **Linha de Base**).

1. **Desobstrua a Pista**: Remova todos os carros, controles e mãos do campo de visão da câmera.
2. **Toque em Foto**: Toque no botão com ícone de câmera (**Foto**) na barra inferior.
3. **Confirmação**: Você ouvirá o som de um obturador fotográfico. O ícone mostrará a bandeira **Antes da largada** (vermelha por padrão), indicando calibração concluída e prontidão para a corrida.
4. **Iniciar Corrida**: Toque na bandeira (ou toque em Iniciar no dispositivo Fiscal/Steward conectado) para iniciar a contagem regressiva de 5 segundos. Ao final da contagem, a corrida começa e o ícone mostra a bandeira **Em andamento** (verde por padrão).
5. **Conclusão da Bateria**: Quando o número de voltas ou o tempo da bateria terminar, a bateria se encerra automaticamente e a bandeira muda para a **Bandeira Quadriculada**.

---

## 7. Controle de Corrida na Câmera e Chamadas de Pista (Pausar / Retomar)

Você pode gerenciar a corrida diretamente no dispositivo da câmera sem precisar de um dispositivo Fiscal/Steward separado:

* **Painel de Controle de Corrida**: Toque no botão **Controle de Corrida** para abrir a planilha de telemetria ao vivo, exibindo as posições dos pilotos, voltas completadas e tempos de volta em tempo real.
* **Chamadas de Pista (Pausar)**: Se um carro sair da fenda ou ocorrer um imprevisto na pista, toque no ícone do **Botão Liga/Desliga** (Power).
  * A detecção óptica é interrompida imediatamente.
  * Se um relé de tomada inteligente (ex: Shelly) estiver configurado, a energia da pista é cortada instantaneamente.
  * O tempo decorrido da corrida é congelado, e todas as voltas e posições dos pilotos são preservadas.
  * A bateria **não** é encerrada prematuramente.
* **Retomando a Corrida**: Toque no ícone do Botão Liga/Desliga novamente para retomar. Uma contagem regressiva de 5 segundos com bipes de aviso começará. Aos 0 segundos, a energia da pista é restabelecida, a detecção óptica reinicia e a corrida continua perfeitamente a partir do momento em que foi pausada.

---

## 8. Botão "Limpar Voltas" e Diálogo de Confirmação

* **Botão Limpar Voltas**: Localizado na barra de ações flutuante inferior, o botão **Limpar Voltas** permite apagar todos os dados da corrida e recomeçar do zero.
* **Proteção contra Toques Acidentais**: Ao tocar em "Limpar Voltas", uma janela de confirmação é exibida perguntando: *"Tem certeza de que deseja limpar as voltas atuais? Todas as voltas e dados da corrida serão redefinidos."*
* Somente após confirmar em **Limpar Voltas** as voltas, baterias e classificações serão redefinidas, prevenindo a perda acidental de dados durante um evento.

---

## 9. Zoom da Câmera, Detecção de Movimento e Recalibração

* **Enquadramento**: Caso a câmera esteja instalada alta ou suporte grande-angular, faça o gesto de pinça para ajustar o zoom até que as fendas preencham adequadamente a tela.
* **Detecção Automática de Movimento**: O aplicativo monitora continuamente a estabilidade da câmera. Se o suporte for esbarrado, deslocado ou sofrer vibração forte, um aviso na tela é exibido e a linha de base óptica é apagada automaticamente.
* **Recalibração**: Sempre que a linha de base for apagada (por movimento ou ajuste de zoom), certifique-se de que a pista esteja vazia e toque em **Foto** para capturar uma nova linha de base antes de correr.

---

## 10. Ativação e Desativação de Pistas (Isolamento de Vias)

Você pode configurar corridas utilizando apenas um subconjunto das pistas físicas (por exemplo, disputar uma prova de 3 carros em uma pista de 4 fendas, ou desativar uma fenda com contatos defeituosos):

* **Ativar/Desativar Pistas**: Na tela de **Configuração da Corrida** (🏁), toque em qualquer círculo numerado de pista para ativá-la (preenchido) ou desativá-la (apagado).
* **Rotação Justa e Automática**: Os pilotos alternam exclusivamente entre as pistas ativas. Pistas desativadas nunca recebem pilotos em nenhuma bateria.
* **Isolamento na Detecção Óptica**: O detector óptico da câmera ignora automaticamente qualquer movimento ou alteração de contraste nas pistas desativadas. Carros passando sobre pistas desligadas **não** registrarão voltas, não tocarão sons e não encerrarão a bateria precocemente.
* **Indicação Visual**: Na tela da Câmera, pistas inativas são exibidas esmaecidas no cabeçalho superior com `"-"` para o nome do piloto e contagem de voltas. Elas também são excluídas da tabela de classificação do Steward.
* **Persistência Total**: A configuração de pistas ativas é salva imediatamente, inclusive ao selecionar pilotos com nomes ou alterar a quantidade de pilotos anônimos.

