## **Contenido**


1. [Perfil](#item1)
2. [Agenda](#item2)
3. [Calendario](#item3)
4. [Alarma](#item4)
5. [Temporizador](#item5)
6. [Test de prioridad](#item6)
7. [Estadísticas](#item7)
8. [Emociones](#item8)

Dailys cuenta con 8 funcionalidades que le permitirán al usuario lograr sus actividades, metas y objetivos de manera eficiente.

## **<a name="item1">Perfil</a>**

En el perfil el usuario podrá visualizar y editar su información personal. También contiene una sección de logros y recompensas donde el usuario al haber completado un logro obtiene una recompensa en las que obtendrá cupones y descuentos en tiendas aliadas.

Esto se logró mediante un crud con redux y firebase.

## **<a name="item2">Agenda</a>**

En la agenda el usuario podrá visualizar y añadir tareas, además de poder filtrar las actividades especificas de ese día o ver todas las actividades en general.

Esto se logró mediante un crud con redux y firebase.

## **<a name="item3">Calendario</a>**
En esta sección se encuentra un calendario que al darle click en un día el usuario podrá visualizar sus actividades de ese día. También se pueden visualizar fechas especiales y metas del mes.

Para esta sección se hizo uso de la dependencia react-calendar en conjunto con un crud con firebase y redux.

## **<a name="item4">Temporizador</a>**
La sección de herramientas posee un temporizador que se puede ajustar y pausar. 

## **<a name="item5">Test de prioridad</a>**
En esta sección el usuario podrá realizar un test que le permitirá organizar sus prioridades de mayor a menor urgencia.

Esto se logró con un crud haciendo uso de redux y firebase.
## **<a name="item6">Estadísticas</a>**
En esta sección el usuario podrá visualizar su rendimiento general y de los últimos 7 días. Sus tareas cumplidas y no cumplidas. Además de contar con una gráfica donde se ve reflejado su estado de ánimo esa semana, su estado de ánimo general y cómo este ha afectado su rendimiento.

En estadísticas hicimos uso de la biblioteca JavaScript Chart.js y de los datos recopilados anteriormente en firebase.

## **<a name="item7">Emociones</a>**
En esta sección el usuario podrá seleccionar cómo se ha sentido ese día y se le enviará un mensaje motivador. Estos datos serán almacenados en la base de datos de firebase para luego verse reflejados en estadísticas.

