## APK para instalación
[APK](https://github.com/jgutierrez9891/vinilosMobile/blob/main/app/release/app-release.apk)

## Historias de usuario implementadas

### HU06: Consultar Informacion detallada de coleccionista
#### Descripción
Como usuario visitante quiero ver el detalle de un coleccionista para ampliar la información sobre él

#### Criterios de aceptación
1. Al hacer clic en el nombre del coleccionista en la lista de coleccionistas se debe presentar una nueva pantalla con la información detallada del coleccionista
2. En la ventana de información detallada del coleccionista debe existir un botón/enlace u otro control que permita regresar a la lista de coleccionista
3. En la ventana de información detallada del coleccionista se deben presentar los siguientes campos:
* Nombre
* Correo electronico
* Telefono
* Lista de albunes del mismo

### HU07: Crear un album
#### Descripción
Como coleccionista quiero agregar un álbum al listado

#### Criterios de aceptación
1. Al seleccionar la opción "Agregar Nuevo Álbum" del menú Albumes, el usuario debe visualizar en la parte superior la palabra "Nuevo Album" para indicar al usuario en que lugar de la aplicación se encuentra ubicado.
2. Debe existir un campo obligatorio de tipo texto para el nombre del Album
3. Debe existir un campo obligatorio de tipo texto para el link de la imagen del album
4. Debe existir un campo obligatorio de tipo fecha para la fecha de lanzamiento del album
5. Debe existir un campo obligatorio de tipo texto para la descripción del album
6. Debe existir un campo obligatorio de tipo dropdown para el genero del Album con las siguientes opciones: Classical, Salsa, Rock y Folk
7. Debe existir un campo obligatorio de tipo dropdown para el sello disquero del Album con las siguientes opciones: Sony Music, EMI, Discos Fuentes, Elektra y Fania Records
8. Debe existir un botón para agregar tracks al album
9. Debe existir un boton para guardar el album y sus tracks

### HU08: Crear un Track
#### Descripción
Como coleccionista quiero agregar tracks a un album para actualizar el catalogo

#### Criterios de aceptación
1. Al seleccionar la opción "Agregar Nuevo Track" del menú "Nuevo Album", el usuario debe visualizar en la parte superior la palabra "Nuevo Track" para indicar al usuario en que lugar de la aplicación se encuentra ubicado.
2. Debe existir un campo obligatorio de tipo texto para el nombre del Track
3. Debe existir un campo obligatorio de tipo numerico para la duracion del Track
4. Debe existir un botón para guardar el Track


## Retrospectiva
Enlace a retrospectiva en Miro [Ir a Enlace](https://miro.com/app/board/uXjVP_K213M=/)

## Estrategia de pruebas
Véase estrategia de pruebas Iteración # 3

[EstrategiaDePruebas_Iteracion3.pdf](https://uniandes.sharepoint.com/:b:/s/Daily/EWraRUF7xNNBm_mmZ9UK6dQBbHmfu6gaoy-IBF7Mt-dctA?e=oDcysy)

## Inventario de pruebas
Inventario de pruebas realizadas [Ir a enlace](https://uniandes.sharepoint.com/:x:/s/Daily/EcTJ-dd69kxOrI16PeQsVBYB-uOWfq-ifnAMOReTpeMtVA?e=woMiJe)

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

### Clase Collecionista
<img width="764" alt="modelo_collector" src="https://user-images.githubusercontent.com/98657713/202877343-bf3de366-82ca-4b4c-a6c7-10ca22803432.jpg">
