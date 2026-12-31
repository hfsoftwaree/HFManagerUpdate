# Histórico de Atualizações

## v1.53.9.1624 – 31/12/2026

- **Configurar Diretório do Servidor:** após informar o caminho do arquivo `.bat`, as janelas de seleção de arquivo ou diretório dos demais campos passam a abrir, por padrão, no mesmo diretório.
- **Baixar Mod:**
  - Ajustado o botão **Importar lista de últimos mods baixados**.
  - Criado o botão **Importar lista de últimos mods selecionados**.
  - Alterado o nome do botão **Remover selecionado** para **Remover todos da seleção**.
  - Alterado o nome do arquivo `listamod.txt` para `listamodbaixado.txt`.
- **Atualização do DayZ:**
  - Corrigida a detecção de arquivos que existem na origem, mas estão ausentes no servidor. Agora eles são identificados e copiados.
  - Pastas e subpastas ausentes em `dta`, `addons`, `sakhal\addons` e `nasdara\addons` agora são criadas e sincronizadas.
  - A verificação passou a analisar também o conteúdo dessas pastas, e não apenas os arquivos da raiz do servidor.
  - As mensagens de status agora diferenciam uma nova versão do DayZ de uma sincronização de arquivos ausentes ou desatualizados.

---

## v1.52.8.1603 – 23/12/2026

- Adicionado o submenu **Suporte | Discord** ao menu **Sobre**.
- Adicionado o submenu **Documentação** ao menu **Sobre**, com acesso à Wiki do GitHub.
- Adicionado ao formulário de configuração do **RCON**, botão para importar os dados individualmente.
- Reorganizado o menu **WebHook**, com a inclusão de novos separadores para melhorar a organização das configurações.
- Ajustada a validação do arquivo **ServerDZ.cfg**: antes de abrir o arquivo, o sistema verifica se existe uma configuração definida para o servidor selecionado, impedindo a abertura de arquivos sem configuração.
- **WebHook – Car in Map, Car Destroyed e Car Deleted:** adicionada a validação do arquivo BAT e da presença do mod **MuchCarKey** no servidor selecionado. Quando o mod não estiver instalado, os componentes relacionados são desativados, evitando configurações desnecessárias e possíveis erros.
- **WebHook – KOTH:** adicionada a validação do arquivo BAT e da presença do mod **MZ KOTH** no servidor selecionado. Quando o mod não estiver instalado, os componentes relacionados são desativados.
- Ajustado o menu **Últimas Atualizações**, que agora direciona diretamente para a página `update.md` do GitHub.

## v1.51.7.1575 – 12/12/2026

- Correção da mensagem enviada ao Discord referente ao KOTH.
- Atualizada a lista de veículos vanilla para incluir as motos.
- Outros ajustes internos.

---

## v1.51.6.1560 – 20/11/2026

- Adicionadas aos formulários de configuração dos diretórios dos servidores as opções **Exportar | Importar | Limpar** os dados dos campos. Os mesmos recursos também foram implementados nos formulários de configuração de Backup.
- Outros ajustes e melhorias internas.

---

## v1.51.5.1527 – 03/11/2026

- Correções internas com RCON.

---

## v1.51.5.1510 – 25/10/2026

- Alterado o processo de atualização dos mods.
- Incluída a opção de verificação da integridade dos arquivos do DayZ.
- Ajustado o processo de movimentação dos logs para que, além da pasta Profile, também sejam movidos os logs da pasta raiz, caso existam.
- Adicionada a opção de envio ao Discord da lista de arquivos da pasta `mpmissions` do mapa NASDARA quando houver atualizações.

---

## v1.51.4.1464 – 16/05/2025

- Criada a opção para alterar o nome do mapa utilizado pelo servidor, necessária para abrir o `izurvive.com` nos canais do Discord.
  Acesse: **Configuração > Webhook > Izurvive**
- Aumentado o intervalo de **PARADA PARA BACKUP** de 10 para 15 minutos.
- **RCON:** agora o encerramento e o restart serão realizados, por padrão, via comando RCON, executando os seguintes procedimentos:
  - Bloqueia o servidor para novas conexões;
  - Envia uma mensagem in-game informando sobre o encerramento/restart;
  - Expulsa todos os jogadores antes do encerramento;
  - Salva todo o progresso do jogo;
  - Encerra o servidor.
- Criado formulário para configurar o RCON, disponível em: **Parâmetros > RCON**

> **NOTA:** Caso algo falhe, o sistema continuará realizando o encerramento/restart via BAT, caso esteja configurado dessa forma.

---

## v1.50.3.1376 – 09/03/2026

- Ajustado o log do Discord **CAR DESTROYED** para exibir a origem do dano ao veículo.
- Outros ajustes internos.

---

## v1.50.2.1361 – 19/02/2025

- **Form: Car in map (MCK)**
  - Alterado o nome do checkbox de "Não mostrar veículos no mapa para" para "Não mostrar veículos da lista".
  - Adicionado botão para recriar o arquivo padrão da opção "Não mostrar veículos da lista".
  - Adicionado botão **Readme** com informações sobre dependências do MCK e do addon `HFMFixMCK.pbo`.
