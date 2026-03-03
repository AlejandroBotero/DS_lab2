# lab2-sql-murder-AlejandroBotero


## Datos

* **Detective**: Alejandro Botero
* **Correo**: a.botero@udea.edu.co

## Resumen del Caso

15 de enero, 2018, un horrible crimen sucede en ciudad sql, nuestro deber:
encontrar el asesino.
Para cumplir nuestra misión tenemos una base de datos con información que nos
puede llevar a encontrar nuestro objetivo.

## Bitácora de Investigación

Lo primero que debemos hacer es reconocer la estructura de la base de datos
dada, primero veremos las tablas existentes.

### Tablas de la base de datos

![image](images/tables.png)

Ahora que conocemos las tablas empezaremos por encontrar el reporte de nuestro
crimen de interes, para eso selccionaremos todos los crimenes de asesinato
ocurridos en la cuidad sql en la fecha especificada.

### Reporte criminal
![report](images/report.png)


Según el reporte hay dos testigos los cuales encontraremos en la tabla person con las pistas dadas
en el reporte.

### Encontrando los testigos
![Morty](images/morty_witness.png)
![Annabel](images/annabel_witness.png)

Conociendo el id de los dos testigos investigaremos sus entrevistas.

![interviews](images/interviews.png)

Según los testimonios el asesino asiste al gimnacio "Get Fit Now", su id de
membresía empieza por 48z y es gold, la placa de su carro contiene H42W, además fue visto
en el gimnacio el 9 de enero 2018.

### Posibles asesinos según testimonio de Morty (membresia gym)

![suspects](images/suspects.png)

Ahora intentaremos encontrar el verdadero asesino usando la información de la
placa y la fecha de asistencia al gimnasio.

### Placas que incluyen "H42W"
![plates](images/plates.png)

esta información no nos dice mucho por ahora, por lo que ahora encontraremos el registro
de entrada del gimnasio.

### Entrada de sospechosos

![suspects_checkin](images/suspects_checkin.png)
Al pareces los dos sospechosos fueron al gimnasio ese día, deberemos
investigarlos mas de cerca.

### Sospechosos Joe Y Jeremy
![suspects_raw](images/suspects_raw.png)

Ahora tenemos toda la información que necesitamos, de los dos sospechosos que
encontramos por su membresía en el gimnasi solo
uno de ellos tiene una licencia que coinside conside con la placa del carro
proporcionada por los testigos, de esta manera concluimos que el asesino es
Jeremy.

### Coinsidencia de los dos sospechosos por placa y por membresia
![murderer](images/murderer.png)

### Solución

![solucion](images/solution.png)
## Conclusion

Gracias a la información proporcionada acerca del asesino siendo parte de un
gimnasio encontramos dos posibles opciones, luego usando la información de la
placa del carro encontramos otras dos posibles opciones. De este modo
encontrando el que está en ambos conjuntos podemos señalar a una persona.
El asesino es Jeremy y será juzgado por sus acciones, o no esto solo es un
juego.


