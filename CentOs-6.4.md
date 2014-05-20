# CentOs
======

## Instalação do Sistema Operacional.
----------------------------------

@ Este manual adotou em utilizar o NetInstall, uma imagem de boot com
apenas 7 MB para instalação via rede, onde o instalador baixa os pacotes
necessários via HTTP, FTP ou NFS durante a instalação via internet.\
Instalação do CentOs 6.4@

### Download da imagem do CentOs 6.4 NetInstall

     http://mirror.globo.com/centos/6.4/isos/i386/CentOS-6.4-i386-netinstall.iso

### Reinicio o computador realizando o boot através da imagem do netinstall.

### Selecione a opção “Install system with basic video driver”.

### Selecione a opção “Skip”.

### Selecione a linguagem do sistema operacional para “Portuguese (Brazilian)”.

### Selecione a Layout do teclado.

### Selecione a opção URL.

### Configure conexão

### Informe o endereço do repositório na internet. Neste manual optou pelo endereço “http://mirror.globo.com/centos/6.4/os/i386/”. Veja a relação de outros repositórios no link: “http://www.centos.org/modules/tinycontent/index.php?id=30” .

### Espere. Isso pode levar algum tempo, dependendo da sua conexão de Internet e o servidor.

### Siga os passos\
 11.1 INFORME O NOME DA MAQUINA\
 11.2 Localização \
 11.3 Informe uma senha para o usuário root\
 11.4 \
 11.5 Selecione a opção Utilize Todo o Espaço:

### Selecione \
 12.1 Iniciando Processo de Instalação.\
 12.2 Reniciar

### Logando no servidor. \
 13.1 Digite “root” para usuário:\
 13.2 Senha: 123456\
 13.2.1 Nota: Colocamos esta senha como ilustração. Mas aconselhamos a alterar a senha conforme política de segurança de sua organização;

### Segurança.

Este manual não contempla as politicas de segurança. Sendo assim
estaremos desabilitando o SELinux e o firewall proveniente do CentOS.
Para não afetar nas regras de instalações. E importante que estas
configurações sejam customizadas conforme a sua necessidade e
implementadas no ambiente de produção.

14.1 Desabilitar SELinux (“Security-Enhanced Linux”).\
 14.1.1 Nota: \
O SELinux (“Security-Enhanced Linux”) é uma implementação de uma
flexível e refinada arquitetura MAC (“Mandatory Access Control”).
SELinux provê uma política de segurança sobre todos os processos e
objetos do sistema baseando suas decisões em etiquetas contendo uma
variedade de informações relevantes à segurança. A lógica da política de
tomada de decisões é encapsulada dentro de um simples componente
conhecido como servidor de segurança (“security server”) com uma
interface geral de segurança.\
 14.1.2 Abra o arquivo de configuração do selinux. Neste exemplo
estaremos utilizando o comando “vi”.\
vi /etc/sysconfig/selinux

14.1.3 Localize a linha que contem a palavra “SELINUX =” e troque a
opção para DESABILITADA.

htt

14.2 Desabilitar o Firewall\
 14.2.1 Digite o comando “service iptables stop”.\
 14.2.2 Digite o comando “service ip6tables stop”.\
 14.2.3 Digite o comando “chkconfig iptables off”.\
 14.2.4 chkconfig ip6tables off”\
 14.2.5 Reinicie o servidor com o comando “reboot”.

### Instalação do certificado \
 15.1 Alterar o nome do servidor (caso esteja como localhost)\
 vi /etc/sysconfig/network

NETWORKING=yes\
 HOSTNAME=vm.sgdoc

15.2 Restarte configuração de rede\
 service network restart

15.3 Altere o arquivo hosts\
 vi /etc/hosts

192.168.234.131 10.197.42.36 vm.sgdoc\
 127.0.0.1 vm.sgdoc

15.4 Reinicie a maquina

15.5 Instale o mod ssl\
 yum install mod\_ssl

15.6 Gere o certificado\
 openssl req ~~x509~~nodes ~~days 365~~newkey rsa:2048 ~~keyout
/etc/pki/tls/private/localhost.key~~out /etc/pki/tls/localhost.crt

Link da Licença Júridica Creative Commons\
 http://creativecommons.org/licenses/by-sa/2.5/br/legalcode
