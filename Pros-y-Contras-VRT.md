# Puntos a favor y en contra de herramientas de pruebas de regresión visual (VRT)

## Puntos a favor

### Resemble.js

* Es una biblioteca basada en node-canvas, lo que da cierta robustez.
* Es liviana tanto en consumo de memoria como espacio en disco.


### BackstopJS

* Opera como una suite liviana de reportes HTML con solo 3 pasos (init, test, approve)
* Maneja bajo código en el sentido en que requiere poca configuración para permitirle generar un reporte.


## Puntos en contra

### Resemble.js

* Es solo una biblioteca de comparación de imágenes, no provee creación de reportes out of the box.


### BackstopJS

* No es claro hasta que punto es compatible con cualquier script basado en API de automatización de pruebas, solo se limitan a indicar que mediante la opcion `hoverSelectors` (y asociados) soportan Puppeteer y Playwright.