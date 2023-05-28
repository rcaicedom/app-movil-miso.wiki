### Mejoras en Accesibilidad
Para este caso, inicialmente decidimos revisar las sugerencias del Lint de Android para revisar warnings se accesibilidad , 
nuestro principal warning fue Image Without content description, el cual fue correigido añadiendo las descripciones necesarias. 
Luego ejecutamos el AccesibilityScanner sobre la app, evidenciamos que teniamos varios problemas, formato de texto, alineaciones, colores, los cuales pasamos a corregirlos y despues de esto volvimos a correr el AccesibiliyScanner donde los errores se redujeron bastante y muchas de las pantallas aparecen sin sugerencias.

Para mas detalle puede dirijirse al reporte de Accesibilidad en el siguiente link [Reporte Accesibilidad](https://github.com/rcaicedom/app-movil-miso/wiki/Accesibilidad), donde podrá encontrar documetación más detalladaa al respecto.


### Mejoras para consumo de memoria
Para manejar el consumo de memoria, se utilizó una estrategia de caching, en la cual se "cachean" los albumes, artistas y coleccionistas una vez se accede al detalle de estos. De esta forma, al ingresar nuevamente al detalle (en caso de que se encuentre en memoria), no se hace un nuevo llamado HTTP al back sino que la información se obtiene directamente de memoria. Para el caching utilizamos la estructura LruCache de android. 

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/08a7250f-8a12-4e18-9af9-8323aabcdeb8)

A continuación se puede apreciar el código en el repositorio de albumDetalle para seleccionar la fuente de información (llamado al back o caché):

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/da1c3495-9b80-4e33-a832-bd8227c308db)

### Mejorar pata evitar ANR's

Para evitar ANRs utilizamos corrutinas en todos los llamados asíncronos al back o a la información en caché. De esta forma, sin importar lo que tarde en solucionarse la petición, el hilo principal de la aplicación no se detiene. A continuación se puede observar la petición para obtener la lista de álbumes utilizando corrutinas:

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/35e22a85-4ae3-4fb6-8e2e-30e21bf3fe59)

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/73a4feef-f425-42de-bb8c-18a5c19cfffa)
 