# Sistema inteligente para la ayuda a la decisión en la cotización de seguros de responsabilidad civil en construcción
## Instalación y uso de la aplicación
Para usar el sistema es necesario contar con Docker instalado, puede descargarse en el siguiente enlace: [instalar Docker](https://www.docker.com/products/docker-desktop/). 
Una vez instalado, se debe clonar el repositorio o descargar el fichero zip y descomprimirlo. Se debe situar en el fichero raíz del proyecto, donde se encuentra el fichero docker-compose.yml y ejecutar el siguiente comando:

`docker-compose up --build`

Se comienza con la creación de las imágenes, creación de la base de datos instalación de dependencias, etc. Este proceso es lento y puede tardar varios minutos. Una vez el proceso ha finalizado se debe abrir un navegador y buscar la siguiente url: 

`http://localhost:3000`

Con estos pasos el sistema ya esta listo para funcionar! Una vez se quiera dejar de usar el sistema se debe ejecutar el siguiente comando:

`docker stop $(docker ps -a -q)`

## Manual de usuario
Una vez el programa esta funcionando y se ha introducido la url correcta se mostrar la siguiente ventada con el inicio de la aplicación
![inicio](https://github.com/fernandogballes/cotizador/assets/91546966/f6b2c9d1-cfb3-4416-93a7-b58084b5e693)

Tras pulsar el botón de log in el usuario podrá iniciar sesión o registrarse. Si es la primera vez ejecutando el programa se deberá registrar
![inicio](https://github.com/fernandogballes/cotizador/assets/91546966/cc2462bb-4b9c-4b28-9d26-3a386cf9a26e)
![register](https://github.com/fernandogballes/cotizador/assets/91546966/d5546fb0-88d0-4c86-8176-a928d56ad762)

Una vez la sesión ha sido iniciada, se mostrar el menú de la aplicación donde podremos elegir entre las dos principales opciones.
![menu](https://github.com/fernandogballes/cotizador/assets/91546966/d60f74b2-c38b-4f38-a83e-4689f04c4fe2)

El menú para crear oferta cuenta con campos para rellenar con los datos del cliente, un desplegable para seleccionar la provincia, y un desplegable con buscador que permite la selección múltiple de actividades. Una vez creada la oferta se podrá pinchar en le mensaje para ir a ver los detalles de la oferta.
![crear ofertafront](https://github.com/fernandogballes/cotizador/assets/91546966/275b8072-6d7b-49ed-8af2-b89e7c73b49d)

Tras crear algunas ofertas en la opción de ofertas disponibles se mostraran todas aquellas registradas en el sistema y se permitirá al usuario buscar por el identificador del cliente del cliente o de la oferta. Una vez encontrada la oferta se podrán ver los detalles de la misma. 
![ofertas disponibles](https://github.com/fernandogballes/cotizador/assets/91546966/a0933b28-27d5-44f9-86bf-962cf0e017b1)

En esta captura se muestra un ejemplo de como se muestran los detalles de una oferta.
![oferta details](https://github.com/fernandogballes/cotizador/assets/91546966/90d21b01-eead-43b2-97d8-623dd124788a)

Por ultimo se ha implementado una barra lateral que permite la rápida navegación del usuario por el sistema.
![sidebar](https://github.com/fernandogballes/cotizador/assets/91546966/30d572a1-eff3-4bd4-a4ee-655d770ae6c3)

## Creación de una nueva clusterizacion y algoritmo de predicción
Una vez clonado o descargado el repositorio y situado en el directorio raíz del programa se debe ejecutar los siguientes comandos:

`python -m venv venv`

`.\venv\Scripts\activate`

`pip install -r .\requirements.txt`

Una vez ejecutados ya esta listo para poder usarse. En el fichero KDDMain.py se pueden cambiar los parámetros de ejecución:
* new_rand_model: Igual a 1 para utilizar un nuevo modelo 0 para usar el existente. De forma predeterminada se encuentra en 0.
* show_dend: Para mostrar el dendograma igualar a 1. De forma predeterminada se encuentra en 0.
* show_shil: Igualar a 1 para mostrar el grafico con el índice de shiloutte que mide la calidad de los cluster generados en los distintos cortes del dendograma. Se encuentra a 0 de forma predeterminada.
* show_cluster_labels: Igualar a 1 para mostrar los distintos gráficos que describen los clusters.

Una vez decidido como se desea ejecutar se debe escribir el siguiente comando:

`python 'KDD/Algoritmos/KDDMain.py'`

En la consola se mostraran varios mensajes con los que poder seguir la ejecución del programa, y se nos pedirá guardar el modelo en caso de que los resultados cumplan con las expectativas.

## Inserción de nuevas actividades
En caso de que el experto (o el usuario) decida insertar nuevas actividades en el sistema, se debe abrir el excel que se encuentra en la ruta `Sistema\bbdd\data\Mantenimiento\actividades_coberturas_actual.xlsx` y modificarlo. También se puede hacer de la siguiente forma, se debe ejecutar el siguiente comando:

`python 'Sistema/bbdd/code/NewActivities.py'`

Se desplegara un menú y se debe seleccionar la primera opción, esto nos actualizara el excel anteriormente comentado con las actividades y coberturas, ya que estas pueden haber sido modificadas. Una vez añadidas o modificadas las actividades y coberturas, se debe ejecutar los siguientes comandos:

`docker stop $(docker ps -a -q)`

`docker compose down -v`

`docker-compose up --build`

Tras esto el programa se estará reiniciando, por lo que es necesario esperar nuevamente a que se creen las imagines se levanten los contenedores y se instalen todas las dependencias necesarias. Una vez finalizado se podrá acceder a la url `http://localhost:3000` y usar `docker stop $(docker ps -a -q)` cuando se desee parar el sistema.