- **Nome dos menus (Servidor)**
  - Alterada a forma como o nome dos menus é salvo.
- Ajustes internos.

---

## v1.50.0.1282 – 15/01/2025

- Correções internas.
- Criado formulário de webhook para envio de logs ao Discord de veículos "destruídos". Com isso, os logs referentes a veículos ficam organizados da seguinte forma:
  - **Car Finder:** mostra os veículos encontrados no mapa durante as reinicializações.
  - **Car Destroyed:** mostra os veículos destruídos em jogo, os quais são deletados pelo DayZ.
  - **Car Deleted/Virtualizado:** mostra os veículos deletados por ferramentas administrativas ou virtualizados (garagem).

---

## v1.49.9.1258 – 12/01/2025

- Ajustes internos em processos relacionados à interface do usuário (UI).
- Alterado o formato das mensagens enviadas ao Discord, passando a utilizar **EMBED**.
- Correção referente ao componente **WebView2** da Microsoft, que em alguns casos não vem instalado no Windows e é necessário para acessar páginas da web através do menu **BAIXAR MOD**.
- Nos webhooks do **CAR FINDER** e **CAR DELETED/VIRTUALIZED**, agora é exibido um link para abrir a posição do veículo no mapa Izurvive.

---

## v1.49.8.1216 – 19/12/2025

- Quando não houver nenhum veículo no mapa, o log do **CAR FINDER** será informado da seguinte forma:

```
Nenhum veículo no mapa
=> End
```

---

## v1.49.8.1214 – 19/12/2025

- Alterado o nome do submenu **CAR DESTROYED** para **CAR DELETED/VIRTUALIZED (MCK)** em **Configuração > Webhook**.
- Ajustado para informar o nome do último motorista no log **CAR FINDER**.
- Ajustado para informar o nome do último motorista no log **CAR DELETED/VIRTUALIZED**.
- Agora os logs enviados ao webhook do submenu **CAR DELETED/VIRTUALIZED** são de veículos que internamente são registrados como *deletados* pelo DayZ, e não mais como *destruídos*. Com isso, qualquer veículo deletado pelo DayZ (por ter expirado seu lifetime, por ter sido destruído tanto por players quanto pelo adm) e também veículos virtualizados são informados.
- Ajustado o formato dos logs de **CAR FINDER** e **CAR DESTROYED/VIRTUALIZED**:

```
10:20:53 | VAZ_2104 | ID: 260 - RauL | pos 2331, 6031
```

- Corrigida a duplicidade de ícone do sistema no SysTray.
- Algumas correções internas.

---

## v1.49.7.1206 – 23/11/2025

- Corrigida a função que, ao detectar atualização de Mod/DayZ, não respeitava o tempo de espera para encerrar o servidor, conforme configurado nos Parâmetros.

---

## v1.49.6.1196 – 31/08/2025

- Correção no procedimento que monitora o BEC.

---

## v1.49.4.1194 – 07/08/2025

- Ajustado para que, antes de atualizar algum arquivo da pasta raiz do servidor, seja realizado backup dos mesmos. O backup será salvo dentro da pasta `zBackupatt`, também no diretório raiz do servidor.

---

## v1.49.3.1187 – 04/08/2025

- Correção no procedimento de atualização do DayZ, o qual não estava copiando todos os arquivos atualizados.

---

## v1.49.2.1184 – 23/07/2025

- Ajustes internos.

---

## v1.49.0.1165 – 22/07/2025

- Adicionado o menu **Configurações > Webhook > CAR DESTROYED (MCK)**. Com isso é possível fazer integração com o Discord para informar, em canal predefinido, o log de veículos destruídos. Isso é útil para servidores que precisam conferir se realmente um determinado veículo foi destruído antes de restituí-lo ao player.

Exemplo:

```
23:00:01 | UH-1H (ID: 2003 - pos <11193.650391, 36.299484, 14255.389648>)
 has been destroyed by: ExpansionUh1h<bb5d170>
```

> **NOTA:** Necessário o mod **MuchCarKey**.

---

## v1.48.0.1156 – 21/07/2025

- Ajustes nos formulários:
  - Gerenciar Mod Baixado;
  - Configurar BAT.

---

## v1.47.1.1153 – 21/07/2025

- Ajustes internos.

---

## v1.47.1.1149 – 18/07/2025

- Criação do formulário **Donate** no menu **Sobre**.

---

## v1.47.0.1146 – 18/07/2025

- Ajustado para que, ao clicar em qualquer menu superior, o **PAUSAR MONITORAMENTO** seja acionado de forma automática.

---

## v1.46.1.1144 – 17/07/2025

