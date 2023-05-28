### Linter Android
* Antes:
<img width="693" alt="Captura de pantalla 2023-05-27 a la(s) 11 04 40 a m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/b7214c9d-b4dd-4602-907c-2eb7ed4ca4ff">

* Después: 
Sin warnings de Accesibilidad
<img width="715" alt="Captura de pantalla 2023-05-27 a la(s) 12 48 45 p m" src="https://github.com/rcaicedom/app-movil-miso/assets/111368259/15371d98-7d42-4e2d-aa3f-d2f8d19e32f7">

### Reporte AccesibilityScanner
El el siguiente reporte encontrará tanto el reporte de primera vez, como el reporte por segunda vez luego de hacer correcciones dado el primer reporte:

Encontramos que inicialmente la app en todas las pantallas tenia bastantes problemas de accesibilidad, luego al ejecutar cambios dados por el reporte encontramos que la mayoria de pantallas ya no tienen sugerencias y los problemas reportados son muchos menos.

[Reporte AccesibilityScanner-3.pdf](https://github.com/rcaicedom/app-movil-miso/files/11585961/Reporte.AccesibilityScanner-3.pdf)

Los principales problemas de accesibilidad que se encontraron estaban relacionados con el contraste de colores de algunos botones, restricciones para que algunos textos se pudieran ampliar, el tamaño de algunos textos, entre otros. La mayoría de estos problemas fueron resueltos, sin embargo, algunos no se pudieron corregir porque el hacerlo afectaba con el flujo de la app, por lo que se decidió no corregirlos.