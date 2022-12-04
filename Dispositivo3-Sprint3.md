# Perfilamiento

**Modelo:** Xiaomi Mi 8 Lite

**Version del sistema operativo:** Android: 10 (Q)

**Memoria RAM:** 6GB

**Disco Duro:** 128GB

**CPU:** Octa-core Max 2.2GHz

## Pruebas de perfilamiento antes de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877464-bedae6a4-5cd9-42fc-9a21-b0fc1e990c32.png">

**CPU:** En esta imagen se aprecia el uso de la CPU, principalmente el incremento en tres puntos importantes: al iniciar la aplicación, al seleccionar  el tipo de usuario invitado y al seleccionar un álbum

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877499-c2b2ffc7-67f5-431d-b112-e96127580e8d.png">

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo al cargar el listado de álbumes, llegando a un valor máximo de 104,3MB, para luego disminuir un poco al cambiar a la vista del detalle del album:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877879-844194b0-db9e-404a-9c40-8eb777452929.png">

**Energía:** En el uso de energía los valores de consumo más altos se da presentan en tres momentos principalmente: cuando se inicia la aplicación, al abrir la actividad del listado de álbumes y luego al ver el detalle de un álbum. Este consumo de energía se da principalmente por la renderización de la vista en la pantalla para mostrar las imagenes.

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877520-9c03205d-c210-46a4-bdb9-4f6dcdc261c8.png">

**Red:** Respecto al uso de la red se observa un flujo de datos que corresponde a la petición para consultar los albumes disponibles.

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877958-798eb9b0-cd3d-4594-8757-40b882e2d3bb.png">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877629-cc8cddc5-8d9b-4012-bc2c-7c7491259620.png">

### - Ingresar al listado de artistas y ver el detalle de un artista

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202877996-204726c5-9e57-4338-9674-a9464cfaf207.png">

**CPU:** El consumo de procesamiento se observa con un mayor impacto al momento de cargar el listado de albumes, llegando al 19% de la capacidad total del dispositivo, con 37 hilos en ejecución:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202878220-a47f30b6-d748-47df-82aa-b5afe4a86791.png">

**Memoria:** Respecto al uso de memoria se alcanza un valor pico de 109.6MB, ya que en este punto ya la aplicación ha almacenado la información obtenido tanto de álbumes como de artistas.

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202878041-6be0ccf9-8cba-423b-9ffa-1d0d3b548e4d.png">

**Energia:** El consumo de energía se incrementa cuando se selección la opción del listado de artistas del menú y cuando se accede al detalle de uno de estos, sin embargo es valor es ligeramente menor al obtenido cuando se carga la vista de albumes, tal vez por la menor cantidad de elementos e imagenes que debe renderizar en la pantalla:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202878065-77455104-8749-40ab-94c5-96f8b134d13f.png">

**Red:** El tráfico de datos se observa como genera un pico al realizar la petición a la API de retornar los artistas, aunque la cantidad de datos transmitidos y recibidos es menor a la de la petición enviada al API de álbumes:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202878093-de0b2da2-bb0d-40e2-a9fa-a3a0688c85de.png">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202878104-e376a511-5531-449f-b209-0d55255afb77.png">
