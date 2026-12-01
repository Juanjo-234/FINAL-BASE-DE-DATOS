# FINAL-BASE-DE-DATOS
---------------------------------------------EXPLICACION DEL MODELO ENTIDAD-RELACIÓN---------------------------------------------------------------
En este diagrama representa el **Modelo Entidad-Relación (MER)** de un sistema de gestión para un **club, gimnasio o centro deportivo**. En él se estructuran y relacionan los datos clave necesarios para operar las actividades diarias de la institución, abarcando la administración de socios, la contratación de planes, el control de pagos (cuotas), la programación de clases, la asignación de espacios físicos (salas) y el personal docente (instructores).

A continuación, se detalla cada uno de los componentes principales que conforman este modelo:

* **Entidades y Atributos Principales**
* **SOCIO**: Almacena la información personal y administrativa de los miembros del establecimiento. Sus atributos son el identificador único (`ID_SOCIO`), documento de identidad (`DNI`), `NOMBRE`, `APELLIDO`, `EDAD`, `TELEFONO`, `EMAIL`, `ESTADO` y la `FECHA_ALTA`.
* **SUSCRIPCIÓN**: Representa la vinculación temporal de un socio a un plan comercial. Cuenta con los atributos `ID_SUSCRIPCION`, `FECHA_INICIO`, `FECHA_FIN`, `DIA_VENCIMIENTO`, `ESTADO` y un descuento porcentual (`DECUENTO_PTC`).
* **PLAN**: Define las opciones de membresía disponibles con sus condiciones comerciales: `ID_PLAN`, `NOMBRE`, `DESCRIPCION`, `PRECIO_MENSUAL`, `CLASES_POR_SEMANA` y `DURACION_MESES`.
* **CUOTA**: Controla los cobros periódicos derivados de las suscripciones. Sus atributos incluyen `NRO_CUOTA`, `PERIODO`, `MEDIO_PAGO`, `IMPORTE`, `FECHA_VENCIMENTO` y `FECHA_PAGO`.
* **ACTIVIDAD**: Describe las disciplinas o tipos de entrenamientos ofrecidos (ej. yoga, musculación, spinning): `ID_ACTIVIDAD`, `NOMBRE`, `DESCRIPCION`, `NIVEL`, `DURACION_MIN` y un indicador de si está `ACTIVA`.
* **CLASE**: Representa la programación específica de una actividad en un día y horario determinado (`ID_CLASE`, `FECHA`, `HORA_INICIO`, `HORA_FIN`, `CUPO` y `ESTADO`).
* **SALA**: Detalla las instalaciones físicas del establecimiento donde se llevan a cabo las clases (`ID_SALA`, `NOMBRE`, `CAPACIDAD`, `SUPERFICIE_M2`, `TIPO` y si se encuentra `HABILITADA`).
* **INSTRUCTOR**: Registra a los profesores o entrenadores encargados de guiar las clases (`ID_INSTRUCTOR`, `DNI`, `NOMBRE`, `APELLIDO`, `EMAIL` y `FECHA_INGRESO`).
* **SOCIO-CLASE**: Entidad asociativa (resultado de una relación muchos a muchos) que gestiona la inscripción de los socios a clases particulares, registrando `ID_INSCRIPCION`, `FECHA_INSCRIPCION` y `ESTADO`.


* **Relaciones Lógicas del Sistema**
* **Gestión de Membresías**: Un `SOCIO` contrata una o varias `SUSCRIPCIÓN`es (`CONTRATA`), y cada suscripción está vinculada a un único `PLAN` (`CORRESPONDE`). Asimismo, cada suscripción genera de forma periódica las `CUOTA`s correspondientes (`GENERA`).
* **Programación Académica**: Una `ACTIVIDAD` agrupa múltiples `CLASE`s (`TIENE`). Cada `CLASE` se imparte en una única `SALA` (`ALOJA`) y es dictada por un `INSTRUCTOR` (`DICTA`).
* **Inscripciones a Clases**: Los socios se inscriben a las clases mediante la tabla intermedia `SOCIO-CLASE` (relaciones de tipo 1:N y N:1 con `SOCIO` y `CLASE` respectivamente bajo la etiqueta `INSCRIBE`).
* <img width="4172" height="1692" alt="FINAL-BASE DE DATOS-DER drawio" src="https://github.com/user-attachments/assets/3d5cb6b5-eb2c-4bc0-a771-f8313fdb1b93" />
--------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------EXPLICACION DEL MODELO RELACIONAL--------------------------------------------------------------------------
En este diagrama representa el **Modelo Relacional** de bases de datos para el mismo sistema de gestión de un club, gimnasio o centro deportivo. A diferencia de un diagrama entidad-relación conceptual, este diseño muestra la implementación técnica traducida en **tablas**, especificando para cada una sus campos o columnas, las **Claves Primarias (PK)** que identifican de forma única cada registro, y las **Claves Foráneas (FK)** que establecen las relaciones y la integridad referencial entre las tablas.

