# ImageMagick 6.8.7-10

## Pré-requisitos
 * Zend-server instalado
 * ACESSO ao usuário root
 * ubuntu

###  Instalação dos pacotes requerido:

  `  aptitude install libxml2-dev libwmf-dev graphviz-dev libpng++-dev libpng-dev libjpeg-dev  libtiff-dev libfreetype6-dev ghostscript bzip2  libgd-dev  libghc-gd-dev liblcms-dev re2c autoconf`

### Remova versão anterior do ImageMagick

   `aptitude remove ImageMagick`

### Download do código fonte

   ` wget http://sourceforge.net/projects/imagemagick/files/old-sources/6.x/6.8/ImageMagick-6.8.7-10.tar.gz`

### Descompactar

   ` tar -zxvf  ImageMagick-6.8.7-10.tar.gz`

    `cd ImageMagick-6.8.7-10 `

### Inicie a configuração automática

  `./configure`

* Saída
`ImageMagick is configured as follows. Please verify that this configuration
matches your expectations.

Host system type: x86_64-unknown-linux-gnu
Build system type: x86_64-unknown-linux-gnu

                  Option                        Value
-------------------------------------------------------------------------------
Shared libraries  --enable-shared=yes		yes
Static libraries  --enable-static=yes		yes
Module support    --with-modules=no		no
GNU ld            --with-gnu-ld=yes		yes
Quantum depth     --with-quantum-depth=16	16
High Dynamic Range Imagery
                  --enable-hdri=no		no

Delegate Configuration:
BZLIB             --with-bzlib=yes		no
Autotrace         --with-autotrace=no		no
Dejavu fonts      --with-dejavu-font-dir=default	none
DJVU              --with-djvu=yes		no
DPS               --with-dps=yes		no
FFTW              --with-fftw=yes		no
FlashPIX          --with-fpx=yes		no
FontConfig        --with-fontconfig=yes		yes
FreeType          --with-freetype=yes		yes
GhostPCL          None				pcl6 (unknown)
GhostXPS          None				gxps (unknown)
Ghostscript       None				gs (9.10)
Ghostscript fonts --with-gs-font-dir=default	/usr/share/fonts/type1/gsfonts/
Ghostscript lib   --with-gslib=no		no
Graphviz          --with-gvc=no		
JBIG              --with-jbig=yes		yes
JPEG v1           --with-jpeg=yes		yes
JPEG-2000         --with-jp2=yes		no
LCMS v1           --with-lcms=yes		yes
LCMS v2           --with-lcms2=yes		no
LQR               --with-lqr=yes		no
LTDL              --with-ltdl=yes		no
LZMA              --with-lzma=yes		yes
Magick++          --with-magick-plus-plus=yes	yes
MUPDF             --with-mupdf=no		no
OpenEXR           --with-openexr=yes		no
PANGO             --with-pango=yes		no
PERL              --with-perl=no		no
PNG               --with-png=yes		yes
RSVG              --with-rsvg=no		no
TIFF              --with-tiff=yes		yes
WEBP              --with-webp=yes		no
Windows fonts     --with-windows-font-dir=	none
WMF               --with-wmf=no		no
X11               --with-x=			yes
XML               --with-xml=yes		yes
ZLIB              --with-zlib=yes		yes

X11 Configuration:
      X_CFLAGS        = 
      X_PRE_LIBS      = -lSM -lICE
      X_LIBS          = 
      X_EXTRA_LIBS    = 

Options used to compile and link:
  PREFIX          = /usr/local
  EXEC-PREFIX     = /usr/local
  VERSION         = 6.8.7
  CC              = gcc -std=gnu99 -std=gnu99
  CFLAGS          = -I/usr/include/freetype2 -fopenmp -g -O2 -Wall -fexceptions -pthread -DMAGICKCORE_HDRI_ENABLE=0 -DMAGICKCORE_QUANTUM_DEPTH=16
  CPPFLAGS        = -I/usr/local/include/ImageMagick-6
  PCFLAGS         = -fopenmp -DMAGICKCORE_HDRI_ENABLE=0 -DMAGICKCORE_QUANTUM_DEPTH=16
  DEFS            = -DHAVE_CONFIG_H
  LDFLAGS         = 
  MAGICK_LDFLAGS  = -L/usr/local/lib 
  LIBS            = -ljbig -llcms -ltiff -lfreetype -ljpeg -lpng12 -lfontconfig -lfreetype -lXt -lSM -lICE -lX11 -llzma -lxml2 -lz -lm -lgomp
  CXX             = g++
  CXXFLAGS        = -g -O2 -pthread
  FEATURES        = DPC OpenMP
  DELEGATES       = mpeg fontconfig freetype jbig jng jpeg lcms lzma png ps tiff x xml zlib
`

## Instalar

<pre>
make
make install
</pre>

## Checar versão

### Setar caminho do arquivo de configuração

`export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`

* Comando:

`MagickWand-config --version --cflags --cppflags --ldflags`

* * Saída do comando

` 6.8.7 Q16`

`~~fopenmp ~~DMAGICKCORE_HDRI_ENABLE=0~~DMAGICKCORE_QUANTUM_DEPTH=16`

`~~I/usr/local/include/ImageMagick-6`

`~~fopenmp ~~DMAGICKCORE_HDRI_ENABLE=0~~DMAGICKCORE_QUANTUM_DEPTH=16`

`~~I/usr/local/include/ImageMagick-6`

`~~L/usr/local/lib ~~lMagickWand-6.Q16~~lMagickCore-6.Q16`

***
## MagickWand 1.0.9. (http://www.imagemagick.org/)
-----------------------------------------------

### Download e instalação.

`wget http://www.magickwand.org/download/php/MagickWandForPHP-1.0.9-2.tar.gz`

`tar -zxvf  MagickWandForPHP-1.0.9-2.tar.gz`

`mv MagickWandForPHP-1.0.9 /usr/local/zend/share/php-source/php-5.3.28/ext/magickwand`

### Entrar no diretório de instalação do magickwand.

   ` cd /usr/local/zend/share/php-source/php-5.3.28/ext/magickwand`

### phpize:

    `/usr/local/zend/bin/phpize`

* Saída:
`Configuring for:`
`PHP Api Version:         20090626`
`Zend Module Api No:      20090626`
`Zend Extension Api No:   220090626`

### Compilar a extensão magickwand no php

    `./configure -with-php-config=/usr/local/zend/bin/php-config `

    `make `

    `make install`

* Saída
    `Installing shared extensions:     /usr/local/zend/lib/php_extensions/`

## Habilitar magickwand atraves da interface do zendserver php.

### Acesse a interface administrativa do zendserver ce.

   ` http://192.168.234.131:10081/ZendServer/`

Saída:

### Clique em “Load or Unload PHP Extensions”

### Procure pelo nome magickwand e habilite para on. E reinicie o zend-server.

### Reinicie o servidor web

    service zend-server restart

Imagick
-------

### Comando de instalação:

    /usr/local/zend/bin/pecl install imagick

### Ao solicitar a extensão, clicar em “enter” (ou seja autodetect)

### Habite a extensão através do painel do zend-server

### Reinicie o servidor

> Obs: após restart do PHP conferir se as extensões imagik e magikwand
estão ON

Link da Licença Júridica Creative Commons
http://creativecommons.org/licenses/by-sa/2.5/br/legalcode
