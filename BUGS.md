
Agreguen los bugs que encuentren


**13/03**
- Cuando das de alta una materia, en "semestre" figura: primer semestre, segundo, anual y ambos... ambos = anual.
Eso se deberia quitar??

- Cuando vas a argar una nueva reserva, por ejemplo casa una semana y pones la hora desde y la hora hasta iguales salta la excepción como corresponde y recarga la pagina.
El tema es que cuando recarga la pagina y la fecha hasta desaparece, pero el picker dice cada una semana, te obliga a cambiarlo a reserva unica y desp volver a ponerlo en cada una semana.

- Se puede mejorar la vista de recursos moviles cuando se va a crear una nueva reserva. Por ejemplo si pones un recurso con nombre muy largo se ve feo..


**12/03**
- Ordenar los listados **[HECHO]** sin testear

*Docentes Por apellido
*materias  Por nombre
*actividades Por nombre
*aulas Por piso y nombre
*recursos Por nombre
*feriados Por fecha No carga alertas
*carreras Por nombre
*movimientos Por fecha y hora
*reservas Por fecha y hora
*usuarios Por nombre revisar Persona[No era necesario]

**10/03**
- Agregar recursos al listado de reservas **[HECHO]**

- Color de cuando se puede cargar una reserva, pero avisa que hay reservas con el mismo año y carrera.

- Agregar ambos al campo cuatrimestre de la entidad materia. **[HECHO]**

- Sacar que los recursos fijos sean obligatorios.**[HECHO]**

- La fecha de impresión debe salir abajo del listado en pdf. **[HECHO]**

- Orden para el listado de reservas y la impresión: Carreras, materias, Horarios, Aulas, Observaciones o estado. **[HECHO]**

- Sacar la fecha de reserva y ponerlo en el título con el filtro que se usa. **[HECHO]**

- Sacar el aula y poner el estado si no es null. **[HECHO]**

- Si el filtro es de hoy que saque la columna fecha de reserva. **[HECHO]**

- Cambiar fecha de reserva a fecha. **[HECHO]**

**06/03 hasta el 09/03**

- Se rompió show de reservas. **[Solucionado]**

- Agregar al docente, al usuario, materia, actividad y el recurso móvil el campo "observaciones".

- El listado de movimientos debe estar ordenado en orden decreciente por fecha y hora. (Opcional)

- Falta que no cargue los domingos (opcional)

- Falta controlar los recursos.

- Cambiar curso por materia **[HECHO]**

- Cambiar alertas por feriados **[HECHO]**

- En aulas agregar campos observaciones y recursos fijos. **[HECHO]**

- En la disponibilidad de aulas, cambiar ocupado por año, materia, color de la materia y docente 

- - -(Opcional cambiar disponibilidad por ocupacion)

- - -El listado debe ordenar las aulas por piso (-1, 0, 1 y 2 en ese orden)

- - -(agregar filtrado por rango de fechas o que pueda saltar al dia sig y/o mismo dia semana sig.)

- Reservas

- - -Agregar filtrado por actividad/materia (ver solo esas), por usuario y dia siguiente **[HECHO]**

- - -Cambiar el nombre del filtro tarea por "nombre materia o actividad" **[HECHO]**

- - -Agregar el usuario que la realizo **[HECHO]**

- - -Controla que no se cargue en días feriados ni domingos.

- - -Cambiar encabezado de columna de fecha reserva por fecha **[HECHO]**

- - -Ordenar el listado por fecha (Hecho) y horario de inicio 

- Alta de reservas

- - -Permitir el campo aulas vacio (Los usuarios deberan cargar aulas virtuales como bufferes para las reservas sin aulas asignadas. Ejemplo: se carga N aulas "Virtual N" para insertar las reservas sin aula asignada)

- - -Automatizar el alta en un rango de fechas con una frecuencia de 1, 7 o 14 o por única vez.**[HECHO]**

- - -Alertar en caso que haya otra reserva del mismo año y carrera, pero permitir la reserva de todas formas **[HECHO]**

- - -Agregar color de carrera **[HECHO]**

- Recursos

- Carrera: agregar campos Universidad y Facultad.**[HECHO]**

- Materia: agregar campos Cuatrimestre (1, 2, anual)**[HECHO]** y Frecuencia (Semanal, Quincenal, Mensual)

