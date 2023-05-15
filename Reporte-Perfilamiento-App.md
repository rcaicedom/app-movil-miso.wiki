Para la ejecución de esta actividad realizamos la ejecución del perfilamiento en 3 dispositivos distintos con las versiones optimizadas y sin optimizar. A continuación encontrará los resultados de cada ejecución. 
### Ejecución 1
* Carácteristicas del dispositivo: 

![image (1)](https://github.com/rcaicedom/app-movil-miso/assets/111368259/5768bad9-8663-40db-9ef8-62a1694e9912)

* Ejecución con versión No Optimizada:
![image (2)](https://github.com/rcaicedom/app-movil-miso/assets/111368259/21fd262f-0904-476d-9687-f27041a1b483)
 
* Ejecución con versión Optimizada: 
![image](https://github.com/rcaicedom/app-movil-miso/assets/111368259/7ed93197-14f3-4377-bb79-f55c960a44b8)

* Interpretación: 
Al realizar el perfilamiento de la app antes y después de optimizar, analizamos los resultados arrojados y encontramos que, tanto en consumo de memoria como consumo de CPU, no hubo una gran diferencia. En cuanto a memoria, los picos de uso llegan a los mismos puntos al iniciar actividades, que es entre 170 MB y 180 MB. Al analizar el uso de CPU, encontramos que para algunas actividades el uso disminuye y para otras aumenta, de la siguiente manera:

|Actividad| % CPU en App No Optimizada | % CPU en App Optimizada|
|-----|-----|----|
|AlbumesActivity| 8 - 13% | 8 - 11% |
|AlbumesDetalleActivity|3 - 5%| 7%|
|ColeccionistasActivity|6%|8%|
|ColeccionistasDetalleActivity| 3 - 5% | 3% |
|ArtistasActivity| 9% | 8% |
|ArtistasDetalleActivity| 5% | 5% |

Como se puede apreciar, en promedio no hubo una diferencia apreciable en el porcentaje de consumo de CPU entre todas las actividades.
