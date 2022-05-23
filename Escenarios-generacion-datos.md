# Estrategia de redacción de escenarios con técnicas de generación de datos

Combinando 2 herramientas (Playwright y Kraken), probando formularios eje diferentes en cada escenario e2e (página, post, tags, perfil), usando las 3 técnicas (no cuentan, solo se usaron para fines didácticos) y definiendo miriada de oráculo (según script) se definieron más de 120 escenarios de testing con estrategia de datos, sea pool (A)-priori, pool (P)seudo-random, full (R)andom data scenario.

## Descripcion general

### **Playwright**

#### Se realizaron 22 escenarios de pruebas E2E sobre las funcionalidades creación pagina y edición de pagina.
Dichos test se encuentran en los archivos 
```json
DP001-random.test.ts
DP002-pseudo-random.test.ts
DP003-pseudo-random.test.ts
DP004-pseudo-random.test.ts
DP005-pseudo-random.test.ts
```
El archivo `DP001-random.test.ts` posee **10 escenarios** de pruebas utilizando la estrategia de escenarios aleatorios y la herramienta `fakerjs`.
Los escenarios validados son los siguientes:

> 1 - Crear y publicar una pagina con titulo random de 20 palabras y contenido random de 10 palabras.

> 2 - Crear y publicar una pagina con titulo random de 2000 caracteres y contenido random de 11 palabras.

> 3 - Crear y publicar una pagina con titulo random de 3 palabras y contenido random de 200 palabras.

> 4 - Crear y publicar una pagina con titulo vacío y contenido random de 100 palabras.

> 5 - Crear y publicar una pagina con titulo random de 5 palabras y contenido vacío.

> 6 - Crear y publicar una pagina con titulo vacío y contenido vacio.

> 7 - Crear y publicar una pagina con titulo random de 5 palabras, contenido random de 25 palabras y page url random de 3 palabras.

> 8 - Crear y publicar una pagina con titulo random, contenido random y page url vacio.

> 9 - Crear y publicar una pagina con titulo random, contenido random y page url de 191 caracteres.

> 10 - Crear y publicar una pagina con titulo random, contenido random, page url de 90 caracteres y texto excerpt con 1000 caracteres.


Los archivos `DP002-pseudo-random.test.ts, DP003-pseudo-random.test.ts, DP004-pseudo-random.test.ts, DP005-pseudo-random.test.ts` poseen 3 escenarios de pruebas cada uno, haciendo un total de **12 escenarios**, utilizando la estrategia de pool de datos (pseudo) aleatoreos y la herramienta `fakerjs`. Adicionalmente se hizo uso de la funcionalidad de pruebas parametrizadas que posee playwright.

> Escenario `DP002-pseudo-random.test.ts` (3 variaciones): 
   Crear y publicar una pagina con titulo random, contenido random y después editarlo con tuplas de datos generados al inicio de escenario de prueba.

> Escenario `DP003-pseudo-random.test.ts` (3 variaciones): 
   Crear y publicar una pagina con titulo random, contenido random y después editar pagina y la sección meta data con tuplas de datos generados al inicio 
   de escenario de prueba.

> Escenario `DP004-pseudo-random.test.ts` (3 variaciones): 
   Crear y publicar una pagina con titulo random, contenido random y después editar pagina y la sección twitter con tuplas de datos generados al inicio 
   de escenario de prueba.

> Escenario `DP005-pseudo-random.test.ts` (3 variaciones): 
   Crear y publicar una pagina con titulo random, contenido random y después editar pagina y la sección facebook con tuplas de datos generados al inicio 
   de escenario de prueba.

#### Se realizaron **12 escenarios** de pruebas E2E sobre la funcionalidades creación de post y edición de post.
Dichos test se encuentran en los archivos 
```json
DP006-apriori.test.ts
DP007-apriori.test.ts
DP008-apriori.test.ts
DP009-apriori.test.ts
```
Estos archivos poseen 3 escenarios de pruebas cada uno, haciendo un total de **12 escenarios**, utilizando la estrategia de pool de datos apriori y la herramienta `mockaroo`. Adicionalmente se hizo uso de la funcionalidad de pruebas parametrizadas que posee playwright.

> Escenario `DP006-apriori.test.ts` (3 variaciones): 
   Crear y publicar un post con titulo random, contenido random y después editarlo con set de datos obtenidos desde un archivos json.

> Escenario `DP007-apriori.test.ts` (3 variaciones): 
   Crear y publicar un post con titulo random, contenido random y después editar post y la sección meta data con set de datos obtenidos desde un 
   archivos json.

> Escenario `DP008-apriori.test.ts` (3 variaciones): 
   Crear y publicar un post con titulo random, contenido random y después editar post y la sección twitter con set de datos obtenidos desde un 
   archivos json.

> Escenario `DP009-apriori.test.ts` (3 variaciones): 
   Crear y publicar un post con titulo random, contenido random y después editar post y la sección facebook con set de datos obtenidos desde un 
   archivos json.

#### Se realizaron 30 escenarios de pruebas E2E sobre las funcionalidades editar perfil de usuario y crear nuevo post. Estan marcados de la forma pdxyz.test.ts; pd por Prueba con Datos.

10 estrategias usan las 3 técnicas de generación de datos (1-10, 11-20, 21-30), se usan oráculos por field diferente y entre scripts (1-6, 7-12, 13-18, 19-24, 25-30), NUNCA se comparten.

Se usa la leyenda para labelling de los tests de la siguiente forma:

`PDabcxy - Descripcion de escenario`

![image](https://user-images.githubusercontent.com/98668775/169742226-29556760-cb1e-4be6-8468-3a47697736fb.png)


Donde `a` es
A: A-priori (pool)
P: Pseudo aleatorio pool dinámico
R: Random, aka escenario aleatorio

Donde `b` puede ser
R: Robustez, 
F: Frontera, 

Donde `c` puede ser (aplica solo para frontera)
L: por debajo, Low
M: Sobre la frontera, Mid
H: Arriba de la frontera, High
             
Y `xy` es el número de escenario (01-30)

Recuerde setear el archivo `util/environment.ts` con la data original de perfil del usuario de pruebas empleado.

![image](https://user-images.githubusercontent.com/98668775/169741767-70b6332c-e4a9-4c8f-aadc-16213909f557.png)


### Detalle adicional

* Asteriscos para viñeta, lo demás sin asteriscos, numeraciones tipo 1. separados con nueva linea arman listados numérico