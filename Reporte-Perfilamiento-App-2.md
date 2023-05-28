Para la ejecución de esta actividad realizamos la ejecución del perfilamiento en 3 dispositivos distintos con las versiones optimizadas y sin optimizar. A continuación encontrará los resultados de cada ejecución.

### Ejecución 1
* Carácteristicas del dispositivo:

<img width="628" alt="Captura de pantalla 2023-05-28 a la(s) 1 29 44 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/d05eb9ff-9c78-4851-ab8e-5e165621396b">

* Ejecución con versión No Optimizada: 
![WhatsApp Image 2023-05-28 at 13 31 43](https://github.com/rcaicedom/app-movil-miso/assets/111368259/4b219f9f-250a-4776-a2f7-bd41dca280b4)

* Ejecución con versión Optimizada: 
![WhatsApp Image 2023-05-28 at 13 32 14](https://github.com/rcaicedom/app-movil-miso/assets/111368259/6a1fff56-9272-46d3-9ace-df69ef5f572b)

### Ejecución 2
* Carácteristicas del dispositivo:

<img width="464" alt="Captura de pantalla 2023-05-28 a la(s) 1 33 08 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/98537266-2263-401d-8a52-0dacdc15d9a6">


* Ejecución con versión No Optimizada: 

<img width="1239" alt="Captura de pantalla 2023-05-28 a la(s) 1 33 45 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/44bf7606-7d83-44d3-a086-446e1034073c">

* Ejecución con versión Optimizada: 
<img width="1241" alt="Captura de pantalla 2023-05-28 a la(s) 1 34 35 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/4889aba6-2b96-4df5-a4b0-d86fb169d04c">

### Ejecución 3
* Carácteristicas del dispositivo:

<img width="277" alt="Captura de pantalla 2023-05-28 a la(s) 3 45 37 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/b5dc3310-b5b9-4f3e-bf7b-5aff3875cb27">

* Ejecución con versión No Optimizada: 
![image](https://github.com/rcaicedom/app-movil-miso/assets/111368259/b21329ac-7589-4690-9564-ae026f123d82)


* Ejecución con versión Optimizada: 
![image (1)](https://github.com/rcaicedom/app-movil-miso/assets/111368259/0834e829-df56-4407-aeb6-d2156138c355)


<h3>Interpretación:</h3>
Al realizar el perfilamiento de la app antes y después de optimizar, analizamos los resultados arrojados y encontramos que, tanto en consumo de memoria como consumo de CPU, no hubo una gran diferencia al igual que en los resultados del perfilamiento anterior. En cuanto a memoria, los picos de uso llegan a los mismos puntos al iniciar actividades, que es entre 168 MB y 200 MB valores muy cercanos a los mismos reportados en el ejercicio anterior, y los valles se encuentran entre 130 MB y 140MB sin embargo estos valores si son menores a los reportados en el ejercicio anterior siendo ahora nuestro máximo valle el mínimo del anterior. Al analizar el uso de CPU, encontramos que para algunas actividades el uso disminuye y para otras aumenta, de la siguiente manera:


Actividad | % CPU en App No Optimizada | % CPU en App Optimizada
-- | -- | --
AlbumesActivity | 9 - 14% | 16-18%
AlbumesDetalleActivity | 9% | 3-6%
ColeccionistasActivity | 2-3% | 2-8%
ColeccionistasDetalleActivity | 3 - 10% | 3-12%
ArtistasActivity | 6-7% | 1-7%
ArtistasDetalleActivity | 11-12% | 6-12%
AlbumCreateActivity | 9% | 6-7%
AsociarTrackActivity| 7-8% | 4-7%


Como se puede apreciar, en promedio no hubo una diferencia apreciable en el porcentaje de consumo de CPU entre todas las actividades. Este análisis corresponde a la ejecución numero 2, vemos que algunos valores se incrementaron en comparación con el ejercicio1. Las demás ejecuciones muestran un comportamiento muy similar, lo que nos lleva ver el comportamiento promedio del consumo de recursos de la app, que mejora en puntos muy leves e igualmente tiene aumentos en otros. Cabe resaltar que la ejecución número 3 se realizó en un emulador, ya que fue imposible para el equipo conseguir un tercer dispositivo Android. En esta ejecución se encontró un aumento en el consumo de CPU y una disminución en el uso de memoria. Según los resultados que encontramos no vemos que haya cambios bruscos o significativos del comportamiento de la app en sus versiones No Optimizada y Optimizada, el consumo de recursos se mantuvo similar entre uno y otro.


