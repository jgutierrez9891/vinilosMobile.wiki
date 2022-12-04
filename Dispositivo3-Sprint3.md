# Perfilamiento

**Modelo:** Xiaomi Mi 8 Lite

**Version del sistema operativo:** Android: 10 (Q)

**Memoria RAM:** 6GB

**Disco Duro:** 128GB

**CPU:** Octa-core Max 2.2GHz

## Pruebas de perfilamiento sobre la versión final del sprint 3

#### 

### - Ingreso al listado de albumes y ver el detalle de un álbum

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205518741-1e4eeab5-73fd-46a4-b228-a77e58910436.png">

**CPU:** Se aprecia un mayor procesamiento en el hilo principal, especialmente al desplegar la lista de álbumes como el elegir el detalle de uno de estos:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205518780-c298d0fe-82e2-4e3e-b321-11ae75898e65.png">

**Memoria:** Se observa un consumo de memoria máximo de 78.1MB, inferior al reportado en el perfilamiento realizado en la iteración anterior, en parte a que no todos los albumes creados y visualizados despliegan las imagenes de portada.

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519289-a79167a1-fb0f-46eb-a0cc-d565041081e5.png">

**Energía:** El consumo de energía se incrementa drásticamente al iniciar la actividad, al desplegar el listado de álbumes y al ver el detalle de un álbum, siendo este último el de un mayor pico en una fracción menor de tiempo

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205518882-7563cae1-d451-46f8-b4f5-7baa3679e731.png">

**Red:** Acá se aprecia un flujo de datos al consultar el servicio de listar álbumes, el cual es utilizado al acceder al detalle de un álbum:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519078-bacbe5d2-9d4d-4be8-9352-e1e3f8e6a569.png">

### - Ingresar al listado de artistas y ver el detalle de un artista

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519424-de57b38d-8cee-4876-90c3-f77318e3c9f8.png">

**CPU:** Al igual que en la funcionalidad de álbumes, el procesamiento se produce principalmente en dos puntos de ejecución: al acceder al listado de artistas y al ver su detalle:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519498-2fabd7cc-a304-483a-9c73-d04cf7df6809.png">

**Memoria:** En este caso el mayor consumo de memoria se consume al seleccionar el detalle de artistas:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519724-582b4517-797a-46c2-beb5-8d0b19bf5ccb.png">

**Energia:** En este caso el consumo de energía al ingresar al detalle del artista es comparativamente menor frente al que se obtuvo al acceder al listado y la vista principal:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519783-c18cf868-b20d-4679-af7a-4630cfbd338c.png">

**Red:** Aquí se observan dos flujos de datos: el primero que retorna la información de los álbumes (luego de seleccionar el tipo de usuario) y el que consulta a la API de artistas el listado correspondiente, cuya información también se utiliza para pintar el detalle de cada uno:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519846-e4aaf555-6428-4d49-a680-9cbe470dba79.png">

### - Ingresar al listado de coleccionistas y ver el detalle de un coleccionista

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519916-a113fefd-34c8-4334-bd30-ee03082ee8da.png">

**CPU:** Acá se observa que el mayor procesamiento se realiza sobre el hilo principal, aunque también hay un considerable uso de CPU en hilos secundarios encargados de almacenar y procesar imagenes, entre otros:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205519945-e9d48271-5542-4282-a7c7-48fec146bd00.png">

**Memoria:** El mayor consumo de memoria se produce al acceder al listado de álbumes con 87.8MB, aunque al seleccionar el detalle de un coleccionista se produce un pico de consumo pero no tal alto como el mencionado anteriormente:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205520004-2889b36d-fb07-4be9-bb47-a760a76147b8.png">

**Energía:** El consumo de energía al ver el detalle de un coleccionista es el de mayor pico en menor rango de tiempo, comportamiento similar al obtenido en el detalle de artistas:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205520066-5f8cb675-8cea-4175-b598-b1dc40fd250c.png">

**Red:** En esta ocasión, el segundo flujo de datos observados de 0.6KB/s corresponde a la consulta a la API de los coleccionistas existentes:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/98668548/205520162-58dae323-c2b5-4809-80c8-ab2e526f60cf.png">