Esta wiki ilustra como poner a funcionar el codigo inicial sucio y ofuscado de selectra de Sisalud, sin mejoras añadidas.

Este codigo inicial es el de Asys Consultores, en esta wiki se ilustra como ponerlo a funcionar de manera minima sin los cambios de mejoras o de arreglos para que funcione pues esta muy desmojrado.

Los codigos de cualquier sucursal del gobierno a menos sea del centro simon bolivar son satelites, y no tendran gestion total.

## Requisitos basicos

    hardware :
        arquitectura x86 compatible, no usar 64 bits por la versin php
        memoria: minimo 2G dado se emplea largos post en envios de respuesta (mal codificado)
    software :
        os: debian linux 
        php5: 5.2 no usar 5.4 o superior
        apache2: necesita php_mod, no usar cgi ni fast_cgi.
        mysql: o mariadb, solo 5.0, 5.1 o 5.3, no usar 5.5 o 5.6 no es compatible.

USe el root de la base de datos ya que los desarrolladores anteriores eran muy estupidos y no sabian nada de seguridad aun si usasen desarrollo.

## Configuracion e instalacion

Los comandos listados y los paquetes aqui asumidos solo sirven plenamente con el repositorio modificado de venenux.

### Instalacion del software:

Ejecute este comando para asegurar el entorno de apache, ya que cuenta con 3 tipos de engine:

apt-get install libapache2-mod-php5 apache2.2-bin apache2-mpm-prefork mariadb-server mariadb-client git git-core

Cuando se le pida la clave para el root de mysql coloque "armadillo" puesto estamos en un entorno asumido desarrollo.

### Instalacion de las fuentes:

* Colocar las fuentes en htdocs

En la consola clonar a un directorio "pyme", debe llamarse asi sino no funciona, requerira internet:

cd /var/www git clone https://github.com/venenux/zaint.git pyme

Si no hay conexcion internet, descomprima un tar de este repo en dicho directorio NOTE que la estructura interna debera estar debajo de pyme, no como subdirectorio debajo de pyme, pyme contendra directorios como "nomina", "menu_systemas", etc.

* Limpiar de repositorio basura:

find . -name ".svn" -exec rm -rf {} \;
find . -name ".git" -exec rm -rf {} \;

*  Ajustar los permisos:

chown -R www-data:www-data /var/www/pyme/
chmod -R 775 /var/www/pyme

### Configuracion del entorno de servidor

* Configuracion de apache

Dado es un entorno de desarrollo, editar el archivo de configuracion /etc/apache2/apache2.conf y cambiar los valores siguientes:

    Timeout a 500
    MaxKeepAliveRequest a 0
    Loglevel a debug

IMPORTANTE loglevel dumpeara una gran cantidad de datos a el log, asi que es imperativo modificar el cron de rotado (logrotate) a que borre el archivo cada 24 horas o si pasa de 32 megas. Esto se realiza mas adelante.

TODO configurar 3 entornos en multipuertos con 3 selectras

*  Configuracion de php

Dado es un entorno de desarrollo, editar el archivo de configuracion /etc/php5/apache2/php.ini y cambiar los valores siguientes:

    output_buffering a 8192
    max_execution_time a 60
    max_input_time a 90
    memory_limit a 1024M
    error_reporting a E_ALL
    display_errors a On
    display_startup_errors a On
    log_errors a On
    log_errors_max_lenght a 0
    track_error a On
    html_errors a On
    post_max_size a 512M
    file_uploads a On
    upload_max_filesize a 512M
    default_socket_timeout a 120

Una vez finalizado guardar los cambios y reiniciar el servicio de apache /etc/init.d/apache2 restart para recargar los cambios.
Configuracion Multientorno de selectras

* habilitar los puertos a usar para dos selectra

Dado es un entorno de desarrollo, editar el archivo de configuracion /etc/apache2/ports.conf y agregar debalo de el 80 esto:

Listen 8083
Listen 8084

