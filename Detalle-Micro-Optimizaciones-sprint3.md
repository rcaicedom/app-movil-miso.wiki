Para las microoptimizaciones en esta iteración utilizamos el Lint de AndroidStudio que nos dió el siguiente resultado:
![image](https://github.com/rcaicedom/app-movil-miso/assets/111318643/23acd60b-3f5d-42bf-b72a-a2d5e256a53c)

No realizamos todas las correcciones que sugerían dado que algunas generan cambios que llevan a errores de compilación, se realizaron los siguientes tipo de microoptimizaciones enfocandonos en las señaladas en la pestaña performance:

![image](https://github.com/rcaicedom/app-movil-miso/assets/111318643/0e696418-947b-4c90-9785-92447eeb5abb)


Se tienen 8 warnings similares, la razón de no completar todas es que al retirar la etiqueta del background que es la que marca el warning, la pantalla no se ve completa del color que se escogió para la aplicación, por tanto no la podemos aplicar:

- UNUSED RESOURCES

![image](https://github.com/rcaicedom/app-movil-miso/assets/111318643/13943732-ed15-4f5c-8ba4-9afa4ec9a629)

Para este caso intentamos remover todos los unused resources pero eran falsos positivos, ya que si estaba siendo usados generaban errores de compilación.
Realizamos tambien un optimize imports al proyecto para eliminar los import no utilizados, podria ver la evidencia en el PR cerrado donde se incorporadon los cambios a develop sin embargo en el release tambien los encontrará.

PR con Microoptimizaciones:[Link PR](https://github.com/rcaicedom/app-movil-miso/pull/33)