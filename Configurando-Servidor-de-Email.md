**1ª defina um nome pro host dns**

`-sudo hostnamectl set-hostname mail.willianalmeida.com`

**2ª como ja instalamos o apache2, mariadb, php e configuramos esses serviços, o proximo passo é**
**instalar o postfix.**

`-sudo apt-get install postfix`

**3ª para verificar se o servidor de email está funcionando na porta 25 tente-se conectar usando o seguinte comando**
**(utilize o comando em outra maquina que nao seja o proprio servido)**
**o seu terminal ficara mais ou menos igual o codigo abaixo.**


`user@anonymos:~$ telnet 18.230.22.134 25`

`Trying 18.230.22.134...`

`Connected to 18.230.22.134.`

`Escape character is '^]'.`

`220 mail.willianalmeida.com ESMTP Postfix (Ubuntu)`


**4ª pronto agora que sabemos que nosso servidor de email está funcionando iremos baixar o devecot**

`-sudo apt-get install dovecot-imapd dovecot-pop3d`