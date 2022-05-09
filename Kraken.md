# Ventajas
- Al estar construído sobre otros Frameworks, como WebdriverIO, es posible buscar la manera de realizar algunas acciones que no son mencionadas en la documentación de Kraken, como pulsar teclas.
- La interacción entre usuarios dentro de un feature permite hacer pruebas que pueden ser explicadas fácilmente a personas no técnicas.
- Los reportes son detallados, y los pantallazos son una buena guía para ver posibles puntos de fallo.
- Las palabras clave Given When Then no son estrictas entre el archivo feature y el archivo steps, lo cual evita tener que duplicar código.
- Es posible crear steps complejos para acciones repetitivas que implican más de un paso.
- Tiene algunos steps creados genéricos que son muy útiles para la mayoría de flujos

# Desventajas 
- En los reportes, al ser el nombre aleatorio, es difícil encontrar una ejecución específica.
- Se genera una carpeta de reporte por cada feature ejecutado, lo cual puede causar la creación de muchas carpetas y la dificil navegación en ellas, tal vez generando un reporte por ejecución sería más amigable la revisión de la misma.
- La ejecución siempre es headed, lo cual puede causar un consumo mayor de recursos que si pudiera ser headless.
- La acción "I navigate to page" solo tiene implementación por defecto para recibir un parámetro, por tanto no pueden ser usadas variables sin crear una implementación personalizada.
- No existe una opción para no guardar pantallazos, lo cual puede llenar rapidamente el almacenamiento mientras se crean los escenarios.
- No existe modo de ejecutar solo algunos .feature
- Los comandos de esperar mensaje tienen un tiempo máximo de espera que no es configurable, esto hace que sea necesario enviar varios mensajes si un usuario tiene que realizar varias acciones mientras otro espera, esto puede hacer que sea difícil entender el escenario, y también puede afectar el performance del test.