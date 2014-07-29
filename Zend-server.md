To install Zend Server, the first thing you have to do is to setup the repository for downloading the Zend Server package.

 
	

 

Instructions on how to complete a procedure
	

To setup the environment:

    Define a repository by opening the following file: /etc/apt/sources.list , and adding the line:

deb http://repos.zend.com/zend-server/6.3/deb server non-free

For Ubuntu 12.04 and above or Debian 7 and above, use:

deb http://repos.zend.com/zend-server/6.3/deb_ssl1.0 server non-free

For Ubuntu 13.10, use:

deb http://repos.zend.com/zend-server/6.3/deb_apache2.4 server non-free

    Add Zend's repository public key by running:

# wget http://repos.zend.com/zend.key -O- |apt-key add -

    If you are using sudo to run each command the next command requires using sudo following the '|' (pipe) symbol as follows:

# wget http://repos.zend.com/zend.key -O- | sudo apt-key add -

    To synchronize with Zend's repository run:

# aptitude update

Now you can use "aptitude" to handle the installations, upgrades and additional packages.

 
	

 

Instructions on how to complete a procedure
	

To install:

    Once the repository is set up, run the appropriate command according to the PHP version (5.3, 5.4 or 5.5) you require:

# aptitude install zend-server-php-<PHP Version>

    Each package locates and downloads all relevant packages from the web.
    The actual installation will require your confirmation.
    After installing, a completion notification will appear, with a notice that the servers have started.

    To access the Zend  Server UI, open your browser at: https://<Server_IP>:10082/ZendServer (secure), or http://<Server_IP>:10081/ZendServer.

# Pós instalação
  
  Adicionar diretório de instalação no PATH:
  - Editar o arquivo ~/.bashrc adicionando:
    PATH=$PATH:<install_path>/bin
    LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<install_path>/lib

  - Salve o arquivo;
  - Execute o seguinte comando para atualizar:
    source ~/.bashrc

  Adicionar a mesma configuração acima no arquivo /etc/profile e executar o seguinte comando para atualização do profile:
    source /etc/profile