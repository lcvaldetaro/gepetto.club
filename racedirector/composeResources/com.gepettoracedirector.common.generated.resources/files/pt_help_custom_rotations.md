# 🔄 Rotações Personalizadas e Sequências de Pistas (`Setup -> Rotações Personalizadas`)

O Race Director oferece um sistema flexível de rotações para pistas elétricas e clubes, permitindo configurar tabelas matriciais, sequências de fendas e turnos de descanso para pistas de 1 a 8 fendas.

Acesse através do menu **Setup -> Rotações Personalizadas** (localizado logo após *Corridas*) ou pelo **Centro de Gestão**.

---

## 1. Diferenciação dos Dois Tipos Personalizados

| Tipo | Selo | Descrição | Uso na Corrida |
|---|---|---|---|
| **Tabela Matricial** | `[ Matrix Table ]` | Tabela de consulta com atribuição exata de pilotos por bateria para diferentes números de participantes (ex. USRA). | **Matriz Personalizada (Tabela)** |
| **Sequência** | `[ Sequence ]` | Ordem cíclica de pistas físicas (ex. 1 → 3 → 2 → 4) com baterias de descanso. | **Sequência Personalizada (Round Robin)** |

---

## 2. Sequências Personalizadas (`CustomRoundRobin`)
* Os pilotos avançam ciclicamente pela sequência configurada bateria a bateria.
* **Descanso (Pista 0)**: Pausa para atuação como bandeirinha/fiscal ou ajuste de carro (ex: `[1, 2, Descanso, 3, 4, Descanso]`).
* Editor visual com botões de reordenação (`◀`, `▶`), remoção (`✕`) e validação em tempo real.

---

## 3. Tabelas Matriciais Personalizadas (`Custom`)
* Abas específicas para cada contagem de pilotos inscritos (ex. 4, 5, 6, 8 pilotos).
* Tabela de baterias com botão de remoção por linha `(✕)`.
* **Análise de Equilíbrio em Tempo Real**: Verifica se a distribuição de pistas e baterias é justa.
* Geradores automáticos para padrões Standard e Europeu.

---

## 4. Gerenciamento e Modelos Padrão
* Assistente **`+ Novo`** com escolha explícita do tipo (Matriz ou Sequência).
* Filtros rápidos por tipo e número de fendas.
* Modelos de fábrica protegidos (`[ Padrão ]`), preservados em atualizações e restaurações.
