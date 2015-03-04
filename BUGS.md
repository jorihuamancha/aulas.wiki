Agreguen los bugs que encuentren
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