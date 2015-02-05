#Funciones
##Sobre
####Descripción
**CCTW_GM** cuenta con una serie de funciones básicas almacenadas en librerías dentro del directorio `sistema/lib/` disponibles en todo momento para nuestros módulos. De igual modo que el resto del sistemas dichas librerías son módulos editables para adaptarlas a nutras necesidades.
####Uso
 Las funciones pueden ser utilizadas con tan solo realizar una breve llamada de la siguiente manera:
`librería::función(condiciones)`  
De esta manera si queremos llamar a la función **Limpiar** debemos escribir la librería donde se encuentra "**basic_func**" seguido de "**::**" y finalizado con el nombre de la función y sus condiciones, ejemplo:  
`basic_func::limpiar('string')`
##Creacion
####Librerías
Para crear una librería de funciones es tan fácil como crear un documento dentro del directorio `sistema/lib/` que termine con la extensión ".lib.php", dentro del documento es necesario que se cree una clase con el mismo nombre del documento si queremos que las funciones sean llamadas de manera automática sin utilizar engorrosos includes, ejemplo:  
**Documento:**   
`MiLibreria.lib.php`  
**Dentro del documento:**  
`Class mylibreria{funciones}`
####funciones
Para crear una función solo hay que definirla de con la etiqueta de php **function** seguida del nombre de la función sin espacios y sus condiciones entre paréntesis.  
* Se recomienda ampliamente seguir un modelo de objetos al crear las funciones mas no es necesario.  
* Se recomienda ampliamente evitar definir funciones dentro de las librerías con el mismo nombre de la clase o con el nombre de __construct.