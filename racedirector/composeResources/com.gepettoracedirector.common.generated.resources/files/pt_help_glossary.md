# 📖 Glossário e Termos

Entenda os conceitos-chave e a hierarquia utilizada no **Gepetto Race Director**:

---

## ⏱️ Bateria (Heat)
Uma **Bateria** é um segmento individual de tempo ou voltas de uma corrida.
* **Funcionamento**: Um grupo de pilotos (um por fenda) corre simultaneamente na pista por um número fixo de voltas ou tempo.
* **Rotação**: Ao terminar a bateria, os pilotos alternam as fendas antes do início da próxima bateria.

---

## 🏁 Corrida (Race)
Uma **Corrida** é a competição completa executada sob um formato de regras específico.
* **Composição**: Uma Corrida é composta por uma série de **Baterias**.
* **Pontuação**: O aplicativo acumula voltas e tempos de todas as baterias para determinar o vencedor final.

---

## 🏆 Evento (Event)
Um **Evento** é um pacote que agrupa **múltiplas Corridas** consecutivas em um mesmo dia (ex: *Classificação* ➔ *Corrida Sprint* ➔ *Corrida Principal*).

---

## 📅 Campeonato
Uma **Campeonato** é um campeonato de liga de longo prazo que acompanha os pontos dos pilotos ao longo de vários eventos (incluindo descartes).

---

## 🏎️ Fenda e Pista
* **Fenda (Lane)**: Uma canaleta física da pista identificada por número (1–8) e código de cor.
* **Pista (Track)**: O traçado físico da pista (número de fendas e setores).

---

## 👥 Piloto e Equipe
* **Piloto**: Perfil individual do competidor.
* **Equipe**: Agrupamento de pilotos para corridas por equipes ou revezamentos.

---

## 🔄 Estilo de Rotação
Regra que determina como os pilotos rotacionam pelas fendas (ex: *Round Robin*).

---

## 🎮 Modo Demo
Modo simulado onde o servidor gera voltas simuladas automaticamente para testar regras sem sensores conectados.

---

## 🏁 Voltas Fracionárias Finais e Permitir Terminar
* **Voltas Fracionárias Finais**: Regras para pontuar voltas incompletas ao final de uma bateria, medindo o progresso em centésimos de volta (0..99).
* **Cálculo Automático**: Calcula automaticamente as frações a partir dos tempos (LIGADO) ou abre um diálogo manual para registrar as posições físicas (DESLIGADO).
* **Permitir Terminar**: Mantém a energia ligada sob bandeira quadriculada para que os carros completem a volta em curso (LIGADO) ou corta a corrente imediatamente (DESLIGADO).
