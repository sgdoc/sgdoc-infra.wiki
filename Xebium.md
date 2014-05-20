# Xebium

## Pre-requisito.
* Java 1.7.0 openjdk
* Instalação dos pacotes requiridos:

http://blog.vinvalentine.com/2013/02/run-xebium-headless/?utm_source=rss&utm_medium=rss&utm_campaign=run-xebium-headless&utm_source=twitterfeed&utm_medium=twitter&utm_term=software+testing

xfonts-scalable  (nao achei no centos)

download Xebium, see here http://xebia.github.com/Xebium/ etc like so:
`git clone git://github.com/xebia/Xebium`
`cd ~/Xebium && nohup ./run.sh > run.log & Xvfb :1 -screen 0 1024x768x16 -nolisten inet6 & export DISPLAY=localhost:1.0`

`mojo-maven2-archetypes`

Por favor, esteja ciente de que Xebium tem dependências fixas em versões específicas do Selênio e FitNesse. A versão estável atual Xebium 0,10 depende Selenium 2.29.0, que funciona com as versões do Firefox até 18.0.x. 

` yum install jpackage-utils`
` mvn -Pfitnesse test`

### Firefox versao 10

`yum install firefox`

### Windows TrueType Fonts
`wget http://www.my-guides.net/en/images/stories/fedora12/msttcore-fonts-2.0-3.noarch.rpm`
`rpm -Uvh msttcore-fonts-2.0-3.noarch.rpm`

### Xorg-x11 
`yum install xorg-x11-fonts-base xorg-x11-fonts-misc xorg-x11-font-utils xorg-x11-fonts-Type1 xorg-x11-apps xorg-x11-fonts-100dpi.noarch xorg-x11-fonts-75dpi.noarch xorg-x11-fonts-cyrillic.noarch   xorg-x11-server-Xvfb gtk2-engines-devel`

## maven 3.1.0 

### Download e instalação

`wget http://ftp.unicamp.br/pub/apache/maven/maven-3/3.1.0/binaries/apache-maven-3.1.0-bin.tar.gz`

`tar -vzxf apache-maven-3.1.0-bin.tar.gz`

`mv apache-maven-3.1.0 /usr/local/`

`export  PATH=/usr/local/apache-maven-3.1.0/bin/:$PATH`


###  Verificando versão do maven
`mvn -v`

###  5.2  Levantar servico
xum install  git-core

 6  Xebium:
 git clone git://github.com/xebia/Xebium

tar -vzxf

cd Xebium

mvn -Pfitnesse test
nohup ./run.sh > run.log Xvfb :1 -screen 0 1024x768x16 -nolisten inet6  export DISPLAY=localhost:1.0

https://github.com/xebia/Xebium/releases/tag/xebium-0.10


https://www.mozilla.org/pt-BR/download/?product=firefox-17.0.1&os=win&lang=pt-BR

https://addons.mozilla.org/pt-br/firefox/addon/selenium-xebium-formatter/versions/


A versão estável actual Xebium 0,10 depende Selenium 2.29.0, que funciona com as versões do Firefox até 18.0.x. 



There is a workaround, that is creating your own formatter. You can do this as follows:

1. Open SeleniumIDE
2. Go to Options>Options select the Formats tab
3. Press the "Add" button
4. Now enter a name, i.e. Xebium Formatter
5. And past the content of the following file completely over the sample code in the format window:
https://github.com/xebia/Xebium/blob/master/src/main/ide/chrome/content/formats/xebiumformatter.js
6. Now press "Ok"
7. Completely close Selenium IDE and reopen
8. Now in Options>Format you can select the newly added format.





http://stackoverflow.com/questions/6298865/how-to-install-maven-into-red-hat-enterprise-linux-6

http://minimallinux.blogspot.com.br/2013/06/centos-6rhel-install-apache-maven.html

http://key2start.wordpress.com/2011/04/05/maven-on-centos/

http://www.itzgeek.com/how-tos/linux/centos-how-tos/how-to-install-microsoft-truetype-fonts-in-centos-6-rhel-6.html#axzz2ea1gnNDE
