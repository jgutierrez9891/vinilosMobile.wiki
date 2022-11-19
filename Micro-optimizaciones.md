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
|  vinylsappg21/network/NetworkServiceAdapter.kt: | Optimización constructor y creación de objetos en ciclo de consulta de datos al backend|2a332178ec9b7276dd76a67da96e9643f4e87449|
|  activity_artist_detail.xml: 64| LinearLayout debe utilizar 'android:layout_height="wrap_content"'| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  res.values.colors.xml: 4| recurso 'R.color.purple_500' no está siendo utilizado, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  res.values.strings.xml: 6| recurso R.string.button_iniciar no está en uso, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  res.values.strings.xml: 8| recurso R.string.navigation_drawer_close no está en uso, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  res.values.strings.xml: 9| recurso R.string.nav_header_subtitle no está en uso, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  res.values.strings.xml: 19| recurso R.string.details_artist_desc no está en uso, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  network/NetworkServiceAdapter.kt:3 | import de librería VolleyBroker.Companion.getRequest no usada, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  network/NetworkServiceAdapter.kt:15 | import de librería org.json.JSONException no usada, se elimina| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  network/NetworkServiceAdapter.kt:40 | inicialización de variable dentro del cada iteración, se extrae del ciclo| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  network/NetworkServiceAdapter.kt:58 | inicialización de variable dentro del cada iteración, se extrae del ciclo| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  network/NetworkServiceAdapter.kt:79 | inicialización de variable dentro del cada iteración, se extrae del ciclo| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  ArtistDetailActivityDetail.kt: 41 | Creación de variable innecesaria, se guarda valor directamente en atributo de texto utilizado| 6ec5fe666a2ab973e51c259ba4424d36c8ac601b|
|  res/layout/activity_artist_detail.xml: 24 | Se elimina atributo de texto que no se utiliza |  6ec5fe666a2ab973e51c259ba4424d36c8ac601b |
|  res/layout/activity_artist_detail.xml: 53 | Se agrega atributo 'android:contentDescription' requerido para ImageView |  6ec5fe666a2ab973e51c259ba4424d36c8ac601b |
|  res/layout/activity_artist_detail.xml: 64 | Se cambia atributo 'match_parent' por 'wrap_content' para LinearLayout |  6ec5fe666a2ab973e51c259ba4424d36c8ac601b |
|  res/layout/activity_artist_detail.xml: 93 | Se cambiar texto estático dentro del layout por variable en recurso de Strings |  6ec5fe666a2ab973e51c259ba4424d36c8ac601b |

||||