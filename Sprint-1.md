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

### Calse Collecionista
<img width="764" alt="modelo_collector" src="https://user-images.githubusercontent.com/98657713/202877343-bf3de366-82ca-4b4c-a6c7-10ca22803432.jpg">



## Evidencia de reuniones
Semana 1
[Acta](https://uniandes.sharepoint.com/:w:/s/Daily/EVdIM-DozAFPpF8SnC6eDEABN8feYo-YEjbkb4JxjIaynw?e=uOWeaZ)

Semana 2
[Acta](https://github.com/jgutierrez9891/vinilosMobile/files/9944990/Acta.de.reunion.-.Semana.2.pdf)


