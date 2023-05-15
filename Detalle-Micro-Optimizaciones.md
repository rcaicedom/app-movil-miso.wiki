### Reporte microoptimizaciones

Para las microoptimizaciones en esta iteración utilizamos el Lint de AndroidStudio que nos dió el siguiente resultado: 
<img width="889" alt="Captura de pantalla 2023-05-13 a la(s) 11 16 53 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/8c849d26-47cc-4937-bf58-56231df08855">

No realizamos todas las correcciones que sugerían dado que algunas generan cambios que llevan a errores de compilación, se realizaron los siguientes tipo de microoptimizaciones enfocandonos en las señaladas en la pestaña performance: 
* OverDraw : 
Para este caso se obtuvieron las siguientes warning detectadas: 
<img width="1330" alt="Captura de pantalla 2023-05-13 a la(s) 11 28 25 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/d2eee5b0-4969-4c96-9dba-d38783241bc0">

Pasamos de 5 Warnings a 7, la razón de no completar todas es que al retirar la etiqueta del background que es la que marca el warning, la pantalla no se ve completa del color que se escogió para la aplicación, por tanto no la podemos aplicar
<img width="1290" alt="Captura de pantalla 2023-05-13 a la(s) 11 49 03 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/5b8a6535-d2c9-41c7-a7f7-b383c26a5d84">
* Unused Resources: 
<img width="1301" alt="Captura de pantalla 2023-05-13 a la(s) 11 52 03 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/495ff8ec-323e-4cce-be4e-fbae50fa5509">
 Para este caso intentamos remover todos los unused resources pero eran falsos positivos, ya que si estaba siendo usados generaban errores de compilación. 

Realizamos tambien un optimize imports al proyecto para eliminar los import no utilizados, podria ver la evidencia en el PR cerrado donde se incorporadon los cambios a develop sin embargo en el release tambien los encontrará. 

PR con Microoptimizaciones:[Link PR](https://github.com/rcaicedom/app-movil-miso/pull/24)

