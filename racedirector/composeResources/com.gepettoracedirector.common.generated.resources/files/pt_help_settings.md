# ⚙️ Configurações do Sistema (`Configurações`)

A tela de **Configurações** permite personalizar a aparência visual, o idioma, as conexões de rede e os backups do banco de dados:

---

## 🎨 1. Tema do Aplicativo

Personalize a aparência visual da interface:
* **🖥️ Tema do Sistema**: Acompanha automaticamente o modo claro ou escuro do seu sistema operacional.
* **☀️ Modo Claro**: Fundo claro de alto contraste, ideal para ambientes bem iluminados e uso durante o dia.
* **🌙 Modo Escuro**: Tema escuro suave e de baixo brilho, otimizado para a área de boxes, direção de prova e placares.

---

## 🌐 2. Idioma e Localização

* **Seletor de Idioma**: Alterne o idioma da interface a qualquer momento.
* **Idiomas Suportados**: Português, Inglês, Alemão (*Deutsch*), Espanhol (*Español*), Francês (*Français*) e Italiano (*Italiano*).
* **Padrão do Sistema**: Selecione *Sistema* para seguir as preferências de idioma do seu dispositivo.

---

## 🖥️ 3. Configuração de Servidor e Rede

Estes parâmetros controlam a comunicação na sua rede Wi-Fi local. O Race Director pode funcionar como servidor ou cliente tanto no Desktop quanto no Android:
* **No Desktop**: O servidor local vem ativado por padrão.
* **No Android**: O servidor local vem **desativado por padrão** para poupar bateria e recursos. Quando desativado, o Android atua como cliente leve. Para hospedar corridas diretamente no seu dispositivo Android, basta mudar **Iniciar servidor local** para **LIGADO**.

O significado destes campos depende de o servidor estar **LIGADO** ou **DESLIGADO**:

### Quando o Servidor está LIGADO (Este Dispositivo é a Estação Principal de Corrida)
Use este modo quando este computador ou dispositivo Android comanda a prova, gerencia os dados e se conecta à câmera:
* **Iniciar servidor local**: Manter **LIGADO**.
* **Porta do Servidor** (Padrão: `8077`): O canal de comunicação **deste dispositivo** ao qual outros dispositivos se conectam.
* **Nome do Serviço WebSocket** (Padrão: `racedirector`): O nome de identificação **deste dispositivo** na rede. Quando o **Gepetto Lap Counter** estiver rodando em uma TV, seu modo **Billboard** pode se conectar automaticamente a este nome sem precisar digitar endereços IP. Outras telas para espectadores também usam este nome.
* **Endereço IP Local**: Exibe o endereço IP **deste dispositivo** na sua rede local para sua consulta (em cinza claro).

### Quando o Servidor está DESLIGADO (Este Dispositivo é um Cliente / Tela Secundária)
Use este modo quando este computador ou dispositivo Android for usado apenas como uma tela conectada a outro dispositivo principal que já está rodando a corrida:
* **Iniciar servidor local**: Mudar para **DESLIGADO**.
* **Porta do Servidor**: A porta do **servidor de corrida remoto** (padrão: `8077`).
* **Nome do Serviço WebSocket**: O nome do serviço do **servidor de corrida remoto** para descoberta automática (padrão: `racedirector`).
* **Endereço IP do Servidor**: O endereço IP do **servidor de corrida remoto**. A digitação manual do IP só é necessária se a conexão automática pelo nome do serviço não funcionar na sua rede.

---

## ⚠️ 4. Zona de Perigo e Gerenciamento de Banco de Dados

*(Apenas Administradores / Admin Only)*

Gerenciamento de dados de prova, backups e integridade do sistema:
* **Exportar Banco de Dados (Export DB)**: Salva o banco de dados ativo em um único arquivo compactado `.zip` para backup seguro, migração para outro computador ou arquivamento de temporada.
* **Importar Banco de Dados (Import DB)**: Restaura um arquivo de backup `.zip` previamente exportado com o nome que você escolher.
* **Redefinir para Padrões de Fábrica (Reset DB)**: Restaura o banco de dados para os dados padrão iniciais de fábrica (pistas, pilotos, equipes e formatos de corrida modelo).

> **📱 Android — Arquivos e Pastas:**
> Todos os arquivos são salvos e lidos da pasta **Downloads** do seu dispositivo. Nomes de arquivos fixos são usados para que nenhuma caixa de diálogo de seleção seja exibida:
> - **Exportar Banco de Dados** salva como: `racedirector_backup.zip` *(cada exportação sobrescreve o arquivo anterior)*
> - **Importar Banco de Dados** procura por: `racedirector_backup.zip` em Downloads
> - **Exportar Configurações** salva como: `gepettoracedirector_settings.json` *(cada exportação sobrescreve o arquivo anterior)*
> - **Importar Configurações** procura por: `gepettoracedirector_settings.json` em Downloads
>
> Para restaurar um backup de outro dispositivo, copie o arquivo `.zip` para a pasta Downloads e renomeie-o para `racedirector_backup.zip` antes de tocar em Importar.

