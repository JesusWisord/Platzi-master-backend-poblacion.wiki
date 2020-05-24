## Welcome to the Platzi-master-backend-poblacion wiki!

* ### Pre-configuración:

     Hay que llenar el archivo .env con las variables necesarias para poder hacer las conexiones.

* ### Flujo de peticiones:

     index.js > router > controller > lib/db
     
     index.js levanta el servidor y recibe las rutas de un router principal.
     El router estará dividido por componentes. Cada componente definirá sus rutas para cada método
     El controller define las funciones a realizar en cada ruta. Aquí se exporta cada función por separado para poder hacer una llamada del tipo controlador.funcion()
     La base de datos estará dentro de la carpeta lib. Será llamada por medio de una clase con los métodos ya definidos dentro de ella.