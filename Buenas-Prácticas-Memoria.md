# Buenas prácticas en consumo de memoria y evitar ANRs en la aplicación
A continuación, se listan las buenas prácticas en consumo de memoria y evitar ANRs en la aplicación implementadas en el proyecto VinilosMobile

| Archivo:linea                                      | Descripción                            | Commit asociado |
| -------------------------------------------------- | -------------------------------------- | --------------- |
|  vinylsappg21.network.NetworkServiceAdapter.kt:20 | Configuración de función getAlbums para corutina | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4 |
|  vinylsappg21.network.NetworkServiceAdapter.kt:47 | Configuración de función getAlbums para corutina | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4 |
|  vinylsappg21.network.NetworkServiceAdapter.kt:50 | Configuración de función getAlbums para corutina | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4 |
| vinylsappg21.repositories.AlbumsRepository.kt:9 | Configuración de función refreshData del repositorio de álbumes para corutina | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4 |
| vinylsappg21.viewmodels.AlbumViewModel.kt:36 | Cambio en la invocación de función refreshData desde el viewModel de álbumes para corutina | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4  |
| vinylsappg21.ui.adapters.BindingAdapters.kt:19 | Manejo de caché de imágenes con librería Picasso. Adicionalmente, se indica el archivo de imagen a mostrar cuando no se logra recuperar la imagen | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4  |
| vinylsappg21.ui.albums.AlbumDetailActivity.kt:31 | Se cambia mecanismo de parser de fecha de publicación del álbum para que no se creen objetos innecesarios  | 787ad30ba53cf8d01d7dc8f1c29e96e1ae6457e4 |
|  | | |
|  | | |
|  | | |