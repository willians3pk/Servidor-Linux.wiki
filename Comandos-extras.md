# COMANDOS EXTRAS

---
`NANO` - Editor de texto
Sintaxe: `nano /caminho/caminho/nomedoarquivo.txt`

`TAB` - Completa a digitação do comando na tela e dá sugestão dos comandos terminal
 
SERVIÇOS
Ver os serviços instalados no PC Linux
No Terminal
Entre na pasta `cd /etc/init.d`
digite ls e listara os servicos
 
REINICIAR SERVICOS - `sudo /etc/init.d/ntp start ou stop ou restart`

VERIFICAR STATUS DO SERVICO = `sudo /etc/init.d/ntp status`
obs: #### todo e qualquer servico que instalar verifique o status e restartar #####

ANALALISE DE LOGs
LOGS IMPORTANTES: `syslog`, `dmesg`, `auth.log`
dmesg = mensagem de boot
auth.log = logs que mostra os acessos.

PASTA DOS LOGS = `/var/log/`

`CAT` - Visualiza todo o log

`HEAD` - Visializa inicio do log

`TAIL` - Visualiza fim do log

`TAIL -f`  fica escutando o arquivo.

Ainda ha os parametros para filtrar.

Exemplo: `cat syslog | grep dhcp`

VERIFICAR PACOTES - SEM INTERNET
`apt-cache search <nomedopacote>`


CUIDADO

`source.list` a lista de repositórios aonde o seu sistema faz as atualização.
Muito cuidado ao instalar arquivos no `source.list`, na linha do repositório, Então tente baixar de locais confiáveis ou principais pois podem haver repositório quebrados ou com scripts maliciosos.
não é recomendado: `SUDO ADD-APT-REPOSITORY PPA.XYZHIJ.`