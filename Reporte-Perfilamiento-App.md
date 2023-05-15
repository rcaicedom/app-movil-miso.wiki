Para la ejecución de esta actividad realizamos la ejecución del perfilamiento en 3 dispositivos distintos con las versiones optimizadas y sin optimizar. A continuación encontrará los resultados de cada ejecución. 
### Ejecución 1
* Carácteristicas del dispositivo: 

![image (1)](https://github.com/rcaicedom/app-movil-miso/assets/111368259/5768bad9-8663-40db-9ef8-62a1694e9912)

* Ejecución con versión No Optimizada:
![image (2)](https://github.com/rcaicedom/app-movil-miso/assets/111368259/21fd262f-0904-476d-9687-f27041a1b483)
 
* Ejecución con versión Optimizada: 
![image](https://github.com/rcaicedom/app-movil-miso/assets/111368259/7ed93197-14f3-4377-bb79-f55c960a44b8)

### Ejecución 2
* Carácteristicas del dispositivo: 

![captura_de_pantalla_2023-05-14_a_la_s__8 48 46_p m _480](https://github.com/rcaicedom/app-movil-miso/assets/53886791/747e1489-115e-4e4c-9f8e-8a07e0be2d14)


* Ejecución con versión No Optimizada:

![captura_de_pantalla_2023-05-14_a_la_s__8 43 04_p m _720](https://github.com/rcaicedom/app-movil-miso/assets/53886791/605b1456-7c37-45f2-861e-447945d95891)

 
* Ejecución con versión Optimizada: 

![captura_de_pantalla_2023-05-14_a_la_s__8 42 20_p m _720](https://github.com/rcaicedom/app-movil-miso/assets/53886791/7e99452a-8e73-4993-8cd6-479ba11c8527)

### Ejecución 3

* Características del dispositivo

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/7b88d8c3-9698-41a5-9156-44a5e2c320e9)


* Ejecución con versión No Optimizada:

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/c20579ef-14ea-4fb9-9afd-72b988a03fc1)


* Ejecución con versión Optimizada:

![image](https://github.com/rcaicedom/app-movil-miso/assets/53886791/3f212165-ad6a-4116-9ab6-908e0345edba)


###  Interpretación: 
Al realizar el perfilamiento de la app antes y después de optimizar, analizamos los resultados arrojados y encontramos que, tanto en consumo de memoria como consumo de CPU, no hubo una gran diferencia. En cuanto a memoria, los picos de uso llegan a los mismos puntos al iniciar actividades, que es entre 170 MB y 180 MB, y los valles se encuentran entre 140 MB y 150MB. Al analizar el uso de CPU, encontramos que para algunas actividades el uso disminuye y para otras aumenta, de la siguiente manera:

|Actividad| % CPU en App No Optimizada | % CPU en App Optimizada|
|-----|-----|----|
|AlbumesActivity| 8 - 13% | 8 - 11% |
|AlbumesDetalleActivity|3 - 5%| 7%|
|ColeccionistasActivity|6%|8%|
|ColeccionistasDetalleActivity| 3 - 5% | 3% |
|ArtistasActivity| 9% | 8% |
|ArtistasDetalleActivity| 5% | 5% |

Como se puede apreciar, en promedio no hubo una diferencia apreciable en el porcentaje de consumo de CPU entre todas las actividades. Este análisis corresponde a la ejecución numero 1. Las demás ejecuciones muestran un comportamiento muy similar, por lo que no vale la pena extraer los datos puntuales de estos, sino que los datos de la ejecución 1 bastan para tener una noción del consumo de recursos de la app. Cabe resaltar que la ejecución número 3 se realizó en un emulador, ya que fue imposible para el equipo conseguir un tercer dispositivo Android. En esta ejecución se encontró un aumento en el consumo de CPU y una  disminución en el uso de memoria. A pesar de esto, el comportamiento del consumo de recursos de la app fue muy similar a las demás ejecuciones, y no varió significativamente con respecto al perfilamiento No Optimizado contra el Optimizado.
