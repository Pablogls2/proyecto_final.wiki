# Análisis de la solución						
En esta fase estarán comprendidas las tareas que un software va realizar y en las condiciones en las que va actuar. Para ello nos centraremos en QUÉ va a realizar la aplicación y determinar sus restricciones. Los requisitos de la aplicación serán los siguientes:

### Requisitos funcionales
Los requisitos funciones definen una función del sistema o sus componentes. Cada función se comporta como un conjunto de entradas, comportamientos y salidas. Dichos requisitos pueden ser cálculos, detalles, técnicos, manipulación de datos, etc. 
Los requisitos del sistema móvil son los siguientes:
* RF1. Ver datos del club, geolocalización y galería fotográfica.
* RF2. Ver estado de las pistas en tiempo real.
* RF3. Tendrá una lista de contactos, se podrá seleccionar uno para iniciar el proceso de quedar para jugar.
* RF4. Habrá un calendario de las reservas y partidos del usuario.
* RF5. Tendrá una línea de tiempo donde se verá el historial de encuentros, los usuarios con los que ha jugado el usuario, los resultados y fotografías del partido.
* RF6. Al subir una foto se podrá usar la cámara o seleccionarlas del almacenamiento interno.
* RF7.Habrá una zona de perfil donde el usuario podrá cambiar su descripción, su nombre de usuario (si no está ocupado) y su fotografía de perfil.Además, podrá generar su QR personal y único para compartir con los demás usuarios.
* RF8. Tendrá un buscador que permitirá buscar por usuarios.
* RF9. Se podrá tener una conversación privada con distintos usuarios.
* RF10. Para agregar a un usuario o seguirlo, se podrá buscar su nombre de usuario o simplemente escanear el QR que puede mandar o mostrar por su 
pantalla.
* RF11. El sistema de creación de cuentas e identificación, será propio y además debe implementar los sistemas de autorización de Google y Twitter.
* RF12. A la hora de reservar se seleccionará la instalación, los extras y realizar el pago electrónico.
* RF13. Para entrar a la instalación se presentará el QR de ficha de usuario. Quedando memorizado la entrada y salida.
* RF14. Se podrá recibir notificaciones en todo momento.
* RF15. Poder restablecer la contraseña del usuario.

Los requisitos del sistema del administrado son:
* RF15. Se podrá gestionar las instalaciones.
* RF16. Se permitirá poner un precio fijado por tramos horarios.
* RF17. Se podrá gestionar los extras por pistas.
* RF18. Gestión las reservas.
* RF19. Se podrá listar y gestionar los usuarios.
* RF20. Se podrán crear informes de contabilidad o información económica por pistas. 

### Requisitos no funcionales 

Los requisitos no funcionales representan restricciones o condiciones que el cliente impone a la aplicación, como el tiempo de entrega del programa, el lenguaje… Los requisitos son los siguientes:
* RNF1. Todos los datos se almacenarán remotamente en un servidor.
* RNF2. La autorización se hará utilizando el sistema de Firebase.
* RNF3. Las aplicaciones móviles deben ser multiplataforma y funcionar en Android o iOS, utilizando Kotlin Native.
* RNF4. Los datos se almacenarán en la base de datos PostgreSQL.
* RNF5. El acceso al almacenamiento se hará a través de una API REST desarrollada en SpringBoot y securizada con JWT.
	
### Requisitos de información 
Los requisitos de información representan entidades e información con las que va a trabajar nuestra aplicación TenisClubDroid.
* RI1.Club. Representa al club y tiene los  datos del club como el nombre, la ubicación y álbum de fotos.
* RI2.Usuario. Representa a la persona que va a interactuar con la aplicación y tiene datos del usuario como el nickName, contraseña, fotografía, correo electrónico y código QR.
* RI3.Partido. Representa los objetos de los partidos que los usuarios van a jugar y guardan información como nickname y correo de ambos contrincantes, el resultado y fotografías del partido.
* RI4.Pistas. Representan las pistas del club y tienen datos como  los extras que se pueden elegir ( luz, sistema de limpieza, tipo de suelo) , estado ( disponible o no disponible) y precio.


# Análisis de escenarios
## Casos de uso
En este apartado veremos los casos de uso del sistema, los cuales describirán una acción o actividad, dichos casos de uso son extraídos de los requisitos funcionales de nuestro sistema.

**Actores del sistema**

Los actores del sistema son todas las entidades externas al sistema e interactúa con el demandando tareas. Incluye a usuarios físicos y no físicos externos al sistema. Los actores de la aplicación son:

![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Usuario%20Android.png)    
Usuario Android. Se trata de un usuario normal con una cuenta registrada que interacciona con la aplicación 			 
Android para reservar pistas, quedar con contactos, etc.

![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Usuario%20sin%20registrar.png)

Usuario no registrado. Este tipo de usuario no podrá acceder a la aplicación Android hasta que no formalice una cuenta, tras ello se convertirá en un usuario Android.


![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Usuario%20Admin.png)

Administrador. Este es un usuario especial que interactuará con la aplicación de administración para gestionar el sistema principal.

### Diagramas de casos de uso
El diagrama de casos de uso representa la forma en como un Cliente (Actor) opera con el sistema en desarrollo, además de la forma, tipo y orden en como los elementos interactúan (operaciones o casos de uso). 
El diagrama de casos de uso describe actividades que deberán realizar los actores para realizar una tarea.




**Principales subsistemas funcionales**
 
![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Subsistema1.png)

![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Subsistema2.png)

![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Subsistema3.png)



**Login**

Este subsistema va a estar presente tanto en el usuario Android como en el administrador, pues ambos tendrán que entrar a su aplicación dando sus datos, lo represento como un subsistema para que no se repita en cada uno de los diagramas.
![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Login.png)

**Datos del club**

En este subsistema el usuario Android va a poder ver todos los datos del club, así como su localización para poder ir cómodamente con google maps y ver la galería de fotos del club.
 
![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Datos%20del%20club.png)

**Gestión del perfil**

En este apartado el usuario Android podrá cambiar su descripción, su nombre de usuario, su fotografía de perfil y generar su código QR.
 
![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Gestion%20perfil.png)














**Uso de la app**

En este subsistema es donde el usuario va a poder consumir lo más importante de la aplicación y va a reservar pistas, buscar nuevos usuarios con los que quedar etc.
 ![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Uso%20de%20la%20app.png)













**Gestión de instalaciones**

En este subsistema el administrador podrá gestionar el estado de las instalaciones ya que pueden no estar disponibles por reformas o mejoras, también va a gestionar el precio fijado por tramos horarios de cada pista y el precio de sus extras como la luz, sistema de limpieza… Y para finalizar ver informes de contabilidad o información económica por cada pista.

![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Gestion%20de%20instalaciones.png)
 
**Gestionar usuarios**

En este subsistema el administrador podrá ver cómodamente todos los usuarios registrados y gestionarlos.

![](https://github.com/Pablogls2/proyecto_final/blob/main/Graficos/Gestionar%20usuarios.png)
 