A continuación, se detallan las tablas y su estructura:

* **Tablas de Usuarios y Membresías**
* **SOCIO**: Contiene los datos personales de los miembros, estructurada con los campos `ID_SOCIO` (PK), `DNI`, `NOMBRE`, `APELLIDO`, `FECHA_NACIMIENTO`, `EMAIL`, `FECHA_ALTA` y `ESTADO`.
* **TELEFONO_SOCIO**: Tabla dependiente que resuelve el atributo multivaluado de teléfonos para un socio, vinculada mediante `ID_SOCIO` (FK) junto al campo `TELEFONO`.
* **PLAN MEMBRESIA**: Almacena las opciones comerciales disponibles mediante `ID_PLAN` (PK), `NOMBRE`, `DESCRIPCION`, `PRECIO_MENSUAL`, `CLASES_POR_SEMANA` y `DURACION_MESES`.
* **SUSCRIPCION**: Relaciona a un socio con un plan contratado. Sus atributos son `ID_SUSCRIPCION` (PK), `FECHA_INICIO`, `FECHA_FIN`, `ESTADO`, `DIA_VENCIMIENTO`, `DESCUENTO_PCT`, además de las claves foráneas `ID_SOCIO` y `ID_PLAN`.
* **CUOTA**: Registra los pagos periódicos de las suscripciones con los campos `NRO_CUOTA`, `PERIODO`, `FECHA_VENCIMIENTO`, `IMPORTE`, `FECHA_PAGO`, `MEDIO_PAGO` y la clave foránea `ID_SUSCRIPCION`.


* **Tablas de Actividades, Clases e Infraestructura**
* **ACTIVIDAD**: Define las disciplinas ofrecidas a través de `ID_ACTIVIDAD` (PK), `NOMBRE`, `DESCRIPCION`, `NIVEL`, `DURACION_MIN` y `ACTIVA`.
* **INSTRUCTOR**: Contiene la información del personal docente con `ID_INSTRUCTOR` (PK), `DNI`, `NOMBRE`, `APELLIDO`, `EMAIL`, `ESPECIALIDAD` y `FECHA_INGRESO`.
* **SALA**: Detalla los espacios físicos disponibles mediante `ID_SALA` (PK), `NOMBRE`, `CAPACIDAD`, `TIPO`, `SUPERFICIE_M2` y `HABILITADA`.
* **CLASE**: Programa las sesiones específicas de entrenamiento integrando `ID_CLASE` (PK), `FECHA`, `HORA_INICIO`, `HORA_FIN`, `CUPO`, `ESTADO` y las claves foráneas que la relacionan con su actividad (`ID_ACTIVIDAD`), instructor (`ID_INSTRUCTOR`) y sala (`ID_SALA`).
* **INSCRIPCION**: Tabla intermedia que resuelve la relación muchos a muchos (N:M) entre socios y clases, compuesta por `ID_SOCIO` (PK/FK), `ID_CLASE` (PK/FK), `FECHA_INSCRIPCION` y `ESTADO`.

<img width="1936" height="1582" alt="MODELO RELACIONAL-FINAL drawio" src="https://github.com/user-attachments/assets/1cd4ff26-2e3c-453b-9d65-c1cbbbf736e7" />

--------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------EXPLICACION DE LAS 4 FASES DE LA NORMALIZACIÓN------------------------------------------
En este informe, se explican los detalles de las 4 fases de normalización del modelo relacional de este proyecto final.

