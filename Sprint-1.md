## APK para instalación
[APK](https://github.com/jgutierrez9891/vinilosMobile/blob/main/app/release/app-release.apk)

## Historias de usuario implementadas

#### HU01: Consultar el catálogo de álbumes
Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan

Criterios de aceptación

1. Al seleccionar la opción "Álbumes" del menú principal, el usuario debe visualizar en la parte superior la palabra "Albumes" para indicar al usuario en que lugar de la aplicación se encuentra ubicado. Luego aparecerá un subtítulo seguido del listado de todos los álbumes que están disponibles.
2. Por cada álbum mostrado en el catalogo se deben visualizar el nombre del álbum y la portada del álbum.
3. El tamaño de las portadas de los álbumes debe estar ajustado a la pantalla para una mejor experiencia de usuario.
4. La lista debe estar ordenada por orden alfabético de acuerdo al nombre del álbum.
5. Para desplazarse por el catálogo de álbumes se debe hacer scroll down o scroll up.
6. En la ventana debe haber disponible un link o botón que permita al usuario coleccionista crear un nuevo álbum

#### HU03: Consultar el listado de artistas
Descripción

Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan

Criterios de aceptación

1. Al hacer clic en la opción "Artistas" del menú se debe presentar una vista con la lista de los artistas disponibles
2. La lista debe presentar el nombre del artista y una foto miniatura del mismo
3. La lista debe estar ordenada alfabéticamente por el nombre del artista
4. Se debe poder hacer scrolldown infinito sobre la lista

#### HU09: Inicio de la aplicación
Descripción

Como usuario quiero que al iniciar la aplicación se me pida seleccionar el rol con el cual quiero ingresar para poder interactuar con la app solamente con las opciones relacionadas con el rol

Criterios de aceptación

1. Al iniciar la aplicación se debe presentar una primera pantalla en la cual se debe poder seleccionar el rol bajo el cual se quiere interactuar con la app
2. Se debe poder seleccionar solamente un rol de las opciones disponibles
3. Después de seleccionar el rol, se debe poder hacer click en algún botón para iniciar la interacción con las opciones disponibles
4. Se debe habilitar un menú "hamburguesa" con las siguientes opciones:
* Artistas
* Álbumes
* Coleccionistas


## Retrospectiva
Enlace a retrospectiva en Miro [Ir a Enlace](https://miro.com/app/board/uXjVPJ9RhEo=/?share_link_id=664387135903)

## Estrategia de pruebas
Véase estrategia de pruebas Iteración # 1 [Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/j_gutierrezl_uniandes_edu_co/EdK2MtHmwT1IhPsfVMwLXQkBzfkrepwUh9TSS3p7r7TCeQ?e=Pypw5s)

## Inventario de pruebas
Inventario de pruebas realizadas [Ir a enlace](https://uniandes-my.sharepoint.com/:x:/g/personal/j_gutierrezl_uniandes_edu_co/EZwXY6HBzZlMntO4x_Tw9gkBIBTNVq8irO0Wpqx8eGGokQ?e=tuFGLr)

## Diseño arquitectónico
### Modelo de componentes
![ArquitecturaVinylsApp drawio](https://user-images.githubusercontent.com/98658179/198904438-726130c1-8c60-48ed-a1b4-4fe2677af3df.png)

### Modelo de paquetes
![Modelo de paquetes](https://user-images.githubusercontent.com/98657713/200150510-8fcd8be5-dc90-4fe9-ba89-ecca39d63d26.jpg)


### Modelo de clases Backend
![class-diagram](https://user-images.githubusercontent.com/99044401/198909850-d1c0ad4a-60a4-48dc-8d6a-6bede9a93a0e.jpeg)

### Modelo de clases App

### Clase Álbum
<img width="1045" alt="modelo_album" src="https://user-images.githubusercontent.com/98668548/200151573-72e82ba8-a069-46ff-ba87-1d9344910b5b.png">

### Clase Artista
<img width="764" alt="modelo_artist" src="https://user-images.githubusercontent.com/98668548/200151577-22b70ebf-d7fc-4442-95aa-5c1a87304182.png">


## Evidencia de reuniones
Semana 5
[Acta](https://uniandes.sharepoint.com/:w:/s/Daily/EVdIM-DozAFPpF8SnC6eDEABN8feYo-YEjbkb4JxjIaynw?e=uOWeaZ)

Semana 6
[Acta](https://github.com/jgutierrez9891/vinilosMobile/files/9944990/Acta.de.reunion.-.Semana.2.pdf)


## Reflexión estimación iteración 1
A continuación, se mencionan los puntos claves de la reflexión realizada a la estimación de la iteración 1:

* La estimación inicial realizada en la iteración consideró el conocimiento que teníamos al inicio del curso y que pudimos enriquecer con los primeros codelabs.
* El ejercicio de estimación se hizo considerando las opiniones de todos los miembros del equipo, quienes aportaron sus puntos de vista respecto de la cantidad de trabajo que tuviera que hacerse para completar las historias. Esta técnica favorece ampliamente una correcta estimación que, además de ser concertada, permite incluir diferentes aspectos que con una sola visión no se tendrían.
* Considerando que el lenguaje de programación es nuevo para todos los miembros del equipo, definimos puntos de historia que nos permitieran tener holgura en la implementación.
* Durante la construcción se encontró que el detalle de las historias de usuario fue adecuado y permitió entender claramente los requerimientos, además de resultar una herramienta clave para la estimación acertada de los puntos de historia.
* Encontramos que los puntos de historia que definimos reflejan la realidad del tamaño de las historias y en consecuencia, el esfuerzo requerido para implementarlas.
* Las actividades transversales/administrativas/documentales del proyecto fueron subestimadas, pues no se consideraron varios aspectos de la entrega y requirieron de esfuerzos adicionales para ser completados.
* Debido a la subestimación de las actividades transversales/administrativas/documentales del proyecto se acuerda realizar una lectura profunda al detalle de la entrega al inicio del sprint para evitar que esto suceda en las siguiente iteraciones.


## Gráfica de velocidad iteración 1
Para elaborar la gráfica de velocidad del equipo es esencial calcular la velocidad inicial, para lo cual se utilizó el artefacto de cálculo de velocidad inicial del equipo conocido del curso de "Procesos de desarrollo ágil".
Se decidió tomar como historia pivote/base la HU01. A continuación, se presentan los detalles del cálculo:
![image](https://user-images.githubusercontent.com/98658179/202880742-91524463-6e2e-4da7-81bb-23c6fcd91892.png)
![image](https://user-images.githubusercontent.com/98658179/202880761-4a642822-5783-4888-9397-96ee29be0047.png)

A continuación, se presenta el gráfico de velocidad del equipo para la iteración 1
![image](https://user-images.githubusercontent.com/98658179/202880627-7cbfb8dd-2846-4ec5-9639-252530b05ab6.png)
* Cómo se calculó y se puede apreciar en la tabla y de cálculo de velocidad y en la gráfica, la velocidad inicial fue de 22 puntos de historia.
* Durante la reunión de planeación del equipo se decidió comprometerse con 21 puntos de historia, quedando dentro del marco de velocidad inicial calculada.
* El compromiso del sprint se cumplió, por lo tanto, el trabajo realizado también fueron 21 puntos de historia.
