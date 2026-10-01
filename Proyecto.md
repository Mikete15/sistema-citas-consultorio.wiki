# Proyecto

## Descripción del proyecto

El proyecto consiste en el desarrollo de un Sistema de Administración de Citas para un Consultorio Clínico utilizando Java.

La aplicación permite controlar el acceso mediante credenciales de administrador, registrar doctores y pacientes, crear citas con fecha y hora, relacionar cada cita con un doctor y un paciente, almacenar la información en archivos CSV y recuperar los datos previamente registrados cuando el programa vuelve a ejecutarse.

El sistema fue desarrollado aplicando los principios de programación orientada a objetos y utilizando Git y GitHub para administrar las diferentes etapas del desarrollo.

---

## Diagrama de flujo

En este apartado se incluye el diagrama de flujo desarrollado durante la primera etapa de la evidencia, en el cual se representa el funcionamiento general del sistema.

El proceso inicia con la validación de las credenciales del administrador. Cuando el acceso es correcto, se muestra el menú principal con las opciones para registrar doctores, registrar pacientes, crear citas o salir del sistema.

Después de realizar cada operación, el programa regresa al menú principal para permitir que el usuario continúe utilizando la aplicación.

<img width="2784" height="3604" alt="Diagrama de Flujo - Sistema de Citas" src="https://github.com/user-attachments/assets/10c89ae4-9e30-4280-a6d2-e372c4db530f" />


---

# Diseño orientado a objetos

La aplicación fue diseñada utilizando programación orientada a objetos con el objetivo de separar las responsabilidades de cada componente.

El proyecto utiliza abstracción, herencia, encapsulamiento, interfaces, polimorfismo y asociaciones entre objetos.

---

## Clase Persona

### Propósito

`Persona` es una clase abstracta que representa los datos comunes entre doctores y pacientes.

No se utiliza directamente para crear objetos, sino que sirve como clase base para `Doctor` y `Paciente`.

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| id | String | Identificador único de la persona. |
| nombreCompleto | String | Nombre completo de la persona. |

### Métodos

| Método | Descripción |
|---|---|
| Persona(String id, String nombreCompleto) | Constructor de la clase. |
| getId() | Regresa el identificador. |
| getNombreCompleto() | Regresa el nombre completo. |
| setNombreCompleto(String nombreCompleto) | Permite modificar el nombre completo. |

### Relación

`Doctor` y `Paciente` heredan de esta clase.

---

## Clase Doctor

### Propósito

`Doctor` representa a los médicos registrados en el consultorio.

Hereda los atributos `id` y `nombreCompleto` de `Persona` e incorpora la especialidad médica.

Implementa la interfaz `Persistible` para poder almacenar su información en formato CSV.

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| id | String | Identificador heredado de Persona. |
| nombreCompleto | String | Nombre heredado de Persona. |
| especialidad | String | Especialidad médica del doctor. |

### Métodos

| Método | Descripción |
|---|---|
| Doctor(String id, String nombreCompleto, String especialidad) | Constructor del doctor. |
| getEspecialidad() | Regresa la especialidad. |
| setEspecialidad(String especialidad) | Permite modificar la especialidad. |
| toCSV() | Convierte los datos del doctor a una línea en formato CSV. |

---

## Clase Paciente

### Propósito

`Paciente` representa a las personas que reciben atención médica en el consultorio.

Hereda de la clase `Persona` e implementa la interfaz `Persistible`.

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| id | String | Identificador heredado de Persona. |
| nombreCompleto | String | Nombre completo heredado de Persona. |

### Métodos

| Método | Descripción |
|---|---|
| Paciente(String id, String nombreCompleto) | Constructor del paciente. |
| toCSV() | Convierte la información del paciente a formato CSV. |

---

## Clase Cita

### Propósito

`Cita` representa una cita médica registrada dentro del consultorio.

Cada cita se encuentra relacionada directamente con un objeto `Doctor` y un objeto `Paciente`.

También implementa `Persistible` para poder almacenarse en el archivo CSV correspondiente.

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| id | String | Identificador único de la cita. |
| fechaHora | LocalDateTime | Fecha y hora de la cita. |
| motivo | String | Motivo de la consulta. |
| doctor | Doctor | Doctor asignado a la cita. |
| paciente | Paciente | Paciente relacionado con la cita. |