FN0: tabla sin normalizar
Es el punto de partida: todo mezclado en una sola tabla, con datos del socio, teléfonos, planes, cuotas, clases, instructores y salas. Eso genera tres problemas:

Redundancia: el nombre de un socio o de una actividad se repite en cada fila.
Anomalías: si cambia el precio del plan "Full", hay que modificarlo en muchas filas. Si se borra la última inscripción a una clase, se pierde también el dato del instructor.
Atributos multivaluados: un socio puede tener más de un teléfono.

1FN: Primera Forma Normal

Regla: todos los valores son atómicos (un dato por celda), no hay grupos repetidos y cada tabla tiene clave primaria.

Qué se hizo: se separó la tabla original en tres.

Tabla	PK	Contenido
TELEFONO	(id_socio, telefono)	Un teléfono por fila. Por ejemplo, el socio 1 tiene 261-4111111 y 261-5111111 en dos filas distintas.
INSCRIPCION	(id_socio, id_clase)	Datos del socio, de la clase, de la actividad, del instructor, de la sala y el estado de la inscripción.
SUSCRIPCION_CUOTA	(id_socio, id_suscripcion, nro_cuota)	Datos del socio, del plan, de la suscripción y de cada cuota.

Con esto el diseño ya cumple 1FN.

2FN: Segunda Forma Normal

Regla: estar en 1FN y que ningún atributo dependa solo de una parte de una clave compuesta (sin dependencias parciales).

Qué se hizo: se revisaron las tablas con clave compuesta.

SUSCRIPCION_CUOTA tenía tres dependencias parciales:
nombre y apellido dependían solo de id_socio, y pasaron a SOCIO (con dni, email, fecha_nacimiento, fecha_alta y estado).
id_plan, nombre_plan, precio_mensual, fecha_inicio, estado y descuento_pct dependían solo de id_suscripcion, y pasaron a SUSCRIPCION.
Lo que depende de la cuota completa quedó en CUOTA, con PK (id_suscripcion, nro_cuota): periodo, fecha_vencimiento, importe, fecha_pago y medio_pago. Ya no hace falta id_socio en la clave, porque la suscripción lo determina.
INSCRIPCION quedó solo con lo que depende del par socio-clase: fecha_inscripcion y estado. El nombre_socio se va a SOCIO, y los datos de la clase dependen solo de id_clase.

3FN: Tercera Forma Normal

Regla: estar en 2FN y que ningún atributo no clave dependa de otro atributo no clave (sin dependencias transitivas).

Qué se hizo: se eliminaron las dependencias transitivas y quedaron 10 tablas.

Plan: id_suscripcion → id_plan → nombre, precio_mensual, clases_por_semana. Esos datos pasaron a PLAN_MEMBRESIA (con descripcion y duracion_meses), y SUSCRIPCION conserva solo id_plan como FK. También suma fecha_fin, dia_vencimiento y descuento_pct.
Clase: id_clase → id_actividad, id_instructor e id_sala, y de cada uno depende su nombre y atributos. Se crearon:
ACTIVIDAD: nombre, descripcion, nivel, duracion_min y activa.
INSTRUCTOR: dni, nombre, apellido, email, especialidad y fecha_ingreso.
SALA: nombre, capacidad, tipo, superficie_m2 y habilitada.
CLASE: solo conserva las FK a esas tres tablas, más fecha, hora_inicio, hora_fin, cupo y estado.

Se agregaron también claves únicas (UK) en dni, email y los nombres de actividad, plan y sala, para evitar duplicados.

Resultado final y relaciones
SOCIO 1—N TELEFONO
SOCIO 1—N SUSCRIPCION
PLAN_MEMBRESIA 1—N SUSCRIPCION
SUSCRIPCION 1—N CUOTA
SOCIO N—M CLASE, resuelta con la tabla intermedia INSCRIPCION
ACTIVIDAD, INSTRUCTOR y SALA 1—N CLASE los pagos mensuales derivados de cada suscripción, detallando los importes, fechas de cobro y métodos utilizados (Efectivo, Débito, Crédito, Transferencia).

<img width="7399" height="2572" alt="FASES DE NORMALIZACION-FINAL drawio" src="https://github.com/user-attachments/assets/690dde47-0649-40df-b59a-5effbfa04f14" />

