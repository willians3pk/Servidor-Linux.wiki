# Aula 3 Configurando o Samba


---
Primeiramente, antes de usar o samba, nos temos que instala ele. Isso é feito com o seguinte comando

```
sudo apt install samba samba-common
```

Para configurar o samba você vai precisar alguns passos. E pra fazer isso, você vai ter que modificar o arquivo de configuração dele. Esse arquivo fica em `/etc/samba/smb.conf`. Para modificar o arquivo de configuração vamos precisar de um editor. Eu usei o VIM:

```
sudo vim /etc/samba/smb.conf
```
 
Agora vamos fazer nossa primeira configuração no Samba. Se você quiser criar um compartilhamento, por exemplo, então poderia adicionar os seguintes campos ao arquivo:

```
[alunos]
comment = Pasta dos alunos de Tecnologia
path = /home/samba/alunos
browseable = yes
read only = no
guest ok = yes
directory mask = 0777
```
 
Você pode fazer isso com vários diretórios como o diretório /home, por exemplo.

Podemos também criar alterar nome do grupo de trabalho. Para fazer isso basta apenas modificar o campo workgroup do arquivo de configuração:
```
workgroup = FACIMP
```
Nesse caso eu foi colocado FACIMP.
Precisamos também adicionar politicas de logs. Isso pode ser feito com a seguinte configuração:
```
log level = 1 auth_audit:3 auth_json_audit:3
```

É bom observar que, em algumas distribuições, o arquivo de configuração do samba estará no diretorio `/etc/smb`, mas nos exemplo eu irei usar `/etc/samba`.
Depois de criar uma pasta compartilhada ou criar as configurações corretas, você precisa reiniciar o samba. Isso é feito usando o seguinte comando:
```
sudo service smbd restart
```

Depois disso você já pode, por exemplo, acessar os arquivos que estão nos diretórios configurados.
Eu criei os arquivos no servidor pra usar como exemplos: 
E eu usei o Gerenciado de arquivos do Linux para acessar os arquivos desse diretório.

Outra característica do samba é a possibilidade de criar logs. Esses logs ficam armazenados em `/var/log/samba/`.

Alem disso, se você tentar se conectar e um servidor samba, por exemplo, vai ser gerado um arquivo chamado `log.18.230.88.79`: com o endereço `ip` ou nome da maquina que se conectou
 
Se você perceber o nome do arquivo vai notar que os números após “`log`” é o número do `ip` do cliente que se conectou ao servidor.

 
----------------------------------------------------------------------------------------------------------------------------------------------
 
Passos para adicionar usuários corretamente no SAMBA:
 
```
- sudo mkdir /samba/usuario
- sudo adduser --home /samba/usuario --no-create-home --shell /usr/sbin/nologin --ingroup sambashare usuario
- sudo chown usuario:sambashare /samba/usuario/
- sudo chmod 2770 /samba/usuario/
- sudo smbpasswd -a usuario
- sudo smbpasswd -e usuario
```
 
- `--home` - Isso define a localização do diretório inicial do usuário.
- `--no-create-home`- Isso impede que o ``adduser`` comando crie o diretório inicial de `Usuario` . Se o sistema criasse esse diretório, ele seria preenchido com arquivos de configuração, como os `.bash_history` que não são necessários para a configuração atual.
- `--shell`- Isso define qual `shell` `Usuario` será alocado quando ele fizer login por SSH. Um login SSH não é necessário para acessar um compartilhamento Samba; definir isso para `/usr/sbin/nologin` desabilitará os logins SSH.
- `--in-group sambashare`- Isso adiciona o usuário ao sambashare grupo, dando-lhe acesso de leitura e gravação às suas próprias ações e à ação ordinária.
 
Será solicitada uma senha ao executar este comando. Escolha uma senha exclusiva, não baseada em dicionário, de 10 caracteres ou mais.
 
```
sudo chown david:sambashare /samba/usuario/ 
sudo chmod 2770 /samba/usuario/
```

Definir as permissões do diretório como 2770 significa que novos arquivos ou diretórios criados em `/samba/usuario` herdarão a propriedade do grupo do diretório pai em vez do grupo primário do usuário que criou o arquivo ou diretório. Isso significa, por exemplo, que se o administrador de usuário foram para criar um novo diretório na `usuario` share ‘s, `usuario` seria capaz de ler e escrever para ele.

Em seguida, adicione `usuario` ao servidor Samba. O Samba mantém seu próprio banco de dados de usuários e senhas, que usa para autenticar logins. Para fazer o login, todos os usuários devem ser adicionados ao servidor Samba e habilitados. Execute os seguintes `smbpasswd` comandos para realizar essas duas tarefas:
```
sudo smbpasswd -a usuario 
sudo smbpasswd -e usuario
```
	As opções usadas aqui fazem o seguinte:

- `-a `- Isso adiciona o usuário ao servidor Samba sem habilitá-lo.
- `-e` - Isso habilita um usuário adicionado anteriormente.
A senha inserida aqui será usada para acessar o compartilhamento Samba e pode ser diferente da senha do sistema.


obs: caso nao esteja conseguindo acessar a pasta compartilhada do samba, verifique o firewall se nao está liberado