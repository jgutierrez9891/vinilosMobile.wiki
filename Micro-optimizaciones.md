# Micro optimizaciones
A continuación, se listan las micro-optimizaciones realizadas en el proyecto VinilosMobile

| Archivo:linea                                      | Descripción                            | Commit asociado |
| -------------------------------------------------- | -------------------------------------- | --------------- |
|  vinylsappg21.ui.adapters.AlbumsAdapter.kt: 20      | Uso de notifyDataSetChanged() actualiza todos los elementos cuando solo alguno de ellos cambie. Se hace ajuste para agregar la notificación por cada elemento y no sobre todo el dataset | 11d136f1835116b35aa3f9e5ecf1fec7f1b254f1 |
|  res.values.colors.xml: 4| Color que no se usa en la aplicación. Se elimina |23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.dimens.xml: 7| Dimensión que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.dimens-land.xml: 2|Dimensión que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.dimens-w600dp: 2|Dimensión que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.dimens-w1240dp: 2|Dimensión que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-hdpi.ic_launcher.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-mdpi.ic_launcher.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-xhdpi.ic_launcher.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-xxhdpi.ic_launcher.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-xxxhdpi.ic_launcher.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-anydpi.ic_launcher.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-hdpi.ic_launcher_round.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-mdpi.ic_launcher_round.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-xhdpi.ic_launcher_round.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-xxhdpi.ic_launcher_round.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-xxxhdpi.ic_launcher_round.webp| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.mipmap-anydpi.ic_launcher_round.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.drawable.ic_launcher_background.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.drawable-v24.ic_launcher_foreground.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.drawable.ic_menu_camera.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.drawable.ic_menu_gallery.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.drawable.ic_menu_slideshow.xml| Imagen que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.strings.xml: 6| Cadena que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.strings.xml: 9| Cadena que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.strings.xml: 11| Cadena que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  vinylsappg21/network/NetworkServiceAdapter.kt: | Optimización constructor y creación de objetos en ciclo de consulta de datos al backend|2a332178ec9b7276dd76a67da96e9643f4e87449|
||||