### Métodos

| Método | Descripción |
|---|---|
| Cita(...) | Constructor de una cita. |
| getId() | Regresa el identificador de la cita. |
| getFechaHora() | Regresa la fecha y hora. |
| getMotivo() | Regresa el motivo. |
| getDoctor() | Regresa el doctor relacionado. |
| getPaciente() | Regresa el paciente relacionado. |
| setFechaHora() | Permite modificar la fecha y hora. |
| setMotivo() | Permite modificar el motivo. |
| setDoctor() | Permite modificar el doctor relacionado. |
| setPaciente() | Permite modificar el paciente relacionado. |
| toCSV() | Convierte la cita a formato CSV. |

---

## Clase Administrador

### Propósito

`Administrador` representa las credenciales autorizadas para ingresar al sistema.

El usuario debe proporcionar un identificador y contraseña válidos antes de poder utilizar el menú principal.

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| id | String | Identificador del administrador. |
| contrasena | String | Contraseña utilizada para validar el acceso. |

### Métodos

| Método | Descripción |
|---|---|
| Administrador(String id, String contrasena) | Constructor del administrador. |
| getId() | Regresa el identificador. |
| validarAcceso(String id, String contrasena) | Comprueba que las credenciales ingresadas sean correctas. |
| toCSV() | Convierte los datos a formato CSV. |

---

## Interfaz Persistible

### Propósito

`Persistible` define un comportamiento común para los objetos que pueden transformarse a formato CSV.

### Método

```java
String toCSV();
```

Este método es implementado por las clases que requieren almacenamiento.

El uso de esta interfaz permite aplicar polimorfismo, ya que `GestorArchivos` puede recibir diferentes objetos mediante un mismo tipo `Persistible`.

---

## Clase SistemaCitas

### Propósito

`SistemaCitas` concentra la administración de los objetos principales de la aplicación.

Mantiene las colecciones de doctores, pacientes, citas y administradores.

### Variables

| Variable | Tipo | Descripción |
|---|---|---|
| doctores | List<Doctor> | Lista de doctores registrados. |
| pacientes | List<Paciente> | Lista de pacientes registrados. |
| citas | List<Cita> | Lista de citas registradas. |
| administradores | List<Administrador> | Lista de administradores autorizados. |

### Métodos

| Método | Descripción |
|---|---|
| SistemaCitas() | Inicializa las colecciones del sistema. |
| agregarDoctor(Doctor doctor) | Agrega un doctor. |
| agregarPaciente(Paciente paciente) | Agrega un paciente. |
| agregarCita(Cita cita) | Agrega una cita. |
| agregarAdministrador(Administrador administrador) | Agrega un administrador. |
| validarAdministrador(String id, String contrasena) | Valida las credenciales de acceso. |
| buscarDoctor(String id) | Busca un doctor mediante su identificador. |
| buscarPaciente(String id) | Busca un paciente mediante su identificador. |
| buscarCita(String id) | Busca una cita mediante su identificador. |

---

## Clase GestorArchivos

### Propósito

`GestorArchivos` administra la persistencia de la información del sistema.

Los datos se almacenan en archivos CSV dentro de la carpeta `db`.

### Archivos utilizados

```text
db/doctores.csv
db/pacientes.csv
db/citas.csv
```

### Métodos principales

| Método | Descripción |
|---|---|
| prepararArchivos() | Comprueba la existencia de la carpeta y archivos necesarios. |
| guardar(String nombreArchivo, Persistible objeto) | Guarda un objeto en formato CSV. |
| cargarDatos(SistemaCitas sistema) | Inicia la recuperación de la información almacenada. |
| cargarDoctores(SistemaCitas sistema) | Recupera los doctores almacenados. |
| cargarPacientes(SistemaCitas sistema) | Recupera los pacientes almacenados. |
| cargarCitas(SistemaCitas sistema) | Recupera las citas almacenadas. |

Si los archivos no existen, el programa puede crearlos automáticamente.

También utiliza manejo de excepciones para evitar que un problema relacionado con archivos finalice inesperadamente la aplicación.

