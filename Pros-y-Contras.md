# Puntos a favor y en contra de herramientas de automatización de pruebas

## Puntos a favor

### Kraken

* Es una herramienta que permite ejecutar pruebas, tener un buen resultado de cada uno de los escenarios configurados.
* Permite configurar escenarios de manera independiente, sus pasos y resultados.
* El reporte en HTML da información relacionada al flujo de ejecución, en donde se pueden observar screenshots.
* En el reporte permite ver configuración del navegador y detalle en tiempos de ejecución de la prueba.
* Permite manejar Given When Then y objectPage, de esta manera se pueden aislar los componentes de ejecucion y las instrucciones en las pruebas.
* Se pueden generalizar pasos para ser usados en diferentes escenarios.
* Requiere de conocimientos basicos en JavaScript y Cucumber.

### Cypress

* Su uso es bastante sencillo, en especial en términos de disparo y análisis de resultados de pruebas
* La suite de herramientas incorporadas es tipo "best of breed" en que reusa varias librerias populares como Mocha para definir su set de instrucciones integrado, haciéndola bastante robusta y algo amigable con nuevos usuarios que conozcan ya las susodichas.
* Los scripts de prueba generados son de tipo en cadena, fáciles de entener apenas se conocen las instrucciones fundamentales de Cypress, ej., cy.get o cy.as() y favorecen autonomía de instrucciones tipos "this" de Javascript que no interactuan bien con el contexto de funciones arrow y similares.
* Aun en modo visual, su ejecución de pruebas es bastante rápido.
* Resalta y diferencia con claridad errores de scripts ejecutados o a ejecutar, y diferencia errores de la aplicación bajo prueba.
* Ofrece overrides como {force.true} para interactuar con elementos que en teoría un usuario web no estaría en capacidad de interactuar en un caso de uso real (ej. elementos no clickeables por visibilidad).


### Playwright

* Fácil instalación, ya que solo requiere de declarar las dependencias e instalarlas mediante línea de comando.
* Posee herramienta de debug, que te permite tener en tiempo real el paso a paso del script y analizar los valores del estado.
* Integración nativa con javascript, lo que permite utilizar javascript vanilla o typescript en caso se requiera utilizar programación orientada a objetos.
* Permite ejecución de pruebas en modo headless browser.
* Ejecución nativa rápida.

## Puntos en contra

### Kraken

* La información de instalación en el sitio no es muy clara.
* El tamaño de pantalla en donde se ejecuta la prueba puede afectar el resultado esperado.
* Las ejecuciones de los escenarios configurados (file.feature) no se pueden ordenar.
* En ocasiones los errores al ejecutar pruebas no son del todo claros. EJ: Al tener error de sintaxis en .feature
* Los errores en ejecución de escenarios son bloqueantes para todo el flujo de escenarios creados.

### Cypress

* Su instalación puede ser algo confusa, en especial para personas acostumbradas a instaladores
* Su instalación e inicialización de primera vez puede tomar un tiempo notable según la máquina donde se instala
* Sus funcionalidades pueden no ser tan intuitivas sin haber leído guías tipo Getting Started
* Aunque soporta Javascript/Typescript, su sintaxis favorece instrucciones exclusivas de las librerías integradas en Cypress, asi que compatibilidad completa con código preexistente de testing de otras herramientas que también usan como base dichos lenguajes no se garantiza del todo sin requerir modificaciones al código.
* Puede ser confuso y tiene cierta curva de aprendizaje para el buen uso de las funciones incorporadas en Cypress sobre Javascript/Typescript puro.

### Playwright

* Requiere configuración de browser para que los errores de tamaño de pantalla no sean un bloqueante.
* No graba video del flujo realizado.
* Su integración con otros frameworks de pruebas como Jest pueden hacer lentas las ejecuciones.

