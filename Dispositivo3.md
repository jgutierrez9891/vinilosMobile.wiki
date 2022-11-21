# Perfilamiento

**Modelo:** Samsung S21 Ultra 5G

**Version del sistema operativo:** Android: 12

**Memoria RAM:** 12GB

**Disco Duro:** 128GB

**CPU:** Octa-core Max 2.8GHz

## Pruebas de perfilamiento antes de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

![ingreso album 1](https://user-images.githubusercontent.com/99044401/202938385-a96f16eb-971b-4c84-b23d-ef1a3768c1b6.png)

**CPU:** En esta imagen se aprecia el uso de la CPU, nuevamente el incremento en tres puntos importantes: al iniciar la aplicación, al seleccionar  el tipo de usuario invitado y al seleccionar un álbum

![ingreso album 2](https://user-images.githubusercontent.com/99044401/202938462-3d0d207d-307c-47d7-ba32-6252dee47fce.png)

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo al cargar el detalle del álbum, llegando a un valor máximo de 173.4MB, para luego disminuir un poco al finalizar la carga de la vista del detalle del album:

![ingreso album 3](https://user-images.githubusercontent.com/99044401/202938528-38855852-03f1-4bd6-9249-61d175aa90f1.png)

**Energía:** Al igual que en otros dispositivos en el uso de energía los valores de consumo más altos se da presentan en tres momentos principalmente: cuando se inicia la aplicación, al abrir la actividad del listado de álbumes y luego al ver el detalle de un álbum. Este consumo de energía se da principalmente por la renderización de la vista en la pantalla para mostrar las imagenes.

![ingreso album 4](https://user-images.githubusercontent.com/99044401/202940632-c7455b09-3c39-4e5e-a526-ed18b43434ce.png)

**Red:** Respecto al uso de la red se observa un flujo de datos que corresponde a la petición para consultar los albumes disponibles.

![ingreso album 5](https://user-images.githubusercontent.com/99044401/202941115-ff706177-2c7d-4cd2-8a78-ad063d8cb2bc.png)

### - Ingresar al listado de artistas y ver el detalle de un artista

![artista 1](https://user-images.githubusercontent.com/99044401/202942736-a24bd5b1-9624-49b2-b56c-d409b603bf18.png)

**CPU:** El consumo de procesamiento se observa con un mayor impacto al momento de cargar el listado de albumes, llegando al 25% aprodimadamente de la capacidad total del dispositivo:

![artista 2](https://user-images.githubusercontent.com/99044401/202942754-a1f59cb6-ea30-450d-b5c3-31362f9666fb.png)

**Memoria:** Respecto al uso de memoria se alcanza un valor pico de 184.4MB, ya que en este punto ya la aplicación ha almacenado la información obtenido tanto de álbumes como de artistas.

![artista 3](https://user-images.githubusercontent.com/99044401/202942851-e6f8486a-7560-484a-a712-e92c622e6cc3.png)

**Energia:** El consumo de energía se presentan cambios de vistas, sin embargo estos son bastante pequeños y menos pronunciados despues de la primera peticion de albumes:

![artista 4](https://user-images.githubusercontent.com/99044401/202942919-c07c7d4e-228f-464f-8995-aaf83e73b1fe.png)

**Red:** El tráfico de datos se observa como genera un pico al realizar la petición a la API de retornar los artistas, aunque la cantidad de datos transmitidos y recibidos es menor a la de la petición enviada al API de álbumes:

![artista 5](https://user-images.githubusercontent.com/99044401/202942989-cc3e7e01-f2cc-4331-b1c8-9cd9d1f6f434.png)

## Pruebas de perfilamiento después de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

![mejora album 1](https://user-images.githubusercontent.com/99044401/202943130-d6ee09a4-ecba-4666-88a2-6949ec84bd4b.png)

**CPU:** En esta imagen se aprecia el uso de la CPU, alcanzando un valor pico de 1% de la aplicación lo cual hace dificl hacer mediciones al respecto dado que en caso anterior marco 0%, sin embargo el numero de hilos se ve reducido de 60 a 56: 

![mejora album 2](https://user-images.githubusercontent.com/99044401/202943157-fe841405-9f90-4ee0-b874-7315a15ab1af.png)

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo respecto a la versión sin micro-optimizaciones, alcanzando un valor de 178.3MB:

![mejora album 3](https://user-images.githubusercontent.com/99044401/202943306-bd464757-6b62-4b83-85fd-e36c77464c7d.png)

**Energía:** En el uso de energía ve una mejora ya que no hay un gran consumo en la primera vista y peticion de albumes, si se ve un incrmento, pero este es mucho menos pronunciado respecto a los otros

![mejora album 4](https://user-images.githubusercontent.com/99044401/202943396-02f7f803-fb19-4e15-b96b-8f806dfa785e.png)

**Red:** El tráfico de datos se observa un cambio significativo en el registro de la información recibida, pese a que se sigue generando al mismo flujo de datos al llamar a la API de albumes para retornar el listado:

![mejora album 5](https://user-images.githubusercontent.com/99044401/202943508-899afc5b-23ea-4b56-ae35-8f31314f6110.png)

### - Ingresar al listado de artistas y ver el detalle de un artista

![mejora artista 1](https://user-images.githubusercontent.com/99044401/202943730-9a6a12cf-a851-4834-af66-ac391e2f2715.png)

**CPU:** En esta imagen se aprecia el uso de la CPU al seleccionar la opción de artistas del menú alcanzando un 1% de uso de la aplicación de los recursos de procesamiento con 58 hilos en ejecución y un 1% con 59 hilos cuando se selecciona un artista para ver su detalle:

![mejora artista 2](https://user-images.githubusercontent.com/99044401/202943748-7e2372f8-630b-4715-a6c5-b84f6ee02632.png)

**Memoria:** Respecto al consumo de memoria se nota un aumento  de consumo, al pasar de 184mb a 189mb con micro-optimizaciones. Este cambio se observa principalmente en el consumo de las graficas de la aplicación lo que contrasta con un menor consume en el codigo aunque este fuera de solo 1MB:

![mejora artista 3](https://user-images.githubusercontent.com/99044401/202944821-298ff779-b693-41c9-8aa1-9b1acf14923e.png)

**Energía:** En el uso de energía se observa en este caso un pico similar al anterior al desplegar el menú para elegir la opción de albumes, aunque no existen cambios considerables respecto a la versión sin micro-optimizaciones:

![mejora artista 4](https://user-images.githubusercontent.com/99044401/202945140-c1af55cd-1f59-4d8f-a24b-df4159c4ce83.png)

**Red:** Con relación al consumo de red, se observa un mejor comportamiento, dado el uso de caches:

![mejora artista 5](https://user-images.githubusercontent.com/99044401/202945287-2122fa7f-b327-4191-8c40-5d5a353dc677.png)


