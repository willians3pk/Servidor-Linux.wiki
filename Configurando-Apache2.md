# Aula 4 Configurando Apache2

 
---
O servidor Apache ou Servidor HTTP Apache é o mais bem sucedido servidor web livre que existe. Trata-se de um servidor web muito popular, utilizado principalmente no Linux.
 
Comando para a instalação do apache2:
```
# apt install apache2 apache2-doc
```
 
Para entrar no diretório:
```
cd /etc/apache2/
```
 
Formas de restartar o serviço Apache2:
```
/etc/init.d/apache2 restart
systemctl restart apache2
service apache2 restart
```
Configurando o serviço:


Dentro do diretório abaixo existe algumas configurações disponíveis
```
cd conf-available/
```

Configurações disponíveis no diretório:
```
apache2-doc.conf   localized-error-pages-conf      security.conf
charset.conf       other-vhosts-acess-log.conf     serve-cgi-bin.conf
```

Em caso de problema na reinicialização do serviço apache deve-se utilizar seguinte comando
```
journalctl -xe
```
ou deve-se analisar os logs do apache.
 
Como configurar vários sites com Apache

 
Passo 1: Crie o diretório para cada site

```
mkdir -p /var/www/domain.com/public_html
mkdir -p /var/www/domain2.com/public_html
```
Passo 2: Definir permissões da pasta

```
chmod -R 755 /var/www
```
Passo 3: Configure uma página de índice

```
vim /var/www/domain.com/public_html/index.html
testing for domain.com
```
Passo 4: Copie o arquivo de configuração para cada site

```
cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/domain.com.conf
cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/domain2.com.conf
```
Passo 5: Edite o arquivo de configuração de cada site

```
vim /etc/apache2/sites-available/domain.com.conf
<VirtualHost *:80>
ServerAdmin admin@example.com
ServerName domain.com
ServerAlias www.domain.com
DocumentRoot /var/www/domain.com/public_html
ErrorLog ${APACHE_LOG_DIR}/error.log
CystomLog ${APACHE_LOG_DIR}/acccess.log combined
</VirtualHost>
```
Passo 6: Habilite seu arquivo de configuração

```
systemctl restart apache2
```