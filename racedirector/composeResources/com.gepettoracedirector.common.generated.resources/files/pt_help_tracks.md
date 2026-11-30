# 🏎️ Setup e Editor de Pistas (`Setup -> Pistas`)

Gerencie traçados físicos de slot car, estilização visual das fendas/calhas e interfaces de hardware.

---

## 📱 Layout Adaptativo
* **Desktop e Paisagem Panorâmica (≥ 720dp)**: Visualização mestre-detalhes com lista de pistas à esquerda e resumo detalhado à direita.
* **Mobile em Retrato e Compacto (< 720dp)**: Cartões de pista roláveis. Toque em um cartão para ver detalhes ou abrir o editor.

---

## 🛠️ Controles do Setup de Pistas
* **`+ Adicionar Pista`**: Criar uma nova configuração de pista.
* **`Editar Pista`**: Abrir a pista selecionada no Editor de Pistas.
* **`Excluir Pista`**: Excluir permanentemente a pista do banco de dados.

---

## 🎨 Recursos do Editor de Pistas
* **Propriedades**: Nome, resolução de seções da pista (padrão: 100).
* **Designer de Fendas**: `+ Adicionar Fenda` e `Remover` (configura de 1 a 8 fendas físicas), Reordenar (`▲` / `▼`), cores personalizadas de fundo/texto, comprimentos de fenda.
* **Padrões de Voltas Fracionárias**:
  - Define os padrões da pista para pontuação fracionária (**Voltas Fracionárias Finais**, **Cálculo Automático**, **Permitir Terminar**).
  - Ao salvar, essas configurações são enviadas automaticamente para as câmeras **Gepetto Lap Counter** conectadas via `UPDATE_TRACK`.
* **Interface de Cronometragem por Câmera**:
  - **`+ Câmera Gepetto`**: Configurar câmeras ópticas de alta velocidade via WebSocket para a câmera conectada do **Gepetto Slot Car Lap Counter**.
* **Barra de Ações**: `Salvar Pista`, `Salvar como Nova (Cópia)`, `Desfazer`, `Refazer`, `Cancelar`.
