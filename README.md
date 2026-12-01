# LoginComponente

## Introducción

LoginComponente es una herramienta desarrollada en JavaFX que permite incorporar un sistema de autenticación de usuarios a aplicaciones de escritorio. La comprobación de las credenciales se realiza mediante una conexión con una base de datos MySQL, tanto si está alojada en un servidor local como remoto.

Su objetivo es facilitar la implementación de un inicio de sesión sin necesidad de desarrollar todo el sistema de autenticación desde cero.

El componente dispone de una interfaz dividida en dos secciones:

- **Iniciar sesión:** permite introducir el nombre de usuario y la contraseña para verificar si los datos coinciden con los almacenados en la base de datos.
- **Configuración:** permite establecer los parámetros necesarios para conectarse a MySQL, como la dirección del servidor, el puerto, el nombre de la base de datos, las credenciales y los nombres de la tabla y sus columnas. También incluye una comprobación de conexión antes de guardar los cambios.

Los parámetros de conexión quedan almacenados en el archivo `logincomponente.properties`. De esta forma, es posible cambiar la base de datos utilizada sin tener que modificar ni recompilar el código.

Para saber si la autenticación se ha realizado correctamente, la aplicación principal puede consultar la propiedad `LoginComponente.isValidated` o utilizar el método `LoginComponente.isValidado()`.

## Estructura del proyecto

El proyecto contiene los siguientes archivos y directorios:

| Elemento | Función |
|---|---|
| `logincomponente.jar` | Contiene las clases del paquete `logincomponente` y el archivo de interfaz `Login.fxml`. |
| `lib/mysql-connector-j-9.4.0.jar` | Biblioteca necesaria para establecer conexiones JDBC con MySQL. |
| `src/` | Incluye los archivos con el código fuente del componente. |
| `ejemplo/EjemploApp.java` | Clase de demostración que enseña cómo incorporar el login a otra aplicación JavaFX. |
| `doc/` | Carpeta que almacena la documentación generada con Javadoc. |
| `tests/` | Contiene las clases destinadas a realizar las pruebas unitarias. |

Si se necesita consultar el contenido interno del archivo JAR, se puede extraer mediante este comando:

`jar xf logincomponente.jar`

## Requisitos para utilizarlo

Antes de incorporar el componente a un proyecto, hay que tener instalados los siguientes elementos:

- **Entorno de desarrollo:** se utiliza JDK 21 para compilar el proyecto, generando bytecode compatible con Java 17 mediante `--release 17`.
- **Versión de Java:** para ejecutar el componente es necesario Java 17 o una versión posterior.
- **JavaFX:** se requiere JavaFX 17 o superior.
- **Módulos necesarios:** `javafx.base`, `javafx.graphics`, `javafx.controls` y `javafx.fxml`.
- **Librerías estándar:** utiliza `java.sql` para las operaciones con la base de datos, además de `java.nio.file` y `java.util.Properties` para gestionar archivos y configuraciones.
- **Conector MySQL:** se necesita MySQL Connector/J, incluido en `lib/mysql-connector-j-9.4.0.jar`. El archivo JAR ya contiene una referencia a esta biblioteca, por lo que debe mantenerse la carpeta `lib` junto al componente. Como alternativa, se puede añadir directamente al classpath.
- **Sistema de base de datos:** debe existir un servidor MySQL o MariaDB con una tabla que contenga los campos de usuario y contraseña. La cuenta utilizada para conectarse necesita permisos de lectura (`SELECT`) sobre dicha tabla.

## Incorporación a una aplicación

Para utilizar LoginComponente en otro proyecto JavaFX hay que seguir estos pasos:

**1. Añadir las bibliotecas**

Incorpora `logincomponente.jar` y el conector JDBC de MySQL a las dependencias del proyecto.

Si trabajas con NetBeans, puedes hacerlo desde:

`Properties → Libraries → Classpath → Add JAR/Folder`

**2. Inicializar el sistema de autenticación**

Desde el método `start` de la aplicación se puede escuchar el cambio de estado del login. Cuando las credenciales sean correctas, se cerrará la ventana de autenticación.

Ejemplo de implementación:

```java
import logincomponente.LoginComponente;

LoginComponente.isValidated.addListener((obs, antes, validado) -> {
    if (validado) {
        // Abrir la ventana principal de la aplicación
        LoginComponente.login_stage.close();
    }
});

new LoginComponente().login();
```

**3. Configurar la conexión**

En el primer inicio se debe acceder a la pestaña **Configuración** e introducir los datos correspondientes al servidor y a la tabla que se utilizará.

Una vez completados los campos, hay que pulsar el botón **Comprobar conexión y guardar**.

La configuración se almacena automáticamente en `logincomponente.properties`, dentro del directorio de trabajo de la aplicación. Cuando se utiliza NetBeans, normalmente corresponde a la carpeta principal del proyecto.

