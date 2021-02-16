## Instalación de WordPress en local

Para instalar WordPress de forma local hace falta lo siguiente:

* PHP 7.3 o superior
* MySQL 5.6 o MariaDB 10.1 o superior
* Un sistema operativo Windows 10 o equivalente en versión & funcion

Para esto antes instalar instalamos otra aplicación conocida como XAMPP, como es especificado en la pagina oficial de WordPress.

Lo primero es acceder a [https://www.apachefriends.org/es/download.html](https://www.apachefriends.org/es/download.html) donde podemos seleccionar el sistema operativo en el cual utilizaremos XAMPP, en el caso de esta Wiki será Windows 10.

Una vez descargado el instalador de XAMPP lo abrimos y se nos mostrará una ventana como la de abajo. Pulsamos _Next_.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_01.JPG)

Seleccionamos los componentes que queremos tener en Xampp, que en nuestro caso con MySQL y phpMyAdmin nos bastara, sin embargo podemos elegir más para futuros proyectos.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_02.JPG)

Elegimos donde queremos que se instale la carpeta de xampp.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_03.JPG)

Deseleccionamos la casilla de _Learn more about Bitnami for XAMPP_ para que no nos redireccione a internet.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_04.JPG)

Pulsamos _Next_

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_05.JPG)

Esperamos a que XAMPP se instale.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_06.JPG)

Ahora que se ha instalado abrimos el panel de control, que se abrirá automáticamente si no deseleccionamos la casilla.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_07.JPG)

Permitimos el acceso ya que el firewall lo detectara como posible amenaza para el sistema.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_08.JPG)

Ahora en el panel de control, pulsamos _Start_ en ambos Apache y MySQL.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_09.JPG)

Si se han iniciado correctamente sus nombres estarán encuadrados de color verde y podremos pasar al siguiente punto.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_10.JPG)

Escribimos en el buscador de un navegador lo que se ve em la siguiente imagen.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_11.JPG)

Esto anterior nos deja en la pagina principal desde la que podemos acceder a phpMyAdmin

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_12.JPG)

Pulsando arriba a la derecha donde pone phpMyAdmin accedemos al panel para configurar las bases de datos.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_13.jpg)

Antes de seguir, tenemos que colocar la carpeta descomprimida de WordPress que hemos descargado previamente en la pagina oficial de WordPress en la carpeta _C:\xampp\htdocs_.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_15.jpg)

Pulsamos en la barra de la izquierda arriba, nueva para crear una base de datos nueva. Le damos el nombre que corresponda a la carpeta que hemos situado anteriormente en htdocs.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_14.jpg)

Escribimos _localhost/(el nombre que se le haya dado a nuestra base/carpeta de WordPress) en el buscador y pulsamos _¡Vamos a ello!_.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_16.jpg)

En esta pestaña nombramos nuestra base de datos, usando como usuario **root** y sin contraseña, manteniendo el servidor de la base de datos como **localhost** y modificamos en prefijo de la tabla si queremos o podemos dejarlo predeterminado. 

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_17.jpg)

Ahora hemos de hacer varios pasos: elegir un nombre para el WordPress, el nombre del usuario principal, una contraseña para este y un correo electrónico e instalamos.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_18.jpg)

Después de la instalación accedemos a la pagina.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_19.jpg)

Escribimos el usuario y la contraseña establecidos anteriormente.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_20.jpg)

Y con esto y un bizcocho ya tenemos nuestra pagina de WordPress instalada de forma local para su personalización.

![](https://github.com/ManelGarcia/UF3A4-wordpress/blob/main/XAMPP_21.jpg)

**_Glosario:_**

* Back end: Es la parte que ve el programador, con todo escrito en un lenguaje difícil de comprender para el usuario promedio. En el caso de WordPress seria el wp-admin de WordPress _(http://localhost/wordpress/wp-admin/)_
* Front end: Es la parte que ve el cliente/usuario de la pagina, todo más estético y comprensible para este. En el caso de WordPress es la pagina en si que estamos creando _(http://localhost/wordpress/)_
* Database: Es donde se almacena los datos en colección organizada de datos a los que se accede electrónicamente desde un sistema informático. En este caso estaría en phpMyAdmin (http://localhost/phpmyadmin/db_structure.php?server=1&db=wordpress).
* htdocs: donde se almacena localmente los datos sobre WordPress. Se encuentra en la carpeta de XAMPP, en el disco que la hayamos instalado (C:\xampp\htdocs).
* PHP: Es un lenguaje de scripting del lado del servidor que está incrustado en HTML. La mayor parte del núcleo del software de WordPress está escrito en PHP.
* phpMyAdmin: Es una herramienta para administrar MySQL a través de un navegador web. En el caso de WordPress nos permite crear con comodidad una base de datos para nuetro WordPress (http://localhost/phpmyadmin/index.php).
* Role: Es el control que tiene un usuario respecto a WordPress. Dependiendo del rol se tiene un usuario puede modificar más o no puede según el nivel que tenga.
* Servidor Web: Apache, por ejemplo, es un programa que utiliza HTTP para servir los archivos que forman páginas Web a los usuarios, en respuesta a sus solicitudes, que son reenviados por los clientes HTTP de sus ordenadores.
* Widget, WordPress Widgets: Es un elemento de una interfaz gráfica de usuario que muestra información o proporciona una forma específica para que un usuario interactúe con una aplicación. En WordPress, los widgets son bloques de contenido que puede agregar a las barras laterales, pies de página y otras áreas de su sitio para proporcionar una manera simple y fácil para que los usuarios de WordPress controlen el diseño y el contenido de su sitio sin tener que codificar.