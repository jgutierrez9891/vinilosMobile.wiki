# Buenas prácticas en consumo de memoria y evitar ANRs en la aplicación
A continuación, se listan las buenas prácticas en consumo de memoria y evitar ANRs en la aplicación implementadas en el proyecto VinilosMobile

| Archivo:linea                                      | Descripción                            | Commit asociado |
| -------------------------------------------------- | -------------------------------------- | --------------- |
|  vinylsappg21.ui.adapters.AlbumsAdapter.kt: 20      | Uso de notifyDataSetChanged() actualiza todos los elementos cuando solo alguno de ellos cambie. Se hace ajuste para agregar la notificación por cada elemento y no sobre todo el dataset | 11d136f1835116b35aa3f9e5ecf1fec7f1b254f1 |
|  res.values.colors.xml: 4| Color que no se usa en la aplicación. Se elimina |23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.dimens.xml: 7| Dimensión que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|
|  res.values.dimens-land.xml: 2|Dimensión que no se usa en la aplicación. Se elimina|23f24a60902635e1de0dff27187ed96feb16c8bb|