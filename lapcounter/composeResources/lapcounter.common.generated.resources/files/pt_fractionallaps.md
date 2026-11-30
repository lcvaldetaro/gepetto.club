# Voltas Finais Fracionadas: Pontuação Precisa para Todos os Pilotos

Nas corridas tradicionais de autorama (slot car), quando o vencedor cruza a linha de chegada ou o tempo da bateria se esgota, a bateria é encerrada imediatamente. Naquele momento, os demais pilotos geralmente estão no meio de sua volta. Ao final de uma bateria por tempo, o líder também costuma estar no meio de sua volta. Sem as voltas fracionadas, eles não recebem pontuação por essa volta incompleta.

O recurso **Voltas Finais Fracionadas** resolve isso calculando ou registrando a fração incompleta da última volta de cada carro elegível como uma porcentagem (de 0% a 99% em intervalos de 1% como centésimos de volta), atribuindo totais de voltas efetivos como **9.58 voltas** ou **9.5 voltas**.

Os carros elegíveis são os carros das fendas ativas:
* **Bateria por Voltas**: Todos os carros, exceto o vencedor. O vencedor completou todas as voltas da bateria.
* **Bateria por Tempo**: Todos os carros, incluindo o líder.

---

## ⚙️ Opções de Configuração da Pista

Você pode configurar as voltas fracionadas na **Configuração da Pista**. Três opções trabalham juntas em uma hierarquia dependente:

1. **Voltas Finais Fracionadas** (Padrão: **DESATIVADO**)
   * A chave principal do recurso.
   * Quando **DESATIVADO**, a contagem padrão de voltas inteiras é utilizada, exatamente como antes. Ambas as opções dependentes abaixo ficam desabilitadas e esmaecidas.
   * Quando **ATIVADO**, as voltas fracionadas ficam ativas para todos os carros elegíveis.

2. **Cálculo Automático** (Padrão: **DESATIVADO**)
   * *Habilitado apenas quando Voltas Finais Fracionadas estiver ATIVADO.*
   * Quando **ATIVADO**, o Lap Counter calcula automaticamente a porcentagem da volta fracionada para cada carro elegível com base na seleção de **Permitir Chegada**.
   * Quando **DESATIVADO**, a opção "Permitir Chegada" fica desabilitada. Ao final de cada bateria, uma **janela de diálogo manual** é exibida para que os comissários de prova atribuam as porcentagens usando controles passo a passo `-10 / -1 / +1 / +10` (0% a 99%) com base na posição física dos carros na pista.

3. **Permitir Chegada** (Padrão: **DESATIVADO**)
   * *Habilitado apenas quando Voltas Finais Fracionadas e Cálculo Automático estiverem ATIVADOS.*
   * Determina o método de cálculo automático:
   * Quando **DESATIVADO**, a energia da pista é cortada imediatamente ao término da bateria. A fração é calculada pelo tempo de corrida decorrido pelo piloto naquela volta dividido pelo seu próprio tempo médio de volta.
   * Quando **ATIVADO**, a bandeira quadriculada sinaliza o fim da bateria, mas a energia da pista permanece **LIGADA**. Cada carro elegível tem permissão para completar sua volta final (apenas uma passagem na linha de chegada). Em uma bateria por tempo, isso inclui o líder. A fração é calculada a partir do tempo decorrido antes do fim da bateria dividido pelo tempo real da volta final. Esta última passagem não soma uma volta completa.

---

## 🧮 Fórmulas de Cálculo Automático

Quando o Cálculo Automático estiver **ATIVADO**, a fração é calculada com base na seleção de **Permitir Chegada**:
* **`racingTime`**: O tempo em que o carro esteve ativamente em movimento na pista durante sua volta incompleta antes do término da bateria. Qualquer pausa por bandeira amarela (track call) é rigorosamente excluída do `racingTime`.
* **`avgLapTime`**: O tempo médio de volta entre todas as voltas completadas por aquele piloto na bateria atual.
* **`lapTime`**: O tempo total da volta final após o carro cruzar a linha de chegada durante o período de chegada.

A porcentagem (**`pct`**) é calculada da seguinte forma (arredondada para baixo no centésimo de volta mais próximo, 1% ou 0..99):

### 1. Permitir Chegada está DESATIVADO (Cálculo por Volta Média)
```
Porcentagem = (racingTime / avgLapTime) × 100%
```

* **Exemplo**: Se o tempo médio de um piloto for de 10,0 segundos e ele estava correndo há 5,8 segundos em sua volta final ao encerrar a bateria:
  * Proporção = 5,8 s / 10,0 s = 0,58
  * Porcentagem = **58%** (0,58 voltas)
* Se o piloto tinha 9 voltas completadas, sua pontuação efetiva final é de **9.58 voltas**.

### 2. Permitir Chegada está ATIVADO (Cálculo por Volta Final Real)
```
Porcentagem = (racingTime / lapTime) × 100%
```

* **Exemplo**: A bateria termina e a energia da pista permanece ligada. Um carro estava correndo há 5,8 segundos em sua última volta quando a bateria terminou. O carro continua e cruza a linha de chegada com um tempo total de volta de 10,0 segundos:
  * Proporção = 5,8 s / 10,0 s = 0,58
  * Porcentagem = **58%** (0,58 voltas)
