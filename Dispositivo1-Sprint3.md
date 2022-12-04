# Perfilamiento

**Modelo:** Samsung S21 Ultra 5G

**Version del sistema operativo:** Android: 12

**Memoria RAM:** 12GB

**Disco Duro:** 128GB

**CPU:** Octa-core Max 2.8GHz

## Pruebas de perfilamiento antes de la implementación de las microoptimizaciones

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

<img width="683" alt="1Ingreso al listado de albumes y ver el detalle de un álbum" src="https://user-images.githubusercontent.com/99044401/205519098-59238252-54fc-4351-8b18-255a4ba94050.png">

**CPU:** En esta imagen se aprecia el uso de la CPU, nuevamente el incremento en tres puntos importantes: al iniciar la aplicación, al seleccionar  el tipo de usuario invitado y al seleccionar un álbum, el consumo de cpu se ve casi identico respecto a la entrega anterior

<img width="630" alt="1cpu " src="https://user-images.githubusercontent.com/99044401/205519141-ea95c915-48fc-4757-af28-d5a723dae19e.png">

**Memoria:** Respecto al consumo de memoria se aprecia un mayor consumo al cargar el detalle del álbum, llegando a un valor máximo de 186.1MB, para luego disminuir un poco al finalizar la carga de la vista del detalle del album, esto refleja un aumento de mas de 10Mb respecto a la entrega anterior:

<img width="464" alt="1memoria" src="https://user-images.githubusercontent.com/99044401/205519169-e01b1b16-d715-4cf1-b345-3d52f994ef08.png">

**Energía:** Al igual que en otros dispositivos en el uso de energía los valores de consumo más altos se da presentan en tres momentos principalmente: cuando se inicia la aplicación, al abrir la actividad del listado de álbumes y luego al ver el detalle de un álbum. Este consumo de energía se da principalmente por la renderización de la vista en la pantalla para mostrar las imagenes, comportamiento identico al de la entrega pasada.

<img width="724" alt="1energia" src="https://user-images.githubusercontent.com/99044401/205519323-5666e30e-da37-433e-8574-1215977a9e97.png">

**Red:** Respecto al uso de la red se observa un flujo de datos que corresponde a la petición para consultar los albumes disponibles, comportamiento identico a version anteiror

<img width="581" alt="1 red" src="https://user-images.githubusercontent.com/99044401/205519531-1267b3ad-fa7c-4296-b39c-b398240757d1.png">

### - Ingresar al listado de artistas y ver el detalle de un artista

<img width="539" alt="2gen" src="https://user-images.githubusercontent.com/99044401/205520077-c4ef2724-5d96-45aa-b25c-4faf438a25d4.png">

**CPU:** El consumo de procesamiento se observa con un mayor impacto al momento de cargar el listado de albumes, llegando al 14% aprodimadamente de la capacidad total del dispositivo, lo cual refleja una reduccion en consumo de mas de 10% en conparacion a la version anterior (con un consumo de 25%):

<img width="396" alt="2 cpu" src="https://user-images.githubusercontent.com/99044401/205520090-90e3922b-51f9-482a-aaea-e57a306272b8.png">

**Memoria:** Respecto al uso de memoria se alcanza un valor pico de 247.1MB, ya que en este punto ya la aplicación ha almacenado la información obtenido tanto de álbumes como de artistas, en esta version se presenta un incremento de consumo de memoria de mas de 50MB respecto a la version anterior, aca vale la pena recordar que al tener 12GB disponibles de ram la utilizacion de este recurso en este dispositivo podría menos regulada que en otros dispositivos menor cantidad de memoria y que durante lsa pruebas se crearon nuevos albumes, artistas entre otros.

<img width="354" alt="2 memoria" src="https://user-images.githubusercontent.com/99044401/205520178-2d2ecf21-9b78-4b33-8aaa-553a249f624d.png">


**Energia:** El consumo de energía se presentan cambios de vistas, sin embargo estos son bastante pequeños y menos pronunciados despues de la primera peticion de albumes, comportamiento identico al de la version anterior:
<img width="809" alt="2 energia" src="https://user-images.githubusercontent.com/99044401/205520386-6a2cb629-ffeb-4efb-9d66-2958d0d49832.png">

**Red:** El tráfico de datos se observa como genera un pico al realizar la petición a la API de retornar los artistas, aunque la cantidad de datos transmitidos y recibidos es menor a la de la petición enviada al API de álbumes:

<img width="347" alt="2red" src="https://user-images.githubusercontent.com/99044401/205520413-8e67a9ed-596c-440d-9a2b-f255917af293.png">