---

## Clase Main

### Propósito

`Main` funciona como el punto de entrada del programa y controla la interacción con el usuario.

### Responsabilidades

- Crear el objeto `SistemaCitas`.
- Crear el objeto `GestorArchivos`.
- Cargar la información almacenada.
- Crear el administrador del sistema.
- Solicitar las credenciales.
- Validar el acceso.
- Mostrar el menú principal.
- Registrar doctores.
- Registrar pacientes.
- Crear citas.
- Validar datos incorrectos.
- Mantener el programa en ejecución hasta seleccionar la opción de salida.

### Métodos principales

| Método | Descripción |
|---|---|
| main(String[] args) | Punto de entrada de la aplicación. |
| registrarDoctor(...) | Solicita, valida y registra los datos de un doctor. |
| registrarPaciente(...) | Solicita, valida y registra los datos de un paciente. |
| crearCita(...) | Solicita y valida la información necesaria para registrar una cita. |

---

# Aplicación de programación orientada a objetos

## Abstracción

La clase `Persona` se definió como abstracta porque representa información común a doctores y pacientes y no necesita utilizarse directamente para crear objetos.

## Herencia

Las clases `Doctor` y `Paciente` heredan de `Persona`, reutilizando los atributos y métodos relacionados con el identificador y nombre completo.

## Encapsulamiento

Los atributos de las clases se mantienen protegidos o privados y se utilizan métodos para acceder o modificar la información cuando corresponde.

## Polimorfismo

Las clases que implementan `Persistible` pueden ser utilizadas por `GestorArchivos` mediante un parámetro común de tipo `Persistible`.

De esta forma, el mismo método de almacenamiento puede trabajar con distintos tipos de objetos.

## Asociación

La clase `Cita` contiene una referencia a un objeto `Doctor` y una referencia a un objeto `Paciente`.

Esto garantiza que cada cita esté relacionada directamente con el médico y el paciente correspondientes.

## Separación de responsabilidades

Cada clase tiene una función definida dentro de la aplicación.

`SistemaCitas` administra los objetos del dominio, mientras que `GestorArchivos` se encarga de la persistencia y `Main` controla la interacción con el usuario.

---

# Persistencia de información

La información se almacena mediante archivos CSV dentro de la carpeta:

```text
db/
```

Los archivos de datos no se publican en el repositorio de GitHub.

La carpeta contiene un archivo `.gitignore` para impedir que los registros generados durante la ejecución sean enviados al repositorio.

Cuando el programa inicia, verifica que la carpeta y los archivos necesarios existan.

Si alguno falta, la aplicación puede generarlo nuevamente.

Los datos existentes también son cargados al iniciar para conservar la información entre diferentes ejecuciones.

---

# Validaciones implementadas

El programa contempla validaciones para:

- Credenciales incorrectas.
- Identificadores vacíos.
- Identificadores duplicados.
- Nombres vacíos.
- Especialidad vacía.
- Motivo de cita vacío.
- Formato incorrecto de fecha y hora.
- Doctor inexistente.
- Paciente inexistente.
- Opciones incorrectas del menú.
- Errores relacionados con archivos.

Cuando ocurre un error controlado, el sistema muestra un mensaje y permite continuar utilizando la aplicación cuando corresponde.

---

# Control de versiones

El proyecto fue administrado utilizando Git y GitHub.

Se utilizaron las siguientes ramas:

```text
master
develop
alta_doctor
alta_paciente
crear_cita
persistencia_datos
validaciones_finales
fat_jar
```

`develop` fue utilizada como rama principal de integración durante el desarrollo.

Cada funcionalidad se implementó en una rama independiente y posteriormente se integró a `develop`, conservando la rama original.

La versión funcional final se publica en `master`.

---

# Versión ejecutable

La aplicación puede compilarse como un archivo JAR ejecutable mediante el script:

```text
build.sh
```

El archivo generado es:

```text
dist/SistemaCitasConsultorio.jar
```

Y puede ejecutarse mediante:

```bash
java -jar dist/SistemaCitasConsultorio.jar
```

Esto permite ejecutar la aplicación en sistemas compatibles que tengan Java instalado.