* Cada carro é contabilizado apenas uma vez durante o período de chegada. Esta passagem dá apenas a fração. Ela não soma uma volta completa, e o aplicativo não soma o seu tempo ao **Tempo Total** do piloto.
* Assim que todos os carros elegíveis cruzarem (ou após um tempo limite de segurança), a energia da pista é desligada e os resultados são consolidados.
* O tempo limite de segurança começa no fim da bateria. Ele é igual ao tempo máximo de volta da pista, com um mínimo de 20 segundos.
* Para encerrar o período de chegada antes do tempo limite, toque no ícone do **Botão Liga/Desliga**. Os carros que não cruzaram a linha recebem **0%**.

### Salvaguardas de Segurança
Quando **Permitir Chegada** está **DESATIVADO**:
* **Carros Parados ou Fora da Fenda**: Se o `racingTime` atingir ou ultrapassar o Tempo Máximo de Volta configurado para a pista, ou se a proporção for maior ou igual a 1,0, a volta fracionada é redefinida com segurança para **0%**.
* **Zero Voltas Completadas**: Se um piloto não completou nenhuma volta inteira na bateria, a fração assume o padrão de **0%**.

Quando **Permitir Chegada** está **ATIVADO**:
* **Última Volta Lenta**: Se o `lapTime` ultrapassar o Tempo Máximo de Volta configurado para a pista, a volta fracionada é **0%**.
* **Sem Passagem Após a Bateria**: Se o carro não cruzar a linha antes do fim do tempo limite de segurança, a volta fracionada é **0%**.
* **Sem Passagem Durante a Bateria**: Se o carro não cruzou a linha durante a bateria, a volta fracionada é **0%** e o aplicativo não espera por este carro. Uma volta completa não é necessária. Basta uma passagem durante a bateria.

---

## 📝 Modo de Entrada Manual (Cálculo Automático DESATIVADO)

Quando o Cálculo Automático estiver **DESATIVADO**, os fiscais de prova registram as posições manualmente:

1. **Corte Imediato da Pista**: A energia da pista é desligada instantaneamente ao final da bateria.
2. **Diálogo de Voltas Fracionadas**: Uma janela modal se abre nas telas da Câmera e do Steward listando as fendas dos carros elegíveis, nomes dos pilotos, cores das fendas e contagem de voltas completadas. Em uma bateria por tempo, ela mostra todas as fendas ativas.
3. **Ajuste Passo a Passo**: Os comissários ajustam a porcentagem (**0% a 99%**) usando os botões passo a passo `-10 / -1 / +1 / +10`.
4. **Confirmação de Segurança**: Ao tocar em "Pular" ou fechar a janela, uma mensagem de confirmação é exibida:
   > *"Tem certeza de que não deseja adicionar voltas fracionadas às pistas que não venceram?"*

   Em uma bateria por tempo, a mensagem é:
   > *"Tem certeza de que não deseja adicionar voltas fracionadas?"*

   Isso evita que resultados de corrida sejam descartados por engano.

---

## 🏆 Exibição de Resultados e Classificação

* **Voltas Efetivas**: As voltas fracionadas são exibidas em notação decimal: ex. **9.58** (para 9 voltas + 58%), **9.5** (para 9 voltas + 50%) ou **9** (se a fração for 0%).
* **Resultado da Bateria**: O aplicativo ordena os pilotos pelas voltas efetivas na bateria, com precisão de centésimos de volta (0.01 voltas). Se dois pilotos têm o mesmo total, fica à frente o piloto que completou primeiro esse número de voltas completas.
* **Classificação Geral**: Para cada piloto, o aplicativo soma as voltas efetivas de todas as baterias. O piloto com o maior total fica em primeiro lugar. As posições nas baterias não dão pontos. Só as voltas contam. A tela **Resultados da Corrida** e o **Painel** mostram a classificação geral.
* **Empates na Classificação Geral**: Se dois pilotos têm o mesmo total, com precisão de centésimos de volta, fica à frente o piloto com o menor **Tempo Total**.
* **Tempo Total**: A soma dos tempos de todas as voltas completas que o aplicativo contou para o piloto, em todas as baterias. Em cada bateria, o tempo começa quando o carro cruza a linha pela primeira vez, não no sinal de largada. Ele não inclui a última volta parcial.
* **Voltas Finais Fracionadas DESATIVADO**: Estas regras também se aplicam. Os totais contêm então apenas voltas completas.

---

## 🔗 Integração com o Race Director

Quando o **Race Director** estiver conectado:
* O Race Director sincroniza automaticamente as opções de voltas fracionadas da pista no início da corrida.
* A câmera mantém essas configurações mesmo após a desconexão.
* Quando o Race Director controla a corrida, o Race Director envia os resultados das baterias para o Lap Counter. A tela **Resultados da Corrida** e o **Painel** calculam a classificação a partir desses resultados, de acordo com as regras deste guia.
* O painel do **Race Director** mostra a classificação calculada pelo Race Director. Se o Race Director usar outras regras de classificação, as duas classificações podem ser diferentes.
