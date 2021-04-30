# Aula Serviço DHCP

---
O dhcp é responsável por entregar endereços dinâmicos para os clientes, no entanto o servidor tem que ter IP FIXO, Ele entrega IP, mascara, brodcast, dns.

Instalação do DHCP
Este processo ira configurar um servidor que distribuirá IPs Dinâmico para os computadores clientes dentro de uma Rede.
Importante=> PARA QUE POSSA FUNCIONAR DE FORMA CORRETA, O SERVIDOR TERÁ QUE TER DUAS PLACAS DE REDES

OBS: TENHA UMA OUTRA MAQUINA VIRTUAL PARA QUE O ENDEREÇO DE IP POSSA SER ENTREGUE
Bem, nosso pacote para instalação é chamado isc-dhcp-server.
então no terminal digite:
 
```
#sudo apt-get install isc-dhcp-server
```
 
Apos a instalação, sempre sugere-se (importantíssimo) dar um update, digite:
 
```
# sudo apt-get update
```

Feito isso iremos editar o arquivo do dhcpd.conf
Porem antes de edita-lo vamos fazer o backup do arquivo copiando
"`cp dhcpd.conf /etc/dhcp/dhcpd.conf.backup`"
Este arquivo se encontra em:
```
#etc/dhcpd
```
Então entre no diretório
```
#cd etc/dhcpd
```
Crie uma copia do arquivo para efeito de backup
```
#sudo cp dhcpd.conf  dhcpd.conf.bkp
```
Edite o arquivo dhcpd.conf
```
#sudo nano dhcpd.conf
```

Veja abaixo as alterações necessárias com seus devidos comentários:
ESTES IPS SÃO RÁPIDOS E SEGUROS CONFIGURE COMO NA IMAGEM ABAIXO
1.1.1.3, 9.9.9.9;
```
# option definitions common to all supported network...
# nome de seu servidor que sera reconhecido na rede como DHCP
option domain-name "SEUNOME.BR";
# IPS DOS DNS INTERNET EXTERNO
option domain-name-servers 1.1.1.3, 9.9.9.9;
```

CALCULE O TEMPO DE RENOVAÇÃO DO IP DA MAQUINA CLIENTE.
```
# TEMPO DE VIDA DO IP, TEMPO DE RENOVACAO 3600 =10 HORAS
default-lease-time 3600;
max-lease-time 604800;

```

DESCOMENTE PARA QUE O DNS POSSA REALIZAR A ATUALIZAÇÃO DOS RECURSOS CONFIGURADOS NESTE ARQUIVO AOS PCS CLIENTES NA REDE
```
# Use this to enable / disable dynamic dns updates globally.
ddns-update-style none;
```

SE O SERVIDOR FOR O PRINCIPAL DA REDE LOCAL, POR OBRIGAÇÃO DEVERA DESCOMENTAR PARA QUE SE TORNE UM SERVER AUTORITATIVO
```
# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
authoritative;
```

ABAIXO TEREMOS COMO DEVERÁ SER A ENTREGA PADRÃO DOS IPS PARA AS MAQUINAS CLIENTES AO SER CONECTADA NA REDE, FIQUE-A VONTADE PARA COLOCAR A FORMAÇÃO DE REDE QUE MAIS ATENDE A NECESSIDADE.
DICAS:
1-SEMPRE USEM IPS DIFERENTES E DE IPS PADRÕES DE EQUIPAMENTOS

2-SEMPRE LIMITEM O RANGE IP PARA QUE POSSAM USAR RESERVAR ALGUM IP PARA ATIVO NA REDE

3- EM DOMAIN NAME É O NOME DE SEU DOMÍNIO. EXEMPLO: COMPUTADOR.SEUNOME.BR

4- SEMPRE PARA UM MODELO SEGURO ENTREGUE O SEGUNDO IP DE SUA REDE PARA O GATEWAY / FIREWALL, A REDE FICARA MAIS SEGURA PARA IMPLEMENTACAO DA INTERNET E O PRIMEIRO PARA O ATIVO DA CONEXÃO PRIMARIA (ONU, POR EXEMPLO)

5 - FIQUE ATENTO A O BROADCAST PARA CONFIGURAR SEGUNDO ESTE EXEMPLO,

6- RESERVE A MESMA INFORMAÇÃO DO DEFAULT LEASE


```
# A slightly different configuration for an internal subnet.
subnet 10.0.0.0 netmask 255.255.255.0 {
  range 10.0.0.100 10.0.0.200;
  option domain-name-servers 1.1.1.3, 9.9.9.9;
  option domain-name "SEUNOME.BR";
  option broadcast-mask 255.255.255.0;
  option routers 10.0.0.2;
  option broadcast-address 10.0.0.255;
  default-lease-time 3600;
  max-lease-time 604800;

}
```

NESTE PONTO Você PODERÁ RESERVAR MANUALMENTE UM ENDEREÇO DE IP PARA DETERMINADO COMPUTADOR OU EQUIPAMENTO
MAS ANTES VC DEVERA DEIXAR O COMPUTADOR ENTRAR NA REDE COLETAR O IP, E OU  SOLICITAR O ENDEREÇO FÍSICO (MAC) PARA CADASTRAR, PARA CADA MAQUINA OU EQUIPAMENTO, ESTA LINHA DEVERA SER INCLUÍDA.
```
host IMPRESSORA {
  hardware ethernet 08:00:07:26:c0:a5;
  fixed-address 10.0.0.120;
}
```

SALVE O ARQUIVO PARA QUE POSSAMOS ATIVAR O DHCP

EDITE O ARQUIVO /ETC/DEFAULT/ISC-DHPC.-SERVER
```
#sudo nano /etc/defult/isc-dhcp-server e
```
Edite os seguintes parâmetros

DESCOMENTE PARA QUE POSSA USAR O ARQUIVO DE CONFIGURAÇÃO DE ACORDO COM SUA REDE
```
DHCPv4_CONF =/etc/dhcp/dhcpd.conf
```
DESCOMENTE A CONFIGURAÇÃO QUE IRA GERAR O PROCESSO COM A VERSÃO DE PROTOCOLO IP CORRETA
CASO DÊ PROBLEMA MAIS ABAIXO NO FINAL DAS CONFIGURAÇÕES VOLTE E COMENTE ESTA LINHA.
```
DHCPv4_PID-/var/run/dhcpd.conf
```

ENTREGUE NA CONFIGURAÇÃO ABAIXO O NOME DA PLACA DE REDE QUE IRA SE COMUNICAR COM A REDE LOCAL PARA A ENTREGA DOS IPS DE REDE
```
INTERFACESv4="eth2"

```

APOS ISSO SALVE O ARQUIVO E DE UM START NO SERVIÇO
```
#sudo /etc/init.d/isc-dhcp-server restart
```
O RESULTADO NA SEGUNDA LINHA SERA:
```
Restarting isc-dhcp-server ( via systemctl ): isc-dhcp-server.service
```
INFORMANDO QUE O SERVIÇO FOI RESTARTADO
PARA VERIFICAR O SERVIÇO
```
#sudo /etc/init.d/isc-dhcp-server status

```

COM CERTEZA APARECERA ALGUMAS MENSAGENS INFORMANDO QUE NÃO CONSEGUIU ENTREGAR IP NA REDE DEVIDO SOMENTE TER UMA PLACA DE REDE INSTALADA NO COMPUTADOR.
CASO DE PROBLEMA COM O PID, PODE COMENTAR NOVAMENTE E SALVE O ARQUIVO DÊ UM RESTARTE E PRONTO O DHCP JÁ ESTA MONTADO.