-----------------------------------------------------------------------------------------------------------------------------------------------
Capturas de los ejercicios de la UNIDAD 2(hechos a mano):
EJERCICIO 1
<img width="1700" height="2338" alt="EJERCICIO-1-DER" src="https://github.com/user-attachments/assets/8dc74f09-019f-4900-8efa-d8a779b94ce4" />

EJERCICIO 2
<img width="1700" height="2338" alt="EJERCICIO-2-DER" src="https://github.com/user-attachments/assets/11ac5f57-b2a5-4147-b4f8-0bade4e5381f" />

EJERCICIO 3
<img width="1700" height="2338" alt="EJERCICIO-3-DER" src="https://github.com/user-attachments/assets/bd441294-9164-49c3-9d42-51f8179c4237" />

EJERCICIO 4
<img width="1700" height="2338" alt="EJERCICIO-4-DER" src="https://github.com/user-attachments/assets/94dec59f-92d0-4366-9b72-2ac94d036b59" />

EJERCICIO 5
<img width="1700" height="2338" alt="EJERCICIO-5-DER" src="https://github.com/user-attachments/assets/3a61f644-4ba1-4092-9431-defe6e031061" />

EJERCICIO 6
<img width="1700" height="2338" alt="EJERCICIO-6-DER" src="https://github.com/user-attachments/assets/c2a119d5-8651-4126-84cd-13cb13e945f6" />

EJERCICIO 7
<img width="1700" height="2338" alt="EJERCICIO-7-DER" src="https://github.com/user-attachments/assets/922377d5-e559-4145-94b5-670954fb86e4" />

EJERCICIO 8
<img width="1700" height="2338" alt="EJERCICIO-8-DER" src="https://github.com/user-attachments/assets/bb806c28-60c0-429c-8e1d-dd4b04f47427" />

EJERCICIO 9
<img width="1700" height="2338" alt="EJERCICIO-9-DER" src="https://github.com/user-attachments/assets/5e1de999-3c88-42d6-98cf-fd8f5d957ea7" />

EJERCICIO 10
<img width="1700" height="2338" alt="EJERCICIO-10-DER" src="https://github.com/user-attachments/assets/8348905f-b362-4742-8494-20fb2d561160" />

EJERCICIO 11
<img width="1700" height="2338" alt="EJERCICIO-11-DER" src="https://github.com/user-attachments/assets/177c6b67-5d1e-4328-852c-06af06597c6d" />

EJERCICIO 12
<img width="1700" height="2338" alt="EJERCICIO-12-DER" src="https://github.com/user-attachments/assets/73df9141-84fd-490f-b940-45547308b7c3" />

EJERCICIO 13
<img width="1700" height="2338" alt="EJERCICIO-13-DER" src="https://github.com/user-attachments/assets/2b94a318-d543-498b-8477-f586b099f8d2" />

EJERCICIO 14
<img width="1700" height="2338" alt="EJERCICIO-14-DER" src="https://github.com/user-attachments/assets/9ec0609e-8044-4c58-a705-416005f60193" />

EJERCICIO 15
<img width="1700" height="2338" alt="EJERCICIO-15-DER" src="https://github.com/user-attachments/assets/aa82ee5d-dd12-45f6-aca7-9eeb06183c4e" />

EJERCICIO 16
<img width="1700" height="2338" alt="EJERCICIO-16-DER" src="https://github.com/user-attachments/assets/04fccadf-fb00-47bb-a663-245cb885731e" />

EJERCICIO 17
<img width="1700" height="2338" alt="EJERCICIO-17-DER" src="https://github.com/user-attachments/assets/19dbe543-b35f-44b0-b15f-c7173fcaa6bd" />

EJERCICIO 18
<img width="1700" height="2338" alt="EJERCICIO-18-DER" src="https://github.com/user-attachments/assets/9c3c7655-c571-4a89-95fa-69ce4526511c" />

EJERCICIO 19
<img width="1700" height="2338" alt="EJERCICIO-19-DER" src="https://github.com/user-attachments/assets/92029e83-95c4-4f4f-ad81-fc07dc6d0c0e" />

EJERCICIO 20
<img width="1700" height="2338" alt="EJERCICIO-20-DER" src="https://github.com/user-attachments/assets/f8fd0330-251b-48b7-9e15-c5468ba5fb18" />
