# Gepetto Race Director

O **Gepetto Race Director** é o aplicativo companheiro oficial do **Gepetto Slot Car Lap Counter**, desenvolvido especialmente para pilotos e clubes de autorama (slot car) que buscam recursos avançados de Gerenciamento de Corridas (RMS).

Enquanto o Gepetto Slot Car Lap Counter realiza a contagem óptica de voltas e cronometragem por meio da câmera de um dispositivo móvel ou PC com webcam USB, o **Race Director** expande a sua corrida para uma plataforma completa: controle de baterias, chaveamento de pilotos, campeonatos por pontos, telemetria ao vivo e exibição em múltiplos dispositivos.

---

## 🏎️ Recursos e Capacidades Principais

* **Companheiro Oficial do Gepetto Lap Counter**:
  Conexão direta com o sistema de cronometragem óptica **Gepetto Slot Car Lap Counter** via WebSockets de alta velocidade, recebendo passagens de volta e eventos de sensor em tempo real.
* **Integração com Billboard na TV**:
  Quando o **Gepetto Lap Counter** estiver rodando em uma TV, o seu **Billboard** pode se conectar ao Race Director para exibir a **Classificação (Leaderboard)** e a cronometragem ao vivo da bateria (**Heat Live Timing**).
* **Formatos de Prova e Rotações de Baterias**:
  Suporte a diversos sistemas de rotação: **Round Robin**, **Friendly Round Robin** (descansos equilibrados), **European Round Robin** (alternância de fendas pares/ímpares), **Baterias Únicas** e **Tomada de Tempo Solo**.
* **Telemetria em Tempo Real e Painéis ao Vivo**:
  Tempos por fenda em tempo real, contagem automática de voltas, cálculo de intervalos para o líder, voltas mais rápidas destacadas e gráficos de consistência de ritmo.
* **Telas de Classificação e Heat Live Timing**:
  Painéis de alta visibilidade e contraste projetados para monitores de box, televisores e telões para o público.
* **Configuração de Pistas**:
  Projetista de traçados de 1 a 8 fendas, personalização de cores das pistas, extensões por fenda e divisões de setores.
* **Gerenciamento de Pilotos, Equipes e Campeonatos**:
  Perfis de pilotos, equipes de revezamento para provas de endurance e campeonatos com regras de descarte de pontos.
* **Histórico de Corridas, Análise e Exportação**:
  Arquivo cronológico de provas anteriores com detalhamento volta a volta e exportação para relatórios em **CSV**, **Excel (.xlsx)** e **PDF**.
* **Multi-Idioma e Multiplataforma**:
  Disponível para macOS, Windows, Linux e Android, totalmente traduzido em 6 idiomas.

---

## 🌐 Arquitetura e Ecossistema

O Gepetto Race Director baseia-se em uma **Arquitetura Cliente-Servidor**:
* **Motor do Servidor**: Gerencia o andamento da prova, cronometragem, rotações de fendas e banco de dados.
* **Interface do Cliente**: Interface moderna em Compose Multiplatform para uso local ou distribuído via Wi-Fi.
* **Integração com Lap Counter e Billboard na TV**: Sincroniza-se com a câmera do **Gepetto Slot Car Lap Counter** (no celular, tablet ou PC com webcam USB). Ao rodar em uma TV, o **Billboard** do Lap Counter conecta-se ao Race Director para projetar a **Classificação (Leaderboard)** e o **Heat Live Timing** em tempo real.

---

## 📖 Ajuda e Documentação

Para guias detalhados e tutoriais de início rápido, acesse o manual integrado no menu **Ajuda -> Guia do Usuário**.