### Funciones disponibles en la clase LoginComponente

La clase principal ofrece varios métodos y propiedades públicas para controlar el funcionamiento del componente:

| Elemento | Utilidad |
|---|---|
| `login()` | Abre la ventana de autenticación utilizando la configuración predeterminada. |
| `login(Path archivo)` | Permite iniciar el login indicando una ruta concreta para el archivo de configuración. |
| `isValidated` | Propiedad de tipo `BooleanProperty` que indica si el usuario ha superado la autenticación. |
| `isValidado()` | Permite consultar el estado actual de la validación. |
| `usuario` / `getUsuario()` | Permite obtener el nombre del usuario que ha iniciado sesión correctamente. |
| `login_stage` | Referencia a la ventana de autenticación, que puede cerrarse desde la aplicación que utiliza el componente. |

### Personalización mediante propiedades

Los datos necesarios para conectar con MySQL se guardan en un archivo llamado `logincomponente.properties`.

Este archivo se genera desde la propia interfaz, aunque también es posible crearlo manualmente utilizando una estructura como la siguiente:

```properties
host=localhost
puerto=3306
baseDatos=employees
usuarioBd=root
passwordBd=Root123!
tabla=employees
campoUsuario=first_name
campoPassword=last_name
```

Hay que tener en cuenta que la contraseña de acceso a MySQL se almacena sin cifrar. Por seguridad, se recomienda utilizar una cuenta con permisos limitados, preferiblemente de solo lectura sobre la tabla de usuarios.

## Aplicación de demostración

Dentro del directorio `ejemplo/` se encuentra `EjemploApp.java`, una aplicación sencilla que permite comprobar el funcionamiento del componente.

Su comportamiento consiste en mostrar la ventana de login y, una vez que el usuario se identifica correctamente, abrir una nueva ventana de bienvenida.

Para compilar y ejecutar el ejemplo desde la carpeta principal del proyecto, hay que tener definida la variable `$FX` con la ruta de las bibliotecas del JavaFX SDK.

Comandos de compilación y ejecución:

```bash
javac --module-path $FX --add-modules javafx.controls,javafx.fxml \
     -cp logincomponente.jar -sourcepath ejemplo -d ejemplo ejemplo/EjemploApp.java

java --module-path $FX --add-modules javafx.controls,javafx.fxml \
     -cp logincomponente.jar:ejemplo EjemploApp
```

En sistemas Windows, hay que sustituir los dos puntos (`:`) del classpath por punto y coma (`;`).

## Documentación del código

El proyecto incluye documentación técnica generada mediante Javadoc, donde se pueden consultar las clases, sus métodos y la información necesaria para utilizarlos.

Los archivos se encuentran dentro de la carpeta `doc/`. Para acceder a la documentación, basta con abrir el archivo `doc/index.html` en un navegador.

## Comprobaciones y pruebas unitarias

Para verificar que el componente funciona correctamente se han preparado diferentes pruebas utilizando **JUnit 4.10**. Se necesita el archivo `junit-4.10.jar`, que ya incorpora Hamcrest.

Las pruebas se distribuyen en tres clases:

| Clase de prueba | Aspectos que verifica |
|---|---|
| `ConfiguracionTest` | Comprueba los valores iniciales, la construcción de la URL JDBC, la lectura y escritura de propiedades, la detección de datos incorrectos y la prevención de inyección SQL. |
| `MySQLTest` | Revisa las consultas generadas, el tratamiento de resultados vacíos y la autenticación de usuarios existentes y no registrados. |
| `LoginComponenteTest` | Verifica que se pueda acceder al estado público del login y que los cambios se comuniquen correctamente a los listeners. |

En el caso de `MySQLTest`, las pruebas que comprueban la autenticación necesitan la base de datos de ejemplo [employees](https://github.com/datacharmer/test_db) y un archivo `logincomponente.properties` correctamente configurado en el directorio desde el que se ejecutan.

Si no se consigue establecer conexión con la base de datos, esas pruebas se omiten. Las demás pueden ejecutarse sin disponer de un servidor MySQL.

Para compilar los tests:

```bash
javac --module-path $FX --add-modules javafx.controls,javafx.fxml \
     -cp logincomponente.jar:junit-4.10.jar -sourcepath tests -d test-bin tests/logincomponente/*.java
```

Para ejecutarlos:

```bash
java --module-path $FX --add-modules javafx.controls,javafx.fxml \
     -cp logincomponente.jar:junit-4.10.jar:test-bin org.junit.runner.JUnitCore \
     logincomponente.ConfiguracionTest logincomponente.MySQLTest logincomponente.LoginComponenteTest
```

## Autor

Aridane García Alemán