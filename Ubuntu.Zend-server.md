# Zend Server 7.0

## Pré-requisitos
 * ACESSO ao usuário root
 * ubuntu

`gedit /etc/apt/sources.list `

`deb http://repos.zend.com/zend-server/7.0/deb server non-free`

`deb http://repos.zend.com/zend-server/7.0/deb_apache2.4 server non-free`

`wget http://repos.zend.com/zend.key -O- |apt-key add -`

`aptitude update`

`aptitude install php-5.4-source-zend-server zend-server-php-5.4 php-5.4-extra-extensions-zend-server`

`https://<Server_IP>:10081/ZendServer `


para instalar o zend-server ce : http://files.zend.com/help/Zend-Server-5.6-Community-Edition/zend-server-community-edition.htm#deb_installation.htm


