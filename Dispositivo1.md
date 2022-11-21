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

## Pruebas de perfilamiento después de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

![image](https://user-images.githubusercontent.com/98657713/202934183-d9720dc1-0413-422a-a650-b64e14f706af.png)

**CPU:** En esta imagen se aprecia el uso de la CPU, alcanzando un valor pico de 13% de la aplicación cuando se ingresa a la lista de álbumes puesto que se tiene que renderizar el listado de albumes y sus imagenes. Este valor se aprecia ligeramente menor al obtenido antes de las optimizaciones: 

![image](https://user-images.githubusercontent.com/98657713/202934280-b94a8148-25c2-4354-be8a-f866c5b66644.png)

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo respecto a la versión sin micro-optimizaciones, alcanzando un valor de 109.8MB:

![image](https://user-images.githubusercontent.com/98657713/202934309-008743fe-1d8b-475d-91a9-a0264b023a77.png)

**Energía:** En el uso de energía se mantiene el consumo más alto durante los cambios de actividad/fragmento al renderizar las imagenes, detacando ligeramente el del listado de álbumes y teniendo una estrecha relación con el procesamiento de la CPU:

![image](https://user-images.githubusercontent.com/98657713/202934405-01b2f7dd-d0ac-4e4a-bd28-5b6ca872f793.png)

**Red:** El tráfico de datos se observa no manifiesta un cambio significativo, dado que se sigue generando un flujo de datos al llamar a la API de albumes para retornar el listado:

![image](https://user-images.githubusercontent.com/98657713/202934754-86c50bf9-3f31-4865-bb01-7c2ec7336e61.png)

### - Ingresar al listado de artistas y ver el detalle de un artista

![image](https://user-images.githubusercontent.com/98657713/202934797-2dc041ea-f2ac-4b7c-ade8-a3c3b0750574.png)

**CPU:** En esta imagen se aprecia el uso de la CPU al seleccionar la opción de artistas del menú alcanzando un 16% de uso de la aplicación de los recursos de procesamiento con 63 hilos en ejecución y un 15% con 63 hilos cuando se selecciona un artista para ver su detalle:

![image](https://user-images.githubusercontent.com/98657713/202934826-627a49f8-2006-4b29-b5c6-95b278657f82.png)

**Memoria:** Respecto al consumo de memoria se nota una importante redución de consumo, al pasar a 126mb con micro-optimizaciones. Esta reducción se observa principalmente en el consumo de las características nativas de la aplicación:

![image](https://user-images.githubusercontent.com/98657713/202934878-3fd013ec-266e-407d-987d-ec5c7b760cfc.png)

**Energía:** En el uso de energía se observa en este caso un mayor pico al desplegar el menú para elegir la opción de artistas, aunque no existen cambios considerables respecto a la versión sin micro-optimizaciones:

![image](https://user-images.githubusercontent.com/98657713/202934926-4e19271f-58d5-48cc-a461-934bb09c805f.png)

**Red:** Con relación al consumo de red, se observa un mejor comportamiento, dado el uso de caches:

![image](https://user-images.githubusercontent.com/98657713/202934946-4308902c-2e2c-4f83-99c5-1aeba5f31ded.png)
