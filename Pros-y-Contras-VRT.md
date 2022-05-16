# Puntos a favor y en contra de herramientas de pruebas de regresión visual (VRT)

## Puntos a favor

### Resemble.js

* Es una biblioteca basada en node-canvas, lo que da cierta robustez.
* Es liviana tanto en consumo de memoria como espacio en disco.
* Permite construir reportes personalizados con algo más de trabajo.
* La configuración es sencilla, mediante el json es suficiente ordenarle como ejecutar.
* Creemos que para la naturaleza de nuestro ejercicio se adaptaba mejor al tomar las imágenes de directorios existentes.


### BackstopJS

* Opera como una suite liviana de reportes HTML con solo 3 pasos (init, test, approve)
* Maneja bajo código en el sentido en que requiere poca configuración para permitirle generar un reporte.
* Se pueden programar escenarios de ejecución de pruebas, pero con poca interacción.


## Puntos en contra

### Resemble.js

* Es solo una biblioteca de comparación de imágenes, no provee creación de reportes out of the box.
* Requiere de un conocimiento previo en HTML, JS y CSS para configurar los reportes.


### BackstopJS

* No es claro hasta que punto es compatible con cualquier script basado en API de automatización de pruebas, solo se limitan a indicar que mediante la opcion `hoverSelectors` (y asociados) soportan Puppeteer y Playwright.