- - -Listado: agregar filtro cuatrimestre y carrera (Hecho)

- (muy opcional)Levantar los datos de la base de datos. **[NO]**

- Docente: agregar correo electrónico, observaciones y teléfono. **[HECHO]**

- Actividad: agregar Disertantes (string para agregar los disertantes) **[HECHO]**


**27/02**

- En reserva cuando se desea filtrar por un rango de fechas y en ambos campos se pone el mismo día el sistema falla **[Solucionado]****[TESTEADO]**

- En reserva cuando se intenta editar,se aplican las mismas reglas de excepciones que en crear reserva
**[Solucionado]****[Sin Test]**

- En reserva cuando se intenta editar,no aparece la fecha **[Solucionado]****[Sin Test]**

- No se pueden crear materias con el mismo nombre **[Solucionado, pero tienen que ser de distinta carrera]**[TESTEADO]

- El selector de carrera falla (no carga opción defecto)

- En la creación de usuario, nombre y apellido son obligatorios (no deben ser obligatorios)

- En reserva cuando se intenta editar aparece actividad y materia **[Solucionado]**

- Dump no esta dentro de controller y parámetros no se levantan de parameters.yml **[Solucionado]****[Sin Test]**[TESTEADO, pero debe ir al listado de reservas]

- En reserva los días no están relacionados al mes (Ejemplo: 30/2/2015)

- En listado de reservas se ordena por fechas , pero no por hora

- En el listado de reserva cuando no hay reservas se visualiza mal **[Solucionado]**


      // ------------------------------------------- >Fin< ------------------------------------------- //


- El botón volver a la lista, disecciona la web a la ultima pagina que visitaste**[SOLUCIONADO]**

- Febrero tiene 31 días. CUACK **[SOLUCIONADO en Disponibilidad de Aulas]** 

- Si voy a modificar algo, la propiedad "activo" desde el arranque se ve con tilde.. Aunque lo que vayas a modificar este inactivo(eso es por el data=true que pusimos)

- Disponibilidad de aulas muestra días y fechas que ya pasaron! (revisar tema de horas) **[SOLUCIONADO]** 

- No se puede dejar en blanco Actividad/Curso en la bbdd (En realidad si usas un Curso, dejas en blanco la actividad y viceversa) 

- En disponibilidad de aulas no hay un boton para quitar los filtros **[SOLUCIONADO]**

- En disponibilidad de aulas no funciona el filtro de horarios **[SOLUCIONADO]**

- Problema con el constructor de "Movimiento"  **[SOLUCIONADO]**[ANDA BIEN RETESTEAR]

- En reserva no deberian aparecer minutos que no sean 30 o 00 **[SOLUCIONADO]**

- En reserva no deberian aparecer horas que no sean las laborables de cresta **[SOLUCIONADO]**

- En disponibilidad de Aulas no hay horarios de 17:00  a 17:30 **[SOLUCIONADO]**

- El calendario muestra una hora mas de las reservadas en disponibilidad hroaria **[SOLUCIONADO]**

- Las reservas solo deberian poder hacerse para el año actual.

- El cartel no hay reservas para msotrar deberia cambiarse por una tabla limpia. **[SOLUCIONADO]**


### 13/12

- Hay problemas a la hora de modificar datos, al modificar toma como un dato duplicado y levanta una excepcion de symfony **[SOLUCIONADO]**

- Acomodar CSS de alta de Actividad

### 14/12

- No se puede editar una reserva: 
Neither the property "carrera" nor one of the methods "getCarrera()", "isCarrera()", "hasCarrera()", "__get()" exist and have public access in class "Cresta\AulasBundle\Entity\Reserva".

### 15/12
- Los EDITAR no andan, si modificas "Carrera" por ejemplo, si dejas tal cual el "nombre" no lo modifica y dice que ya existe... Si cambias el nombre, lo edita perfectamente.

### 16/12

# 15/12

- Observaciones en Carrera, NO DEBE SER OBLIGATORIA!

# 17/12 
- Falta revisar patter de los input
- falta eliminar los recurso-reserva cuando te "eliminan una reserva"
- revisar el tema de que no se pueden eliminar reservas físicamente, por que impide que se eliminen cursos,actividades,recursos,aulas,docente