- Correção na forma como o arquivo BAT é chamado internamente. Antes causava erro na execução do script de start do servidor quando este estava em outra unidade que não a `C:\`.

---

## v1.46.0.1139 – 17/07/2025

- Implementada integração com a Steam para realização dos seguintes procedimentos:
  - Baixar e atualizar mod da Steam através do terminal `steamcmd`;
  - Implementação de gerenciador de mods instalados.
  - Integração disponível através do menu: **Integração > Steam**
- Correção quanto ao procedimento de remoção de backups antigos.

---

## v1.45.1.1127 – 26/06/2025

- Correções críticas após a última atualização.

---

## v1.45.0.1122 – 25/06/2025

- Adicionada opção para iniciar o BEC, se utilizado e assim desejado. Para isso, acesse o menu: **Configuração > Diretórios > BEC**

---

## v1.44.1.1108 – 24/06/2025

- Ajustes internos.

---

## v1.44.0.1102 – 24/06/2025

- Diminuído o tempo de parada para backup de 60 para 10 minutos.
- Incluída opção para avisar, também, sobre parada para backup nos mesmos padrões do restart.
- Incluído campo para personalizar a mensagem que informa sobre a parada para backup no formulário **Webhook > Restart**.
- Agora, na parada para backup, o botão **PAUSAR MONITORAMENTO** ficará desativado para impedir clique acidental.
- Ao iniciar, o sistema buscará por atualizações e exibirá uma mensagem no rodapé do formulário informando sobre isso.
- Alterada a forma como o sistema busca por atualizações e se autoatualiza.
- Disponibilizado no menu **Sobre** o menu **ÚLTIMAS ATUALIZAÇÕES**.

---

## v1.43.0.1090 – 22/06/2025

- Adicionada opção para envio de mensagem ao Discord informando sobre o restart.

---

## v1.42.1.1070 – 16/06/2025

- Correção quanto à falha na execução do backup quando existiam vários arquivos com o mesmo nome.
- Ajuste interno quanto à busca pela versão do executável.
- Ajuste para, também, verificar atualização de forma automática no período **Parada para Backup**.
- Ajuste para, também, verificar atualização de forma automática na inicialização do sistema.

---

## v1.42.0.1050 – 12/05/2025

- Adicionada função para atualização automática.

---

## v1.41.0 – 12/05/2025

- Opção para alterar o arquivo `serverDZ.cfg`.

---

## v1.40.1 – 11/05/2025

- Alterada a forma de validação ao sair do campo nos formulários de webhooks.

---

## v1.40.0 – 10/05/2025

- Adicionada funcionalidade para exclusão de backups antigos.

---

## v1.39.2 – 04/05/2025

- Ajustes internos.

---

## v1.39.1 – 03/05/2025

- Ajuste no código que exclui pastas de log antigas.

---

## v1.39.0 – 02/05/2025

- Incluída opção para envio do log `serverconsole.log` ao Discord.

---

## v1.38.9 – 01/05/2025

- Agora, ao mover arquivos de log, caso já exista um arquivo com o mesmo nome no destino, o arquivo a ser movido será renomeado com o sufixo `_1` para que todos os arquivos sejam mantidos.

---

## v1.38.8 – 01/05/2025

- Ajustado para que os logs do processo **PARADA PARA BACKUP** sejam removidos de forma automática, mantendo somente os dos últimos 3 dias.

---

## v1.38.7 – 30/04/2025

- Ajuste para que a gravação de log do procedimento `PARADABACKUP` seja iniciada com antecedência de 1 minuto.

---

## v1.38.6 – 29/04/2025

- Ajuste para iniciar a gravação do log 2 minutos antes de executar `EncServidor`.

---

## v1.38.5 – 29/04/2025

- Ajuste interno na verificação do horário das tarefas realizadas em **Parada para Backup**.

---

## v1.38.4 – 28/04/2025

- Ajuste interno na verificação do horário das tarefas realizadas em **Parada para Backup**.

---

## v1.38.3 – 27/04/2025

- Ajuste para utilização com o novo MZ KOTH.

---

## v1.38.2 – 24/04/2025

- Ajustada a função do Timer `MonMod` para que verifique se o mod a ser atualizado está em uso no `.bat`; caso contrário, atualiza o mod sem encerrar o servidor.

---

## v1.38.1 – 23/04/2025

- Ajustado para que, na atualização de MOD, a chave `.bitkey` também seja atualizada.

---

## v1.38.0 – 22/04/2025

- Criado o formulário **PARÂMETROS** para configurar os timers `MonMod` e `MonDayz`.

---

## v1.37.0 – 18/04/2025

- Possibilidade do envio do arquivo `crash` para o Discord.

---

## v1.36.2 – 16/04/2025

- Limite de teste estendido para 30 dias.

---

## v1.36.1 – 14/04/2025

- Formulário de webhook de update Mod/DayZ: informado o tempo para o servidor desligar.

---

## v1.36.0 – 11/04/2025

- Adicionada opção para selecionar, também, arquivos para backup.

---

## v1.35.3 – 10/04/2025

- Remoção do "beta".

---

## v1.35.2 – 09/04/2025

- Solicitada confirmação na criação do `shutdown.bat`.
- Ajustado para que, ao criar o `shutdown.bat`, o caminho do diretório já seja preenchido caso esteja vazio.
- Período de teste aumentado para 15 dias.

---

## v1.35.1

- Nada informado até aqui.