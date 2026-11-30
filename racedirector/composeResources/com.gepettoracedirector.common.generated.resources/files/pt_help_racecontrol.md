# 🏁 Tela de Direção de Corrida

A tela de **Direção de Corrida** é acessada selecionando **Direção de Corrida** a partir da tela de **Início** (através do menu superior no Desktop ou na barra de navegação no Mobile/Tablet). É a cabine de comando onde você define os pilotos participantes, configura as regras de corrida, seleciona a pista e inicia as sessões.

---

## 📱 Layouts Adaptativos entre Dispositivos

O Race Director adapta sua interface dinamicamente conforme o tamanho e orientação da tela:

* **Desktop e Modo Paisagem Panorâmico (≥ 720dp)**:
  - Exibe um layout de **2 colunas lado a lado**:
    - **Coluna Esquerda**: **Pilotos de Corrida** (Grupo de pilotos e controles de escalação).
    - **Coluna Direita**: **Configurador da Sessão de Corrida** (Campeonato, formato Corrida/Evento, Pista, Modo Demonstração e Inicialização).
* **Mobile em Modo Retrato e Telas Compactas (< 720dp)**:
  - Exibe um layout intuitivo **em Abas (Tabs)**:
    - Aba **🏁 Controle da Corrida**: Configuração de banco de dados, campeonato, formato de corrida, pista e modo demo.
    - Aba **👥 Pilotos de Corrida (N)**: Busca, adição, reserva e sorteio de pilotos. Inclui o botão de atalho: **"Pronto, ir para Configuração 🏁"**.

---

## 👥 1. Pilotos de Corrida (Grupo de Pilotos)

Gerencia a escalação dos pilotos para a sessão:
* **Participantes Selecionados**: Pilotos programados para correr.
* **Pilotos Disponíveis**: Pilotos cadastrados no banco de dados atualmente no banco de reservas.

### Controles:
* **Botão `+`**: Adiciona um piloto disponível aos **Participantes Selecionados**.
* **Botão `−`**: Retira um participante e o devolve para **Pilotos Disponíveis**.
* **Adicionar Todos**: Move imediatamente todos os pilotos cadastrados para a lista de participantes.
* **Remover Todos**: Envia todos os participantes de volta para o banco de reservas.
* **Aleatório**: Sorteia e embaralha a ordem dos participantes. **Importante**: As baterias são geradas na ordem exata desta lista. O sorteio evita que os mesmos pilotos se enfrentem repetidamente em baterias consecutivas.
* **Barra de Busca**: Filtro rápido por nome.

---

## ⚙️ 2. Configurador da Sessão de Corrida

1. **Seletor de Banco de Dados Ativo** *(Apenas Administrador)*: Alterne diretamente entre instâncias de banco de dados.
2. **Seleção de Campeonato**: Vincule as pontuações a uma liga ou selecione **Nenhum (Avulsa)**.
3. **Modo Corrida ou Evento**: Alterne entre formatos individuais de **`Corrida`** ou pacotes de torneios de **`Evento`**.
4. **Seleção de Pista**: Escolha a pista desejada. Exibe o selo de câmera (📷) quando há câmeras ópticas configuradas.
5. **Opção Ativar Modo Demonstração**: Simula passagens de voltas por software para testes offline.
6. **Botão 🏁 Inicializar Sessão de Corrida**: Inicializa a sessão no servidor e abre o painel em tempo real.
