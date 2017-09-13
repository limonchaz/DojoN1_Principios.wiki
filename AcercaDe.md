# Acerca del Estándar de Documentación #

El estándar de documentación es parte del trabajo realizado por el comité de arquitectura, donde se realizó el trabajo de evaluación de las herramientas y procesos pertinentes, dando como resultado, el presente estándar.

Si consideras que tienes alguna aportación que realizar a este trabajo deberás participar en el comité presentando tu propuesta para ser evaluada y realizar los ajustes o modificaciones necesarios al presente estándar. Puedes enviar tus propuestas al canal de [slack](https://dsindigo-it.slack.com/messages/C5X1HH76V)

* Versión: 2.0 [Documentación ágil, que aporta valor funcional]
* Última modificación: 13/09/2017
* Dar: [Proceso de mejora](https://drive.google.com/open?id=0B-x-iOi6Q55sR1FCZHJKZzI3NTlTam5VY3V3bUs1OFVmVi1V)
* Referencias: [Bitbucket documentation](https://confluence.atlassian.com/display/BITBUCKET/Use+a+wiki) has more information about how using a wiki in [tuto-wiki](https://bitbucket.org/tutorials/markdowndemo). 

## Características de la Wiki

1- La wiki está conformada por secciones obligatorias y secciones opcionales, que se pueden identificar con los siguientes iconos relacionados:

* ![requeried-32x32.png](https://bitbucket.org/repo/p49EnKq/images/3630280619-requeried-32x32.png) **Sección obligatoria**
* ![optional-32x32.png](https://bitbucket.org/repo/p49EnKq/images/1654896195-optional-32x32.png) **Sección opcional**

2- Los roles de los participantes de los proyectos en Indigo (Team Leader, Product Owner, Project Manager y Equipo de Desarrollo), están representados por la imagen correspondiente.

En esta wiki, cada sección existente, es responsabilidad del rol con el que se esté relacionando 
la sección.

* ![Team.jpg](https://bitbucket.org/repo/p49EnKq/images/1705497919-Team.jpg) **Miembros del equipo de desarrollo** 
* ![TL.jpg](https://bitbucket.org/repo/p49EnKq/images/3614276490-TL.jpg) **Líder técnico**
* ![PM.jpg](https://bitbucket.org/repo/p49EnKq/images/2476828793-PM.jpg) **Gerente de producto**
* ![PO.jpg](https://bitbucket.org/repo/p49EnKq/images/2325114922-PO.jpg) **Dueño del producto**

## Fundamentos de esta documentación ##

1. Se utiliza como base el estándar [IEEE 830](https://bitbucket.org/indigomx/documentacion/downloads/ieee830.pdf), sobre el cual se evaluaron las secciones que aportan valor en el desarrollo de aplicaciones en Indigo. La premisa de la estructura en este estándar es: **Desarrollar las secciones marcadas como obligatorias porque aportan valor e implementar las secciones opcionales, solo si se consideran útiles en el contexto de cada proyecto**. 
2. Se determinó mediante el comité, el rol que es responsable de mantener la información: actualizada y correcta para el resto del equipo (se indica mediante el ícono del lado izquierdo en casa sección).
3. Se proporciona como referencia el documento [Prácticas recomendadas](https://bitbucket.org/indigomx/documentacion/downloads/IEEE%20Recommended%20Practice%20For%20Software%20Requirements%20Specifications!.pdf) para tener una definición clara y precisa de cada sección (consúltalo si existen dudas).


## ¿Cómo funciona esta wiki? ##

1. Clona esta wiki en tu repositorio empleando git.
```
#!git

Opción 1
1. Clonar la wiki del repositorio plantilla: git clone https://<user>@bitbucket.org/indigomx/documentacion.git/wiki
2. Cambiar la URL de la plantilla a tu repositorio : git remote set-url origin <url-repositorioTuWikiProyecto>
3. Subir los cambios obtenidos de la plantilla a tu wiki: git push origin master


Opción 2
1. Clonar la wiki del repositorio plantilla: git clone https://<user>@bitbucket.org/indigomx/documentacion.git/wiki
2. Clonar la wiki de tu propia wiki (que actualmente no tiene nada) git clone https://<user>@bitbucket.org/indigomx/<tuProyecto>.git/wiki
3. Copiar manualmente las páginas (archivos “.md") de la wiki plantilla a la carpeta donde colgaste tu wiki (copy/paste)
4. Subir cambios a tu wiki: git push origin master 
```
2. Cada rol deberá atender las secciones obligatorias que le corresponden.
3. El resto del equipo puede contribuir a cualquier sección en coordinación con el responsable asignado.
4. La documentación deberá estar actualizada
5. Usa la nomenclatura de nombrado de páginas si decides crear una nueva
6. Emplea siempre rutas relativas cuando hagas referencia a páginas internas en la wiki (e.g. "./NombreDeLaPagina")


## Nomenclatura de nombrado de páginas ##

Para crear una página de emplea el nombre como ID en la wiki, es por ello que se deberán seguir los siguientes lineamientos al nombrar una nueva página.

1. La primer letra del nombre debe ser mayúscula
2. Los nombres de las páginas no deberán contener caracteres especiales
3. Los nombres de las páginas deberán emplear la notación de camello (e.g. sasasSsssAaaa).
4. Los nombre de las páginas deberán reemplazar los espacios en blanco por guión bajo y reservar el uso de estos para indicar cuando una página corresponde a una sub sección de otra
5. El nombre de una subsección puede ser abreviado en el nombre: Especificación de requerimientos de Software-> ERS.
6. Indica el el nombre de la página tantas subsecciones como existan: ERS_RE_Introduccion


```
#!Ejemplo: no borrar el contenido

Pagina: NuevaPagina
ERS_Introduccion -> Corresponde a una subsección del ERS llamada Introduccion (sin caracteres especiales) 
ERS_InterfaceDeUsuario -> Corresponde a una subsección del ERS llamada InterfaceDeUsuario (sin caracteres especiales, usando guión bajo en lugar de espacio en blanco y notación de camello). 
```

## [Glosario Índigo](./Glosario)

## [Índice de páginas](./browse/)