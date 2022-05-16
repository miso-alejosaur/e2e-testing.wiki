Para ejecutar estas pruebas se prepararon las dos versiones para ejecutar via Docker.

Con la versión 3.42 y la versión 4.44

Para descargar la imagen de Ghost y dejar corriendo se utiliza la siguiente instrucción. Se requiere docker instalado previamente.

Esta versión 3.42.0 queda visible desde el puerto 3001.

`docker run -d -e url=http://localhost:3001 -p 3001:2368 --name ghost_3.42 ghost:3.42`