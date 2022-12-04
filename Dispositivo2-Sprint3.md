# Perfilamiento

**Modelo:** Redmi Note 8 Pro

**Version del sistema operativo:** Android: 11 (Q)

**Memoria RAM:** 6GB

**Disco Duro:** 64GB

**CPU:** Octa-core Max 2.05GHz

## Pruebas de perfilamiento antes de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes 

![image](https://user-images.githubusercontent.com/98657713/205519321-128ab1f9-31a0-4741-9f99-60f8a4d86501.png)

**CPU:** En esta imagen se aprecia el uso de la CPU, principalmente el incremento en dos puntos importantes: al iniciar la aplicación, al seleccionar  el tipo de usuario invitado y al redirigirse al listado de albums

![image](https://user-images.githubusercontent.com/98657713/205519372-2b303d1c-016d-48ee-9a9c-905198c603a8.png)

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo al cargar el listado de álbumes, llegando a un valor máximo de 128MB, para luego disminuir un poco al cambiar a la vista del detalle del album:

![image](https://user-images.githubusercontent.com/98657713/205519447-d68e3e57-243d-4a8e-8537-e8ed6f2d1c89.png)

**Energía:** En el uso de energía los valores de consumo más altos se da presentan en tres momentos principalmente: cuando se inicia la aplicación, al abrir la actividad del listado de álbumes y luego al ver el detalle de un álbum. Este consumo de energía se da principalmente por la renderización de la vista en la pantalla para mostrar las imagenes.

![image](https://user-images.githubusercontent.com/98657713/205519499-291727a2-4b1a-43fd-9238-28d7a9371dc7.png)

**Red:** Respecto al uso de la red se observa un flujo de datos que corresponde a la petición para consultar los albumes disponibles.

![image](https://user-images.githubusercontent.com/98657713/202933016-8c628c2c-0068-4b09-b7b8-625f8ca562f3.png)

### - Ingresar al listado de artistas y ver el detalle de un artista

![image](https://user-images.githubusercontent.com/98657713/205519910-c372de2e-c88b-41b3-8813-70599219c746.png)


![image](https://user-images.githubusercontent.com/98657713/202933113-ff338b81-4878-4fb3-9ab1-4ab47258509a.png)

**CPU:** El consumo de procesamiento se observa con un mayor impacto al momento de cargar el listado de albumes, llegando al 11% de la capacidad total del dispositivo, con 61 hilos en ejecución:

![image](https://user-images.githubusercontent.com/98657713/202933133-a4d5ce3f-1256-46ef-b206-c2b22c5be761.png)

**Memoria:** Respecto al uso de memoria se alcanza un valor pico de 133MB, ya que en este punto ya la aplicación ha almacenado la información obtenido tanto de álbumes como de artistas.

![image](https://user-images.githubusercontent.com/98657713/202933144-59d99b7d-406e-43d9-9d52-79ba03a370ec.png)

**Energia:** El consumo de energía se incrementa cuando se selección la opción del listado de artistas del menú y cuando se accede al detalle de uno de estos, sin embargo es valor es ligeramente menor al obtenido cuando se carga la vista de albumes, tal vez por la menor cantidad de elementos e imagenes que debe renderizar en la pantalla:

![image](https://user-images.githubusercontent.com/98657713/202933162-5edea056-73e4-4f70-8447-3c31d3a2ad6b.png)

**Red:** El tráfico de datos se observa como genera un pico al realizar la petición a la API de retornar los artistas, aunque la cantidad de datos transmitidos y recibidos es menor a la de la petición enviada al API de álbumes:

![image](https://user-images.githubusercontent.com/98657713/202933183-cf3d80d8-e56d-48a5-838a-edadbbff1a7f.png)

## Pruebas de perfilamiento después de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202923595-3978e8d1-a979-4987-8455-5d8f3ff40832.png">

**CPU:** En esta imagen se aprecia el uso de la CPU, alcanzando un valor pico de 17% de la aplicación cuando se ingresa a la lista de álbumes puesto que se tiene que renderizar el listado de albumes y sus imagenes. Este valor se aprecia ligeramente menor al obtenido antes de las optimizaciones: 

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202923641-e025dd1d-6d11-4d57-859b-597947c732da.png">

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo respecto a la versión sin micro-optimizaciones, alcanzando un valor de 105.9MB, dado principalmente por un aumento en la memoria utilizada por el código de la aplicación, pues pasó de 33.6MB a 35MB:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202924440-07cecd50-66a1-4fa4-be0e-f95423e57f94.png">

**Energía:** En el uso de energía se mantiene el consumo más alto durante los cambios de actividad/fragmento al renderizar las imagenes, detacando ligeramente el del listado de álbumes y teniendo una estrecha relación con el procesamiento de la CPU:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202923770-ed781d07-87c3-4610-a73d-1b5da2ffc3d9.png">

**Red:** El tráfico de datos se observa no manifiesta un cambio significativo, dado que se sigue generando un flujo de datos al llamar a la API de albumes para retornar el listado:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202924266-692f6579-a93e-4a52-9c13-8643b73d640a.png">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202924774-330410a3-8876-4887-a291-187be5ff3919.png">

### - Ingresar al listado de artistas y ver el detalle de un artista

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202924830-9a7af58d-5f1a-4634-b29b-2239d81956ce.png">

**CPU:** En esta imagen se aprecia el uso de la CPU al seleccionar la opción de artistas del menú alcanzando un 16% de uso de la aplicación de los recursos de procesamiento con 46 hilos en ejecución y un 15% con 43 hilos cuando se selecciona un artista para ver su detalle:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202925034-8309dc83-6ccc-4fb1-818d-d51c13f048f8.png">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202924973-8048bf48-f94f-4dbd-8fee-82fec7e666da.png">

**Memoria:** Respecto al consumo de memoria se nota una importante redución de consumo, al pasar de 109.6MB sin micro-optimizaciones a 108MB con micro-optimizaciones. Esta reducción se observa principalmente en el consumo de las características nativas de la aplicación, que ahora es de 31.9MB:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202925128-e086ac1a-eed8-4da2-b9e4-d999f7f4dffa.png">

**Energía:** En el uso de energía se observa en este caso un mayor pico al desplegar el menú para elegir la opción de artistas, aunque no existen cambios considerables respecto a la versión sin micro-optimizaciones:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202925279-1b8f0471-fe4b-4740-b4bb-7ba9914aa741.png">

**Red:** Con relación al consumo de red, se observa el mismo comportamiento, dado que se siguen enviandos los mismos datos para consultar el listado de artistas a la API:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202925463-261aeb03-60bc-4b92-aad5-23466eb68a48.png">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/202925431-2e8f3786-0285-482f-915b-c70ca600bbc4.png">
