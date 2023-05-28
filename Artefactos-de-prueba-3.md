### Resultados de la estrategia de pruebas 

## Pruebas E2E: 
Adjuntamos el inventario de pruebas E2E realizadas.
[Inventario.de.Escenarios.de.Prueba.Entrega.3.xlsx](https://github.com/rcaicedom/app-movil-miso/files/11583594/Inventario.de.Escenarios.de.Prueba.Entrega.3.xlsx)


Adicional adjuntamos un corto video con los resultados de la ejecución [Video Ejecución pruebas E2E 2](https://uniandes-my.sharepoint.com/:v:/g/personal/r_caicedom_uniandes_edu_co/EXlfiFamtPxIqbJ812gHOAkBB8N2nPk5ed4QwoUwZ82iGA?e=fSvptF)

Nota: Para la correcta ejecución de las prueba asegurese de que el emulador tiene conexión a internet.

Scripts

Para las pruebas E2E se definió realizar una prueba por cada HU, encontrará el código de las pruebas en el repositorio en la ruta /app-movil-miso/blob/develop/Vinilos/app/src/androidTest/java/com/example/vinilos/E2ETests.java o yendo al siguiente [link](https://github.com/rcaicedom/app-movil-miso/blob/main/Vinilos/app/src/androidTest/java/com/example/vinilos/E2ETests.java): link
Reporte de defectos

Para esta iteración y con la estrategia de pruebas aplicadad no se encontraron defectos en la aplicación.

Análisis de desempeño

Puede encontrar el análisis de despeño en nuestra estrategia de pruebas en el siguiente link:

## Pruebas de Reconocimiento

Se hicieron dos tipos de pruebas de reconocimiento, aleatorias y exploración sistemática:

### Pruebas aleatorias (Monkey):

Para estas pruebas se utilizó la herramienta adb del SDK de Android Studio para lanzar eventos aleatorios sobre la interfaz gráfica de la aplicación. Se ejecutaron varias pruebas para poder identificar bugs o crashes dentro de la aplicación. Estas pruebas se ejecutaron con los siguientes parámetros para los eventos disparados:

// Event percentages:
//   0: 15.0%    (--pct-touch )         
//   1: 10.0%    (--pct-motion )        
//   2: 2.0%    (--pct-pinchzoom )     
//   3: 15.0%    (--pct-trackball )     
//   4: 0.0%    (--pct-rotation )      
//   5: 0.0%    (--pct-nav )           
//   6: 25.0%    (--pct-majornav )      
//   7: 15.0%    (--pct-syskeys )       
//   8: 2.0%    (--pct-appswitch )     
//   9: 2.0%   (--pct-flip )         
//   10: 1.0%  (--pct-anyevent )  

A continuación se muestrala grabación de una iteración del Monkey con 100000 eventos:

https://github.com/rcaicedom/app-movil-miso/assets/53886791/eced0060-b227-4d47-9c9f-8cef6687045b

### Pruebas de exploración sistemática

Para este tipo de pruebas se utilizó la herramienta TestLab de Firebase. Se ejecutaron diferentes escenarios de pruebas, 4 donde todos los eventos se disparaban al azar, sin ninguna guía, y otros 4 donde se dieron instrucciones iniciales para llegar a ciertas pantallas y luego dejar que se ejecutaran eventos aleatorios.

La lista de pruebas realizadas se puede apreciar a continuación:

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/299a55ac-2364-4d7b-9195-14c5518de092)

A continuación se encuentra un breve video explicando en general los resultados de las pruebas:

https://github.com/rcaicedom/app-movil-miso/assets/53886791/f1b3cf1e-8f21-4ebc-94f3-d58a5cd501e9

Tras analizar los resultados de las pruebas de reconocimiento, encontramos que no se produjeron crashes dentro de la aplicación ni se encontraron bugs, así mismo, los flujos definidos se respetaron y no se encontró ningún comportamiento anormal.
