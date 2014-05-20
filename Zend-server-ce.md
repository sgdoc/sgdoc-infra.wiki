# Zend-server-ce

## Instalação do Zend-server-ce

### Adicione o repositorio da zend

> * Edite o arquivo “vi /etc/yum.repos/zend.repo”.

<pre>
vi /etc/yum.repos.d/zend.repo
</pre>

> * Adicione o conteúdo

<pre>
[Zend]
name=Zend Server
baseurl=http://repos.zend.com/zend-server/rpm/$basearch
enabled=1
gpgcheck=0

[Zend_noarch]
name=Zend Server - noarch
baseurl=http://repos.zend.com/zend-server/rpm/noarch
enabled=1
gpgcheck=0
</pre>

## Instale o zend-server-ce com php 5.3 

> * Digite o comando

<pre>
yum install zend-server-ce-php-5.3
</pre>

> * * * Saida do comando:

<pre>
Installed:
  zend-server-ce-php-5.3.noarch 0:5.6.0-356

Dependency Installed:
  apr.i686 0:1.3.9-5.el6_2                                                      apr-util.i686 0:1.3.9-3.el6_0.1
  apr-util-ldap.i686 0:1.3.9-3.el6_0.1                                          cli-tools-zend-server.noarch 0:5.6.0-265
  deployment-daemon-zend-server.i386 0:5.6.0-278                                deployment-extension-zend-server.i386 0:5.6.0-278
  httpd.i686 0:2.2.15-26.el6.centos                                             httpd-tools.i686 0:2.2.15-26.el6.centos
  jq-daemon-zend-server.i386 0:5.6.0-288                                        libframework1-zend-server.noarch 0:1.11.1-21
  liboci8-zend.i386 0:11.2.0.2-1                                                libtool-ltdl.i686 0:2.2.6-15.5.el6
  lighttpd-zend-server.i386 0:1.4.26-14                                         mod-php-5.3-apache2-zend-server.i386 0:5.3.14-0
  php-5.3-bcmath-zend-server.i386 0:5.3.14-0                                    php-5.3-bin-zend-server.i386 0:5.3.14-0
  php-5.3-bz2-zend-server.i386 0:5.3.14-0                                       php-5.3-calendar-zend-server.i386 0:5.3.14-0
  php-5.3-cm-utils-pe-zend-server.i386 0:1.0.14-260                             php-5.3-code-tracing-zend-server.i386 0:5.6.0-279
  php-5.3-common-extensions-zend-server.noarch 0:5.6.0-279                      php-5.3-ctype-zend-server.i386 0:5.3.14-0
  php-5.3-curl-zend-server.i386 0:5.3.14-0                                      php-5.3-data-cache-zend-server.i386 0:5.6.0-274
  php-5.3-debugger-zend-server.i386 0:5.3.33-265                                php-5.3-dev-zend-server.i386 0:5.3.14-0
  php-5.3-download-server-zend-server.i386 0:1.5.48-260                         php-5.3-exif-zend-server.i386 0:5.3.14-0
  php-5.3-extension-manager-zend-server.i386 0:5.6.0-266                        php-5.3-fcgi-zend-server.i386 0:5.3.14-0
  php-5.3-fileinfo-zend-server.i386 0:5.3.14-0                                  php-5.3-ftp-zend-server.i386 0:5.3.14-0
  php-5.3-gd-zend-server.i386 0:5.3.14-0                                        php-5.3-gettext-zend-server.i386 0:5.3.14-0
  php-5.3-gui-zend-server.noarch 0:6.1.38-323                                   php-5.3-imap-zend-server.i386 0:5.3.14-0
  php-5.3-intl-zend-server.i386 0:5.3.14-0                                      php-5.3-jobqueue-zend-server.i386 0:5.6.0-299
  php-5.3-json-zend-server.i386 0:5.3.14-0                                      php-5.3-ldap-zend-server.i386 0:5.3.14-0
  php-5.3-mbstring-zend-server.i386 0:5.3.14-0                                  php-5.3-mcrypt-zend-server.i386 0:5.3.14-0
  php-5.3-monitor-lite-zend-server.i386 0:4.1.159-293                           php-5.3-monitor-ui-zend-server.i386 0:5.6.0-290
  php-5.3-mysql-zend-server.i386 0:5.3.14-0                                     php-5.3-mysqli-zend-server.i386 0:5.3.14-0
  php-5.3-oci8-zend-server.i386 0:5.3.14-0                                      php-5.3-optimizer-plus-zend-server.i386 0:5.6.0-277
  php-5.3-page-cache-zend-server.i386 0:6:5.6.0-282                             php-5.3-pdo-mysql-zend-server.i386 0:5.3.14-0
  php-5.3-pdo-oci-zend-server.i386 0:5.3.14-0                                   php-5.3-pdo-pgsql-zend-server.i386 0:5.3.14-0
  php-5.3-pgsql-zend-server.i386 0:5.3.14-0                                     php-5.3-phar-zend-server.i386 0:5.3.14-0
  php-5.3-posix-zend-server.i386 0:5.3.14-0                                     php-5.3-session-clustering-zend-server.i386 0:4.2.76-266
  php-5.3-soap-zend-server.i386 0:5.3.14-33                                     php-5.3-sockets-zend-server.i386 0:5.3.14-0
  php-5.3-sqlite-zend-server.i386 0:5.3.14-0                                    php-5.3-tidy-zend-server.i386 0:5.3.14-0
  php-5.3-tokenizer-zend-server.i386 0:5.3.14-0                                 php-5.3-xsl-zend-server.i386 0:5.3.14-0
  php-5.3-zend-extensions.noarch 0:5.6.0-267                                    php-5.3-zendutils-zend-server.i386 0:5.6.0-267
  php-5.3-zip-zend-server.i386 0:5.3.14-0                                       zend-base.i386 0:5.6.0-284
  zend-server-doc.noarch 0:5.6.0-265                                            zend-server-framework.noarch 0:1.12.0-9
  zend-server-framework2.noarch 0:2.0.2-293

Complete!

</pre>

##  Instale codigo fonte do php5,3

<pre>
yum install php-5.3-source-zend-server
</pre>

> *  Saída

<pre>
Installed:
  php-5.3-source-zend-server.noarch 0:5.3.14-3
Complete!
</pre>

## Acesse área administrativa do ZendServer CE pela primeira vez.

> * Digite o endereço “http://[server url or IP address]:10081” no navegador de sua preferencia.

> * Aceite o termo. E clique em Next.
<pre>
!https://projeto.sgdoc.icmbio.gov.br/attachments/download/3571/03-1.2.png!
</pre>

> * Informe uma senha que será requerida toda vez que for solicitada a área de administração do zend server CE. Para este manual adotaremos a senha 123456. Clique em “Next”.
<pre>
!https://projeto.sgdoc.icmbio.gov.br/attachments/download/3573/03-4-3.png!
</pre>

> * Clique em “Finish”.
<pre>
![](https://projeto.sgdoc.icmbio.gov.br/attachments/download/3572/03-4-4.png)
</pre>

![dasdasd](https://projeto.sgdoc.icmbio.gov.br/attachments/download/3572/03-4-4.png)

> * Tela administração
<pre>
!!
</pre>


Link da Licença Júridica Creative Commons
http://creativecommons.org/licenses/by-sa/2.5/br/legalcode