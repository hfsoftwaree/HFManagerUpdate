# HF Manager

![Status](https://img.shields.io/badge/status-ativo%20desde%202024-brightgreen)
![Licença](https://img.shields.io/badge/licen%C3%A7a-freeware-blue)

O **HF Manager** é um sistema de gerenciamento de servidores **DayZ**, com suporte para monitoramento de até **3 servidores simultâneos**.

---

## ✨ Principais diferenciais

- **Gerenciamento centralizado:** monitoramento e administração de até 3 servidores DayZ simultaneamente.
- **Automação de tarefas:** controle de inicialização, reinicialização, encerramento, backups e atualizações de mods e do DayZ.
- **Verificação de integridade:** identificação e restauração de arquivos ausentes ou modificados, com opções de verificação parcial e total.
- **Backup com sincronização na nuvem:** criação de cópias de segurança personalizadas, sincronização com o Google Drive e remoção automática de backups antigos.
- **Gerenciamento inteligente de mods:** comparação entre mods baixados, instalados e configurados no BAT, facilitando a identificação e remoção de mods não utilizados.
- **Integração com Discord:** notificações automatizadas sobre atualizações, reinicializações, eventos, veículos, alterações de IP e logs administrativos.
- **Integração com RCON e BEC:** controle do encerramento e reinicialização dos servidores, além de inicialização e monitoramento do BEC.
- **Preservação de configurações personalizadas:** recursos específicos para evitar alterações indesejadas em arquivos de missões e configurações durante a verificação parcial de integridade e as atualizações do DayZ.
- **Agendamento de configurações:** programação de alterações no arquivo `ServerDZ.cfg` para o próximo reinício, sem necessidade de interromper o servidor imediatamente.
- **Segurança das credenciais:** criptografia das credenciais da Steam para reduzir sua exposição.
- **Organização e gerenciamento de logs:** separação de arquivos por data, definição de políticas de retenção e remoção automática de logs antigos.

---

## 🔌 Integrações

- Steam
- Discord
- BEC
- RCON

---

## 🗂️ Arquivos de configuração e logs

O HF Manager armazena suas configurações em arquivos locais, dentro da pasta `Config`, no diretório do sistema.

```
📁 HFManager
├── 📁 Config   → configurações do sistema (.json, .ini, .txt)
└── 📁 Log      → logs gerados pelo sistema
```

### 📁 Config

| Formato | Função |
|---|---|
| `.json` | Configurações estruturadas: servidores, tarefas, Discord, backup, política de logs etc. |
| `.ini` | Parâmetros gerais do sistema |
| `.txt` | Listas e dados auxiliares |

### 📁 Log

Os logs gerados pelo próprio HF Manager ficam na pasta `Log`, dentro do diretório do sistema. A remoção de logs antigos ocorre de forma automática, conforme a política configurada.

📌 **Notas:**
- As credenciais da Steam são armazenadas de forma **criptografada**, nunca em texto puro.
- Para migrar o sistema para outra máquina ou restaurar após formatação, basta copiar a pasta `Config` para o diretório do HF Manager.
- Recomenda-se fazer uma cópia da pasta `Config` antes de qualquer edição manual.
- Recomenda-se não editar os arquivos manualmente, mas se o fizer, o faça com o HF Manager fechado, para evitar que o sistema sobrescreva as alterações.
- Ao pedir suporte, **não compartilhe publicamente** arquivos da pasta `Config`, pois podem conter URLs de webhook do Discord e outros dados sensíveis.
- A pasta `Log` do HF Manager guarda apenas os logs do próprio sistema. Os logs do servidor DayZ organizados por data ficam na pasta `log` na raiz do servidor.

## 🧩 Addons complementares

### HFMFixMCK.pbo

🔗 https://github.com/hfsoftwaree/Dayz_Mod_HFMFixMCK

#### O que ele faz?

Gera o arquivo `HFM_Vehicles_FixMck_....log` na pasta `profile` (um novo a cada restart), registrando, para veículos com ID do MuchCarKey:

- Veículos e barcos existentes no mapa: nome, classname, ID MCK, posição e tempo de vida restante;
- Entrada e saída de veículos, informando o assento ocupado;
- Motor ligado e desligado;
- Veículo empurrado por jogador;
- Veículo destruído, informando o jogador e a arma (quando identificáveis);
- Veículo deletado (remoção da entidade), com a vida restante no banco de dados.

#### Limitações

- Veículos sem ID MCK não são registrados.
- Barcos são registrados apenas na inicialização.
- Em destruição por colisão, explosão ou zumbis, o autor e a arma podem aparecer como `UNKNOWN`.

#### Por que ele é necessário?

- Sem ele não é possível utilizar a função **"Não mostrar veículos da lista"**, disponível em: *Configurações > Webhook > Car in map (MCK)*.
- Também não é possível enviar qualquer log ao Discord referente a veículos.

#### Instalação

A adição ou remoção deste `.pbo` ocorre de forma automática, desde que seja utilizado o sistema para adicionar ou remover mods do arquivo `BAT`. Este `.pbo` é somente lado servidor e será copiado para a pasta `Addons` do servidor.

> **⚠️ Nota:** este `.pbo` possui dependência do mod **MuchCarKey**. Portanto, se você remover o MuchCarKey do seu arquivo `BAT` de forma manual, remova também este `.pbo` da pasta `Addons` do seu servidor.

---

## 📋 Tarefas executadas

### 🖥️ Monitoramento

- Monitora se o servidor está ativo e, caso tenha caído, o inicia novamente.

### 💾 Backup

- Desligamento automático em horário predefinido para realização de backup;
- Realiza backup em local definido pelo usuário;
- Realiza o backup de qualquer arquivo ou pasta selecionada;
- Sincronização do backup na nuvem;
- Inicialização do servidor após concluir o processo de backup;
- Remoção de backup antigo de forma automática, de acordo com o configurado.

### 🔁 Restart

- Restart em horário predefinido;
- Envio de mensagem ao Discord informando sobre a aproximação do restart, com possibilidade de informar o tempo restante.

### 🔄 Update de mod e DayZ

- Envia mensagem ao Discord informando sobre atualizações disponíveis e que o servidor será encerrado, informando também na mensagem o tempo para desligamento, de acordo com o configurado;
- Envia mensagem ao Discord informando quais mods ou versão do DayZ tiveram atualização;
- Envia mensagem ao Discord informando que o processo de atualização terminou e que o servidor será iniciado;
- Mods que não estão em uso no servidor serão atualizados de forma silenciosa;
- Nas atualizações do DayZ, os arquivos da pasta `mpmissions` não são atualizados automaticamente. No entanto, quando o Webhook estiver devidamente configurado, o administrador será notificado sobre quais arquivos sofreram alterações. Essa funcionalidade evita sobrescrever arquivos modificados em uso no servidor.

### ⏱️ Parâmetro update

Opção para definir o tempo de intervalo para:

- Monitoramento de atualizações de mod e DayZ;
- Tempo para encerrar o servidor após detectar atualizações.

### 🛡️ Verificação de integridade de arquivos do DayZ

- Verificação parcial dos arquivos do DayZ, utilizando uma lista de arquivos e pastas autorizados, preservando configurações personalizadas do servidor;
- Verificação total dos arquivos do DayZ, comparando os arquivos da instalação de origem com os arquivos do servidor;
- Identificação de arquivos ausentes ou modificados, com restauração automática a partir dos arquivos da origem;
- Opção de seleção entre verificação parcial e total, permitindo adequar o procedimento ao tipo de servidor;
- Verificação do estado do servidor antes de iniciar o procedimento, impedindo a execução enquanto o servidor estiver ativo.

> **📌 Nota:**
> - A **verificação parcial** é indicada para servidores **PvE** com configurações personalizadas, pois não será alterado, modificado ou substituído nenhum arquivo das pastas `mpmissions` e `profile`.
> - A **verificação total** é indicada para servidores **vanilla** e pode substituir arquivos de configuração modificados das pastas `mpmissions` e `profile`.

### 🎮 Steam

- Integração com a Steam para baixar, atualizar e monitorar atualizações de mod de forma automática;
- Login e senha da Steam são criptografados, evitando sua exposição e mantendo a segurança dos dados.

### 🧰 Gerenciador de mod instalado

Exibe em uma única tela os seguintes dados:

- Todos os mods baixados da Steam;
- Todos os mods na pasta do servidor;
- Todos os mods em uso no BAT.

Recursos:

- Possibilidade de remover mod da pasta da Steam, da raiz do servidor e também em uso, com um único clique, evitando acúmulo de mods baixados sem estarem em uso;
- Possibilidade de verificar quais mods não estão em uso no servidor, através de comparativo entre: pasta da Steam | raiz do servidor | listados no BAT;
- Possibilidade de editar/visualizar o arquivo BAT sem precisar navegar até a pasta do servidor.

### 🤖 BEC

- Opção para inicialização e monitoramento de forma automática.

### ⚙️ ServerDZ.cfg

- Possibilidade de agendamento de alteração deste arquivo para o próximo restart do servidor. Com isso, não é necessário parar o servidor ou ficar aguardando restart para realizar tais alterações.

### 🚗 Veículos

Integração com o mod **MCK**:

- Ao iniciar o servidor, será enviado ao Discord o log dos veículos encontrados no mapa e sua respectiva localização. Há possibilidade de informar quais veículos não devem ter a localização informada;
- Quando um veículo for destruído, será enviado ao Discord log informando o veículo e sua localização;
- Quando um veículo for para a garagem virtual, será enviado ao Discord log informando o veículo e sua localização.

### 👑 KOTH

Integração com **MZ KOTH**:

- Monitora o spawn do KOTH e envia a hora de início do evento para o Discord;
- Com este procedimento, resolve-se o problema do player não saber se dará tempo de ir ao KOTH.

### 📁 Logs diversos

- Move arquivos de log da pasta `profile` para a pasta `log` na raiz do servidor, organizando-os por data sempre que o servidor reiniciar;
- Opção para definir quais logs serão movidos da pasta `profile` para `log`;
- Opção para definir a política de logs, permitindo definir quais logs serão mantidos e por quanto tempo.

### 🧾 Logs ADM

- Possibilidade de envio do arquivo `crash` para o Discord;
- Possibilidade de envio do arquivo `serverconsole` para o Discord.

### 🌐 IP

- Monitora mudanças no IP e, caso ocorram, envia uma mensagem para o Discord informando sobre a alteração.

### 🗑️ Logs gerados pelo sistema

- Remoção de log antigo de forma automática.

### ⏻ Shutdown

- Criação do arquivo `shutdown.bat` de forma automática.

### 🔒 RCON

Encerramento e restart realizados, por padrão, via comando RCON, executando os seguintes procedimentos:

1. Bloqueia o servidor para novas conexões;
2. Envia uma mensagem in-game informando sobre o encerramento/restart;
3. Expulsa todos os jogadores antes do encerramento;
4. Salva todo o progresso do jogo;
5. Encerra o servidor.

> **📌 Nota:** caso algo falhe, o sistema continuará realizando o encerramento/restart via BAT, caso esteja configurado dessa forma.

### 💬 Discord

Integração com envio de dados para as seguintes tarefas:

- Update de mod e DayZ;
- Car in Map;
- Car Destroyed;
- Car Virtualized;
- KOTH;
- Crash.log;
- Serverconsole.log;
- Restart.

---

## 📚 Links úteis

| Recurso | Link |
|---|---|
| 💬 Discord | https://discord.gg/Sfvm9TMRur |
| ⬇️ Instalador | [Baixar instalador](https://github.com/hfsoftwaree/HFManagerUpdate/releases/download/installer/hfmanager_installer.exe) |
| 📖 Wiki (atualizada) | https://github.com/hfsoftwaree/HFManagerUpdate/wiki |
| 🎥 YouTube (vídeo desatualizado, mas ainda válido) | https://www.youtube.com/watch?v=sF_Hs_HkSzE&t=186s |

---

## 📄 Licença

O HF Manager é **gratuito** para baixar, instalar e utilizar.
O **código-fonte é proprietário** e não está disponível.
Consulte o arquivo [LICENSE](LICENSE) para os termos completos.

---

## 🖼️ Capturas de tela
Tela de monitoramento do sistema:<br>
![Tela do Sistema](Docs/Tela.png)<br><br>
Tela de configuração de diretórios:<br>
![Tela do Sistema](Docs/Diretorio.png)<br><br>
Tela de configuração para atualização de MOD:<br>
![Tela do Sistema](Docs/ConfigUpdateMod.png)<br><br>
Tela de configuração para atualização do DAYZ:<br>
![Tela do Sistema](Docs/ConfigUpdateDayz.png)<br><br>
Tela de configuração do webhook Update Mod e Dayz:<br>
![Tela do Sistema](Docs/DiscordUpdateModDayz.png)<br><br>
Tela de configuração do webhook para Car Finder:<br>
![Tela do Sistema](Docs/DiscordCarFinder.png)<br><br>
Tela de configuração do webhook para Car Destroyed:<br>
![Tela do Sistema](Docs/CarDestroyed.png)<br><br>
Tela de configuração do webhook para Car Deleted:<br>
![Tela do Sistema](Docs/CarDeleted.png)<br><br>
Tela de configuração do webhook para KOTH:<br>
![Tela do Sistema](Docs/DiscordKOTH.png)<br><br>
Tela de configuração do webhook para Crash.log:<br>
![Tela do Sistema](Docs/DiscordCrashLog.png)<br><br>
Tela de configuração do webhook para Serverconsole.log:<br>
![Tela do Sistema](Docs/DiscordServerconsoleLog.png)<br><br>
Tela de configuração do webhook para Restart.log:<br>
![Tela do Sistema](Docs/WebhookRestart.png)<br><br>
Tela de configuração do Backup:<br>
![Tela do Sistema](Docs/Backup.png)<br><br>
Tela de configuração do Restart:<br>
![Tela do Sistema](Docs/Restart.png)<br><br>
Tela de configuração da integração com BEC:<br>
![Tela do Sistema](Docs/BEC.png)<br><br>
Tela de configuração da integração com Steam - Credenciais:<br>
![Tela do Sistema](Docs/SteamCredenciais.png)<br><br>
Tela de configuração da integração com Steam - Baixar MOD:<br>
![Tela do Sistema](Docs/SteamBaixarMod.png)<br><br>
Tela de configuração da integração com Steam - Gerenciar MOD:<br>
![Tela do Sistema](Docs/SteamGerenciarMod.png)<br><br>
Tela de configuração do arquivo ServerDZ.cfg:<br>
![Tela do Sistema](Docs/editcfg.png)<br><br>
Tela de configuração de parametros:<br>
![Tela do Sistema](Docs/painelcontrol.png)<br><br>
Tela de configuração de Politica de Logs:<br>
![Tela do Sistema](Docs/PoliticaLogs.png)<br><br>
Tela de configuração de RCON:<br>
![Tela do Sistema](Docs/Rcon.png)<br><br>


