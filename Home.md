Welcome to the Servidor-Linux wiki!

# Configurações de Segurança:
---
 
No arquivo **/etc/sysctl.conf** (descomentar)
 
```
net.ipv4.conf.all.rp_filter=1
```

Ignora Pacotes de Pedidos ICMP e Previne Ataques MITM
```
net.ipv4.conf.all.accept_redirects = 1
```

Aceitar ICMP Somente na Rota Padrao
```
net.ipv4.conf.all.secure_redirects = 1
```

Do not send ICMP redirects (we are not a router)
```
net.ipv4.conf.all.send_redirects = 1
```

Loga Todos os Pacotes
```
net.ipv4.conf.all.log_martians = 1
```
 
# Na aula 02 instalamos e vimos a estrutura de diretórios

---
- /bin/: programas básicos;
- /boot/: núcleo Linux e outros arquivos necessários para os primeiros passos de seu processo de inicialização;
- /dev/: arquivos de dispositivo;
- /etc/: Arquivos de configuração;
- /home/: arquivos pessoais dos usuários;
- /lib/: bibliotecas básicas;
- /media/*: pontos de montagem para dispositivos removíveis (CD-ROM, pendrivers e assim por diante);
- /mnt/: ponto de montagem temporário;
- /opt/: aplicações extras fornecidas por terceiros;
- /root/: arquivos pessoais do administrador (root);
- /run/: volatile runtime data that does not persist across reboots;
- /sbin/: programas do sistema;
- /srv/: dados utilizados por servidores hospedados neste sistema;
- /tmp/: arquivos temporários, este diretório é comumente limpo na inicialização;
- /usr/: aplicações; este diretório é subdividido em bin, sbin, lib (de acordo com a mesma lógica do diretório raiz). Além disso, /usr/share/ contém dados independentes de arquitetura. /usr/local/ é feito para ser usado pelo administrador para instalar aplicativos manualmente, sem sobrescrever arquivos administrados pelo sistema de empacotamento (dpkg).
- /var/: dados variáveis manipulados por daemons. Isto inclui arquivos de log, filas, spools, caches e por aí vai.
- /proc/ e /sys/ são específicos do núcleo Linux ( e não fazem parte do FHS). Eles são usados pelo núcleo para exportar dados para o espaço de usuário.
Note that many modern distributions, Debian included, are shipping /bin, /sbin and /lib as symlinks to the corresponding directories below /usr so that all programs and libraries are available in a single tree. It makes it easier to protect the integrity of the system files, and to share those system files among multiple containers, etc...