Despues antes de reiniciar corroborar que ningun puerto este abierto y usado por otro servicio asi:

netstat -putona | grep 8084

* configuracion multipuertos

Dado es un entorno de desarrollo, editar el archivo de configuracion /etc/apache2/sites-enabled/000-default y añadir 2 veces:

<VirtualHost *:808<EDITAR> >
    DocumentRoot /var/www/selectra<EDITAR>
    <Directory />
        Options FollowSymLinks
        AllowOverride All
    </Directory>
    <Directory /var/www/selectra<EDITAR>>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Order allow,deny
        allow from all
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/errorsy.log
    LogLevel debug
    CustomLog ${APACHE_LOG_DIR}/accesssy.log combined
</VirtualHost>

IMPORTANTE Se señala cada una de las tres secciones pegadas en el archivo la palabra "<EDITAR>" incluyendo los simbolos menor y mayor, por el numero de puerto y directorio correspondiente:

    Para selectra de asys: el puerto 8083 y directorio selectrasy
    Para selectra bolivar: el puerto 8084 y directorio selectrabo

Al terminar guardar los cambios

*  habilitar selectra asys de sisalud para multipuertos

Se montara un multipath para que el selectra este disponible tanto para el puerto 80 como para otro especifico mas adelante:

mkdir -p /var/www/selectrasy/pyme
chown -R www-data:www-data /var/www/selectrasy
mount /var/www/pyme /var/www/selectrasy/pyme --bind

*  colocar selectra fundiacion de ing simon bolivar

mkdir -p /var/www/selectrabo/
chown -R www-data:www-data /var/www/selectrabo

## configuracion de selectras:

### Configuracion de selectra del sisalud (Asys consultores)

Dado es un entorno de desarrollo, no intente ajustar los archivos o configurarlos mejor, solo edite y coloque los valores donde sean necesarios.

* Editar las conexciones a base de datos

Archivos a editar:

    nomina/lib/config.php -
    menu_sistemas/lib/config.php -
    general.config.inc.php
    selectraerp/config_bd.php -
    selectraerp/imagenes/config_bd.php
    selectraerp/libs/php/configuracion/config.php este tiene la variable que se debe usar como base de datos
    selectraerp/lib/config.php
    includes/config.php cuidado este tiene la db fake, momentaneamente conecta a mysql en fuentes originales
    generalp.config.inc.php
    contabilidad/lib/config.php~
    contabilidad/lib/config.php
    contabilidad/config_bd.php
    contabilidad/frame_archivos/lib/config.php~
    contabilidad/frame_archivos/lib/config.php
    contabilidad/frame_archivos/config_bd.php

TODO se edito los general, los marcados arriba

*  Ajustes de los archivos necesarios iniciales

### Inicializacion y configuracion base de datos

* Configuracion mariadb

TODO en construccion hay que ajustar unas cosas aqui pero a mi me enseñaron usar teiiiippeeee
Inicio y configuracion bases de datos

*  Crear las bases de datos iniciales

La unica base de datos que realmente se requiere es la de indices como "SELECTRA_CONF_PYME", cargar asi:

echo "CREATE DATABASE SELECTRA_CONF_PYME DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
mysql -u root -p SELECTRA_CONF_PYME < /var/www/pymes/includes/bbdd/SELECTRA_CONF_PYME.sql

Las otras dos son datos de ejemplo, si no se desea usar, borrelos de la tabla nomempresa.

echo "CREATE DATABASE pyme_administrativo DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
echo "CREATE DATABASE pyme_contabilidad DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
echo "CREATE DATABASE pyme_nomina DEFAULT COLLATE utf8_spanish_ci;" | mysql -u root -p mysql
mysql -u root -p pyme_flores_administrativo < pyme_administracion.sql 
mysql -u root -p pyme_flores_contabilidad < pyme_contabilidad.sql 
mysql -u root -p pyme_flores_nomina < pyme_nomina.sql
