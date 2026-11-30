# 🛡️ Setup de Usuários (`Setup -> Usuários`)

A tela de **Setup de Usuários** permite cadastrar e manter contas de usuários, credenciais de acesso e funções no banco de dados ativo.

## Funções / Tipos de Usuário
* **Admin**: Acesso completo ao sistema, configurações administrativas e gerenciamento de usuários.
* **Diretor (Director)**: Recursos para conduzir e gerenciar corridas, eventos, baterias e telemetria.
* **Nenhum (None)**: Acesso padrão apenas para visualização.

## Campos da Conta e Regras
* **ID do Usuário**: Identificador exclusivo de login (3 a 32 caracteres, alfanumérico mais `.`, `_`, `-`, sem espaços).
* **Senha**: Senha da conta (mínimo de 4 caracteres, até 64 caracteres).
* **Nome**: Nome de exibição do usuário (1 a 64 caracteres).
* **Descrição**: Observações ou notas sobre o usuário ou função.
* **Telefone**: Número de telefone de contato opcional.
* **E-mail**: Endereço de e-mail de contato opcional.
* **Tempo de expiração da sessão**: Duração em horas antes que as credenciais expirem em clientes remotos (padrão: 24 horas). Suporta predefinições rápidas (24h, 7 dias, 30 dias, 1 ano e Muito longo / 100 anos).

## Funcionalidades
* **+ Adicionar Usuário**: Cadastrar uma nova conta com seleção de função, tempo de expiração e validação de campos.
* **Editar Usuário**: Alterar nome, senha, telefone, e-mail, descrição, função ou tempo de expiração de um usuário existente.
* **Excluir Usuário**: Remover permanentemente a conta de usuário do banco de dados ativo.

---

## 🔒 Regras de Conexão e Segurança
* **Servidor Local (Mesmo Dispositivo)**:
  - Ao executar o aplicativo no mesmo dispositivo do servidor (Desktop ou Android com servidor local ativo), o usuário recebe automaticamente a função **Admin**.
  - A opção de login fica oculta, pois os privilégios administrativos já estão ativos.
* **Clientes Remotos (Web, Android Remoto, Desktop Remoto)**:
  - Ao se conectar a um servidor remoto, o cliente inicia com a função **Nenhum** (visitante), a menos que existam credenciais salvas válidas.
  - O botão **Entrar** é exibido na barra superior ou na barra de navegação.
  - O login com credenciais válidas ativa a função correspondente (**Admin** ou **Diretor**) e armazena a sessão localmente pelo período configurado para o usuário no banco de dados (padrão: 24 horas).
  - Após o término do tempo de expiração, as credenciais são apagadas automaticamente e o cliente volta para o acesso **Nenhum** (visitante).
  - Quando conectado, a opção muda dinamicamente para **Sair**, permitindo encerrar a sessão e excluir as credenciais a qualquer momento.
* **Troca de Servidor**:
  - Mudar para outro servidor redefine automaticamente a sessão anterior.

---

## 📋 Acesso aos Menus por Função
* **Admin**: Acesso total a todos os menus, configurações, Setup de Usuários, Carregar Corrida e Busca.
* **Diretor (Director)**: Acesso a todas as funções, configurações, Carregar Corrida e Busca (o Setup de Usuários fica oculto).
* **Nenhum (None / Visitante)**: Acesso ao Controle de Corrida, Telemetria e Histórico. Todos os menus de configuração, Carregar Corrida, Busca e Setup de Usuários ficam ocultos.

---

## 🖥️ Controle de Acesso por Tela
* **Tela de Controle de Corrida (Sem corrida ativa)**:
  - **Admin**: Opções completas de configuração mais o seletor do Banco de Dados ativo.
  - **Diretor (Director)**: Opções completas de configuração (o seletor do Banco de Dados fica oculto).
  - **Nenhum (None / Visitante)**: Exibe apenas o aviso passivo "Nenhuma corrida ativa".
* **Tela de Controle de Corrida (Corrida em andamento)**:
  - **Admin e Diretor**: Controles interativos completos (Pausa, Continuar, Próxima Bateria, Encerrar Corrida, menu de 3 pontos para salvar/exportar).
  - **Nenhum (None / Visitante)**: Modo de visualização passivo de telemetria e classificação (todos os botões de ação e o menu de 3 pontos ficam ocultos).
* **Tela de Configurações**:
  - **Admin**: Zona de Perigo (Exportar, Importar e Redefinir Banco de Dados) visível.
  - **Diretor e Nenhum**: Zona de Perigo oculta.
