Welcome to the fbcmd4j wiki!

# Acerca de
fbcmd4j es la creación de un cliente en Facebook en línea de comando.

Utiliza la librería Facebook4J para realizar la conexión con el API de Facebook y Apache Log4j 2 para crear logs sobre los eventos de la aplicación como lo son:

*Obtener el newsfeed

*el wall 

*guardar la salida de un archivo (esatado)

# Guías

Clonar el repositorio
https://github.com/al02783832/fbcmd4j/ 

*Importar a Eclipse

1.	Dar clic en File -> Import -> Existing Projects into Workspace.

2.	Seleccionar la carpeta raíz donde se clonó el proyecto.


*Configuración de las propiedades

Dentro del archivo fbcmd4j.properties se puede modificar la configuración de la conexión al API de Facebook

1.	oauth.appId Id de la aplicación

2.	oauth.appSecret Clave secreta de la aplicación,

3.	oauth.permissions Permisos que necesita la aplicación para acceder a la información de FB

4.	oauth.accessToken Token de acceso del usuario.


*Exportar .jar

1.	Dar clic derecho al proyecto en Eclipse.

2.	Seleccionar Export -> Runnable JAR file.


* Ejecutar .jar

1.	Abrir la carpeta bin.

2.	Abrir la terminal (utilizar privilegios de administrador en Windows).

3.	Navegar a la carpeta fbcmd4j/bin en archivo fbcmd4j.jar.

4.	Ejecutar el comando java -jar fbcmd4j.jar

