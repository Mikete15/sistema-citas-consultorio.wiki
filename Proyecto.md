# Proyecto

## Arquitectura del sistema

La aplicación fue diseñada utilizando programación orientada a objetos para separar las responsabilidades de cada componente.

### Persona

Clase abstracta que contiene los atributos comunes de doctores y pacientes:

- id
- nombreCompleto

Sirve como clase base para Doctor y Paciente.

### Doctor

Hereda de Persona y agrega el atributo:

- especialidad

También implementa la interfaz Persistible para convertir su información a formato CSV.

### Paciente

Hereda de Persona y representa a los pacientes registrados en el consultorio.

Implementa Persistible para almacenar sus datos en formato CSV.

### Cita

Representa una cita médica.

Contiene:

- Identificador.
- Fecha y hora.
- Motivo.
- Doctor.
- Paciente.

Cada cita queda relacionada directamente con un objeto Doctor y un objeto Paciente.

### Administrador

Contiene las credenciales utilizadas para controlar el acceso a la aplicación.

Permite validar un identificador y una contraseña antes de mostrar el menú principal.

### SistemaCitas

Administra las colecciones de:

- Doctores.
- Pacientes.
- Citas.
- Administradores.

También permite buscar doctores, pacientes y citas mediante su identificador.

### GestorArchivos

Se encarga de la persistencia de información.

Sus responsabilidades incluyen:

- Crear la carpeta y archivos de datos cuando no existen.
- Guardar objetos en archivos CSV.
- Cargar doctores.
- Cargar pacientes.
- Cargar citas.
- Manejar errores relacionados con archivos.

### Persistible

Interfaz que define el método:

```java
String toCSV();