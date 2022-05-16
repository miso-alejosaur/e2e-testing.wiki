Para ejecutar estas pruebas se prepararon las dos versiones para ejecutar via Docker.

Con la versión 3.42 y la versión 4.44

Para descargar la imagen de Ghost y dejar corriendo se utiliza la siguiente instrucción. Se requiere docker instalado previamente.

Esta `versión 3.42.0` queda visible desde el puerto 3001 (http://localhost:3001/ghost).

`docker run -d -e url=http://localhost:3001 -p 3001:2368 --name ghost_3.42 ghost:3.42`

Para el caso de la `versión 4.44.0` queda visible desde el puerto 3002 (http://localhost:3002/ghost).

`docker run -d -e url=http://localhost:3002 -p 3002:2368 --name ghost_4.44.0 ghost:4.44.0`

### Iniciar Proyecto de cero.

```
npm init  #inicializar un proyecto
npm install cypress --save-dev  #instalar cypress
npm install --save-dev cypress-cucumber-preprocessor  # Instalar cucumber para BDD
npm install resemblejs # Para analizar las imágenes
```

Se instalan las dependencias de cypress, cucumber y resemble.js

### Archivos para configurar y controlar Resemble.js

```
touch index.js # Instrucciones para el funcionamiento de la prueba de regresión visual
touch config.json  # configuraciones de parámetros para la prueba
```
Para ver el detalle revise los siguientes archivos 

- [index.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/index.js)
- [config.json](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/config.json)

- [Documentación Oficial](https://rsmbl.github.io/Resemble.js/)


El reporte de salida de las pruebas hechas con resemble puede verse desde [acá](https://htmlpreview.github.io/?https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/results/report.html)

