# ![PO.jpg](https://bitbucket.org/repo/p49EnKq/images/3733870869-PO.jpg) ![requeried-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2088921695-requeried-32x32.png) **3 Requisitos específicos** #

Esta sección contiene los requisitos a un nivel de detalle suficiente como para permitir a los diseñadores 
diseñar un sistema que satisfaga estos requisitos, y que permita al equipo de pruebas planificar
y realizar las pruebas que demuestren si el sistema satisface, o no, los requisitos. 

Todo requisito aquí específicado describirá comportamientos externos del sistema, 
perceptibles por parte de los usuarios, operadores  y  otros  sistemas.  
Esta  es  la sección mas larga e importante de la ERS.

Los requisitos deberán poseer las siguientes características:

* **Corrección**: La ERS es correcta si y sólo si todo requisito que figura aquí, una corrección al ERS implica que el
sistema implementado será el deseado.
* **Sin ambigüedades**: Cada requisito tiene una sola interpretación (emplear gráficos o notaciones formales y glosario para aclarar).
* **Completos**: Todos los requisitos relevantes son incluidos en la ERS
* **Consistentes**: Los requisitos no puede ser contradictorios, de lo contrario no pueden ser implementados.
* **Clasificados**: Se clasificarán por el criterio conveniente, importancia, estabilidad, opcionales, esenciales, etc.
* **Verificables**: La ERS es verificable si y solo si todos sus requisitos son verificables.
* **Modificables**: La ERS es modificable si y solo si se encuentra estructurada de forma que los cambios a los requisitos se pueden realizar de forma fácil, completa y consistente.
* **Trazables**: La ERS es trazable si se conoce el origen cada requisito y se facilita la referencia de cada requisito a los componentes del diseño y de la implementación.


## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.1 Interfaces Externas**]()
```
#!Reemplazar por el contenido
Se describirán los requisitos que afecten a la interfaz de usuario,
interfaz con otros sistemas (hardware y software) e interfaces de comunicaciones

Esta sección se pude omitir solo cuando no existen interfaces externas, en caso contrario es obligatoria.
```

## ![requeried-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2088921695-requeried-32x32.png)[**3.2 Requerimientos Funcionales**](https://bitbucket.org/PaolaS/documentacion/wiki/ERS:%20Requerimientos%20Funcionales)

## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.3 Requisitos de rendimiento**]()
```
#!Reemplazar por el contenido

Se detallarán los requisitos relacionados con la carga que se espera tenga que  soportar  el  sistema.  
Por  ejemplo, el número de terminales, el número esperado de usuarios simultáneamente conectados,
número de transacciones por segundo que deberá soportar el sistema, etc.

También si es necesario, se especificarán los requisitos de datos, es decir, aquellos requisitos que afecten
a la información que se guardará en la base de  datos.  

Por  ejemplo,  la  frecuencia  de  uso,  las  capacidades  de  acceso  y la cantidad de registros que se 
espera almacenar (decenas, cientos, miles o millones).

Esta sección se puede omitir si no existen requisitos de rendimiento, en caso contrario es obligatoria.
```
## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.4 Requerimientos lógicos en base de datos**]()
```
#!Reemplazar por el contenido

Esta sección es opcional (un criterio para usarla puede ser la complejidad o especialización del requerimiento).
```

## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.5 Restricciones de diseño**]()

```
#!Reemplazar por el contenido

Esta sección puede omitirse si no existen restricciones de diseño en caso contrario es obligatoria.
```

## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.6 Cumplimiento de normas**]()

```
#!Reemplazar por el contenido

Todo aquello que restrinja las decisiones relativas al diseño de la aplicación: 
* Restricciones de otros estándares
* Limitaciones del hardware, etc
```

## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.7 Atributos del sistema**]()
```
#!Reemplazar por el contenido

Esta sección es opcional

Se detallarán los atributos de calidad (las \ilities") del sistema: 
* Fiabilidad
* Disponibilidad
* Mantenibilidad
* Portabilidad
* Seguridad. 

Deberá especificarse que tipos de usuario están autorizados, o no, a realizar ciertas tareas, 
y como se implementarán los mecanismos de seguridad (por ejemplo, por medio de un login y password).
```

## ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/2872343201-optional-32x32.png)[**3.8 Otros requisitos**]()

```
#!Reemplazar por el contenido

Cualquier otro requisito que no encaje en otra sección, en caso de no existir, deberá eliminarse.
```