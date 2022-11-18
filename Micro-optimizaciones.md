# Micro optimizaciones
A continuación, se listan las micro-optimizaciones realizadas en el proyecto VinilosMobile

| Archivo:linea                                      | Descripción                            | Commit asociado |
| -------------------------------------------------- | -------------------------------------- | --------------- |
|  vinylsappg21.ui.adapters.AlbumsAdapter.kt:20      | Uso de notifyDataSetChanged() actualiza todos los elementos cuando solo alguno de ellos cambie. Se hace ajuste para agregar la notificación por cada elemento y no sobre todo el dataset | 11d136f1835116b35aa3f9e5ecf1fec7f1b254f1 |

