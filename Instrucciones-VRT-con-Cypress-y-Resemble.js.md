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
./node_modules/.bin/cypress open #abrir cypress
npm install --save-dev cypress-cucumber-preprocessor  # Instalar cucumber para BDD
npm install resemblejs # Para analizar las imágenes
```

Se instalan las dependencias de cypress, cucumber y resemble.js

### Escenarios Analizados con cypress

| Escenario | Detalle | Archivo Pruebas (V3.42) |Archivo Pruebas (V4.44) |
| ------------- | ------------- |------------- |------------- |
| 1  | Crear un post y que este sea visible para el usuario.  | [escenario-1.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-1/escenario-1.js)  |[escenario-1.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-1-v444/escenario-1-v444.js)|
| 2  | Crear un post con tag y que sea filtrable por el usuario según su tag.  | [escenario-2.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-2/escenario-2.js)  |[escenario-2.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-2-v444/escenario-2-v444.js)  |
| 3  | Crear un post con tag, y buscarlo en el listado de administracion filtrando por tag.  | [escenario-3.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-3/escenario-3.js)  |[escenario-3.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-3-v444/escenario-3-v444.js)  |
| 7  | Crear un post y que este sea visible para el usuario, despublicarlo y que el usuario no pueda verlo.  | [escenario-7.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-7/escenario-7.js)  |[escenario-7.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-7-v444/escenario-7-v444.js)  |
| 8  | Crear un post y despublicarlo, revisar que este quede en la sección de drafts.  | [escenario-8.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-8/escenario-8.js)  |[escenario-8.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/cypress/integration/resource/escenario-8-v444/escenario-8-v444.js)  |




### Archivos para configurar y controlar Resemble.js

```
touch index.js # Instrucciones para el funcionamiento de la prueba de regresión visual
touch config.json  # configuraciones de parámetros para la prueba
```
Para ver el detalle revise los siguientes archivos 

- [index.js](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/index.js)
- [config.json](https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/config.json)

- [Documentación Oficial](https://rsmbl.github.io/Resemble.js/)

Cada carpeta de imágenes de cada escenario analizado con Cypress se dejo en una carpeta llamada [screenshot](https://github.com/miso-alejosaur/e2e-testing/tree/main/resemble-cypress/screenshots) separado por cada versión Ghost que fue analizada para estos escenarios.

Para ejecutar el test una vez se tienen las imágenes desde Cypress basta llamar el archivo index.js

`node index.js`

El reporte de salida de las pruebas hechas con resemble puede verse desde [acá](https://htmlpreview.github.io/?https://github.com/miso-alejosaur/e2e-testing/blob/main/resemble-cypress/results/report.html)

