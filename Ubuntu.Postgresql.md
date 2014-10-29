# Postgresql


## Pré-requisitos

* Sistema Operacional Linux Ubuntu já Instalado
* Acesso a internet 

## Instalação do banco de dados Postgresql pode ser realizada de duas forma:

### Através do repositório (Disponível no ubuntu 14)

`sudo aptitude install postgresql-client-9.3 postgresql-9.3 postgresql-9.3-postgis-2.1 postgresql-9.3-postgis-scripts`

***
ou
***
### Instalando atraves da compitalação do codigo fonte

## Instalando as dependências

> Em sua instalação padrão o Postgres necessita de alguns pacotes, que são:
* > zlib-devel 
* > gcc 
* > readline-devel 
 
## Instalação das dependências acima, basta utilizar o comando a seguir:

<pre>
#   sudo aptitude install libghc-zlib-dev  gcc libreadline-dev
</pre>

> > Obs.: Para quem não está habituado com o linux o sinal # representa que o comando deve ser executado com o usuário "root", ou com algum usuário que tenha condições de executá-lo com privilégios de "root". O usuário "root" é o "super usuário" do sistema. Como o nome sugere, este usuário tem permissão para fazer qualquer coisa na máquina.

* Infomar “yes” (y) em todas as etapas em que for questionado.

## Compilando o PostgreSQL

### O primeiro passo é construirmos uma estrutura de pastas para jogarmos nossos arquivos do Postgres e armazenarmos nosso banco de dados. O que eu costumo fazer é criar a seguinte estrutura inicial:

<pre>
/usr/local/pgsql - Diretório raiz para o PostgreSQL;
/usr/local/pgsql/data - Diretório do cluster do banco de dados, ou seja, onde os arquivos das tabelas serão armazenados;
/usr/local/pgsql/install - Diretórios com os arquivos de instalação;
</pre>

> * Para criar esta estrutura basta executar:

<pre>
# sudo mkdir /usr/local/pgsql /usr/local/pgsql/data /usr/local/pgsql/install
</pre>

> * O comando "mkdir" irá criar as pastas que estão separadas por espaço.

### Necessitamos dos arquivos do PostgreSQL para fazermos sua instalação e faremo o seguinte:

<pre>
# cd /usr/local/pgsql/install
</pre>

## Para entrarmos no diretório que conterá os arquivos de instalação:

<pre>
# wget http://ftp.postgresql.org/pub/source/v9.2.4/postgresql-9.2.4.tar.bz2
</pre>

O comando acima irá iniciar o download do código fonte do PostgreSQL. 

### Após a conclusão deveremos utilizar o comando tar:

<pre>
# sudo tar -xjvf postgresql-9.2.4.tar.bz2

</pre>

> > ... para descompactar os arquivos.

<pre>
# cd postgresql-9.2.4
</pre>

> > Após a descompactação uma nova pasta será criada, com o nome "postgresql-9.2.4". O comando acima fará com que entremos nela.

### Agora iremos iniciar a instalação propriamente dita do PostgreSQL
<pre>
# ./configure
# make
# make install
</pre>

> > O comando ./configure fará, dentre outras coisas, uma verificação de dependências;
> > O comando "make" compila o PostgreSQL e o comando "make install" o instala.

> > Neste ponto o PostgreSQL já está instalado, mas ainda não está pronto para funcionar. Vamos dar continuidade com a instalação do PostGIS e depois voltaremos ao PostgreSQL.
> > Procedimentos Pós-instalação

### Criando o usuário postgres

* O primeiro procedimento pós-instalação é criar um usuário com nome de "postgres". Alguns tutoriais ensinam a criar este usuário em outro momento da instalação, mas eu prefiro fazer tudo como root e só no final dar as permissões necessárias para o postgres. Este passo exige apenas o comando abaixo:

<pre>
# adduser postgres
</pre>

> Basta preencher o que é pedido. A senha, por se tratar de uma VM de teste, também será 'postgres'.
### Configurando as permissões para o postgres

> Nesta etapa faremos duas coisas. Entrar no diretório pgsql e setar o postgres como dono de todos os arquivos e pastas contidos neste diretório: 
<pre>
# cd /usr/local/pgsql/
# chown postgres ./ -R
</pre>

## Deste ponto em diante, deveremos executar os comando do PostgreSQL como usuário postgres.

### Criando um agrupamento de banco de dados (cluster)
> Neste passo iremos criar a estrutura física para armazenamento da base de dados com os seguintes comandos:

<pre>
# su postgres

</pre>
### Aqui trocamos de usuário. Agora estamos trabalhando como usuário postgres.
 
<pre>
$ cd /usr/local/pgsql/bin
$ ./initdb ../data/
exit

</pre>

> > Nos comandos acima entramos no diretório dos binários do PostgreSQL e inicializamos um cluster de banco de dados em /usr/local/pgsql/data. Repare a troca do # pelo $, indicando que os comando subsequentes não são dados em modo super usuário (root) e sim pelo usuário postgres, neste caso.

### Configurando o PostgreSQL para iniciar junto com o sistema
> Realizamos a copia do script de iniciação automatica para o diretorio init.d. Esta operação devera ser realizada como usuário root.

<pre>
cd /usr/local/pgsql/install/postgresql-9.2.4/contrib/start-scripts/ 
cp linux /etc/init.d/postgresql
cd /etc/init.d/ 
chmod +755 postgresql
./postgresql start
</pre>

### Copia arquivo de inicialização para a pasta /etc/init.d com o nome de postgresql.

### Depois é só avisar para o sistema que existe um novo serviço:

<pre>
#update-rc.d -f postgresql defaults
</pre>
 
Link da Licença Júridica Creative Commons
http://creativecommons.org/licenses/by-sa/2.5/br/legalcode