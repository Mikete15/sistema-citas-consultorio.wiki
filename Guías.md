# Guías

## Requisitos

Para trabajar con el proyecto se requiere:

- Java Development Kit (JDK) 11.
- IntelliJ IDEA.
- Git.
- Sistema operativo compatible con Java.

## Descargar el proyecto

El repositorio se encuentra en GitHub:

```text
https://github.com/Mikete15/sistema-citas-consultorio
```

Puede clonarse mediante:

```bash
git clone https://github.com/Mikete15/sistema-citas-consultorio.git
```

## Compilar el programa

Desde la carpeta principal del proyecto ejecutar:

```bash
javac -d out src/consultorio/*.java
```

## Ejecutar el programa

Después de compilar:

```bash
java -cp out consultorio.Main
```

## Credenciales de acceso

Las credenciales utilizadas para probar la aplicación son:

```text
Identificador: admin
Contraseña: admin123
```

## Generar el JAR ejecutable

El proyecto contiene el archivo:

```text
build.sh
```

Primero se proporcionan permisos de ejecución:

```bash
chmod +x build.sh
```

Después se ejecuta:

```bash
./build.sh
```

Esto genera:

```text
dist/SistemaCitasConsultorio.jar
```

## Ejecutar el JAR

Para ejecutar la versión empaquetada:

```bash
java -jar dist/SistemaCitasConsultorio.jar
```

## Archivos de información

Los datos se almacenan en:

```text
db/doctores.csv
db/pacientes.csv
db/citas.csv
```

Estos archivos no se publican en GitHub.

Si la carpeta o los archivos no existen al iniciar el programa, la aplicación los crea automáticamente.

Al iniciar, también se cargan los datos almacenados anteriormente para conservar la información entre ejecuciones.

## Uso del sistema

Después de iniciar sesión se muestra el menú principal:

```text
1. Dar de alta doctor
2. Dar de alta paciente
3. Crear cita
4. Salir
```

### Registrar doctor

Se selecciona la opción 1 y se capturan:

- Identificador.
- Nombre completo.
- Especialidad.

### Registrar paciente

Se selecciona la opción 2 y se capturan:

- Identificador.
- Nombre completo.

### Crear cita

Se selecciona la opción 3 y se capturan:

- Identificador de la cita.
- Fecha y hora.
- Motivo.
- Identificador del doctor.
- Identificador del paciente.

El formato utilizado para la fecha y hora es:

```text
dd/MM/yyyy HH:mm
```

Antes de registrar la cita, el sistema verifica que el doctor y el paciente existan.

## Salir del sistema

Para finalizar correctamente la ejecución se selecciona:

```text
4. Salir
```