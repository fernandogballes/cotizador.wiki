# Sistema inteligente para la ayuda a la decisión en la cotización de seguros de responsabilidad civil en construcción
## Manual de usuario
### Instalación y uso de la aplicación
Para usar el sistema es necesario contar con Docker instalado, puede descargarse en el siguiente enlace: [instalar Docker](https://www.docker.com/products/docker-desktop/). 
Una vez instalado, se debe clonar el repositorio o descargar el fichero zip y descomprimirlo. Se debe situar en el fichero raíz del proyecto, donde se encuentra el fichero docker-compose.yml y ejecutar el siguiente comando:

`docker-compose up --build`

Se comienza con la creación de las imágenes, creación de la base de datos instalación de dependencias, etc. Este proceso es lento y puede tardar varios minutos. Una vez el proceso ha finalizado se debe abrir un navegador y buscar la siguiente url: 

`http://localhost:3000`

Con estos pasos el sistema ya esta listo para funcionar! Una vez se quiera dejar de usar el sistema se debe ejecutar el siguiente comando:

`docker stop $(docker ps -a -q)`


### Creación de una nueva clusterizacion y algoritmo de predicción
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

### Inserción de nuevas actividades
En caso de que el experto (o el usuario) decida insertar nuevas actividades en el sistema, se debe abrir el excel que se encuentra en la ruta `Sistema\bbdd\data\Mantenimiento\actividades_coberturas_actual.xlsx` y modificarlo. También se puede hacer de la siguiente forma, se debe ejecutar el siguiente comando:

`python 'Sistema/bbdd/code/NewActivities.py'`

Se desplegara un menú y se debe seleccionar la primera opción, esto nos actualizara el excel anteriormente comentado con las actividades y coberturas, ya que estas pueden haber sido modificadas. Una vez añadidas o modificadas las actividades y coberturas, se debe ejecutar los siguientes comandos:

`docker stop $(docker ps -a -q)`

`docker compose down -v`

`docker-compose up --build`

Tras esto el programa se estará reiniciando, por lo que es necesario esperar nuevamente a que se creen las imagines se levanten los contenedores y se instalen todas las dependencias necesarias. Una vez finalizado se podrá acceder a la url `http://localhost:3000` y usar `docker stop $(docker ps -a -q)` cuando se desee parar el sistema.
