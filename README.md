# recoleccion_basura
Sistema de rutas dinamicas para la recoleccion de basura. Contenedores con sensores realizan lecturas del nivel de llenado. Una aplicación movil muestra a los trabajadores de ruta las paradas necesarias para llevar a cabo la recolección, en el orden mas eficiente. Ademas, los ciudadanos cuentan con apartados para consultar la fecha estimada de recoleccion en su colonia y reportar problemas del servicio.

**Problema que atiende:** El servicio de recoleccion de basura actual funciona con rutas y horarios fijos, por lo que la recolección de los contenedores muchas veces se lleva a cabo cuando estos ya se encuentran llenos o desbordados. 

**Funcionalidades principales**

_Trabajador de ruta_ (con inicio de sesión)
- Ver la ruta del día en el mapa, con las paradas en orden.
- Consultar la lista de paradas pendientes y su nivel de llenado.
- Marcar un contenedor como vaciado y recalcular la ruta restante.
- Ver los contenedores con riesgo de desborde.

_Ciudadanos_ (sin cuenta)
- Consultar la fecha estimada de recolección de su colonia.
- Reportar problemas del servicio.

_Sistema_
- Monitorear el nivel de llenado de los contenedores con sensores.
- Calcular rutas dinámicas solo con los contenedores que lo necesitan.
- Predecir cada día cuándo se llenará cada contenedor.


**Stack**

Dart
- Flutter
  
Python
- FastAPI 
- scikit learn
- pandas
- numpy

Servicios cloud
- Cloud Firestore (NoSQL DB)
- Firebase Authentication
- Cloud run

Otras herramientas
- Wokwi
- Google Maps SDK for Android
- Google OR-Tools

**Arquitectura**

La app de Flutter se conecta a Firebase (autenticación y base de datos en tiempo real) y a una API en python que recalcula rutas y genera predicciones. Los sensores envían sus lecturas a la misma API.

![Arquitectura de componentes](docs/img/arquitectura-componentes.PNG)

[Prototipo de alta fidelidad](https://www.figma.com/proto/fEDZxDGWswTTujDcJlDP22/Prototipo-de-alta-fidelidad?node-id=2047-267&p=f&t=Au49Zm9fFaHS1Cuy-1&scaling=min-zoom&content-scaling=fixed&page-id=2003%3A879)

Equipo
- Cruz Ibarra Jared
- Gonzalez Bolaños Jesus Aaron
