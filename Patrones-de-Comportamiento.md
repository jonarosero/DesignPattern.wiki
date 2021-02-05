# Patrones de comportamiento

Los patrones de diseño de comportamiento mejoran la comunicación y responsabilidad entre objetos, nos ayudan a que se tenga toda la información sincronizada.

## Chain of responsibility
### Nivel de aplicación
Objeto

### Definición
Chain of Responsability es un patrón de diseño de comportamiento que permite pasar solicitudes a lo largo de una cadena de manejadores. Al recibir una solicitud, cada manejador decide procesar la solicitud o pasarla al siguiente controlador de la cadena.

### Cuando utilizarlo
Cuando un proceso basado en pasos, que tenemos que ir añadiendo verificaciones y cada vez que aumenta la funcionalidad el código empieza a estar plagado de ifs. 

### Beneficios
* Se maneja el orden en el que se ejecutan los pasos de manera dinámica
* Se aplica el principio de responsabilidad única
* Se aplica el principio de abierto/cerrado

### Desventajas
* No se garantiza que una solicitud pueda ser atendida ya que puede que la cadena no tenga un objeto que pueda atender la petición.

### Estructura
![](https://lh6.googleusercontent.com/-3NnctckTzla7TA0IA8Be-AbBu0GJLNWMAyNV8DTowXkvpIxOtGh7vp2DXuYvgzVY0Xg1HE_e-R23dmur2jU0OADeQGrc48oI4xHxlCuJlFrfxvll1M)

### Ejemplo
Lenguaje escogido: Dart
Hora de implementar este patrón, vamos a usar para este ejemplo el flujo de trabajo para un registra personalizado en la aplicación. Tendremos 3 niveles de registro:

* Depuración
* Información
* Error

En este caso, nuestra solicitud es un mensaje de registro con su contenido y nivel de registro. Nuestros controladores: registradores de depuración, información y errores con su lógica personalizada. Para implementar el flujo de trabajo deseado, podríamos vincular los registradores en el siguiente orden: Depurar -> Información -> Error. Si el nivel de registro del registrador es menor o igual que el definido en el mensaje, el mensaje debe registrarse.

```Dart
enum LogLevel {
  None,
  Info,
  Debug,
  Warning,
  Error,
  FunctionalMessage,
  FunctionalError,
}

abstract class Logger {
  Set<LogLevel> levels;
  Logger _next;

  Logger(this.levels);

  bool get universal => levels.containsAll(LogLevel.values);
  void set next(Logger nextLogger) => _next = nextLogger;

  void addLevel(LogLevel level) => levels.add(level);

  void log(LogLevel level, String msg) {
    if (levels.contains(level) || universal) {
      write_message(msg);
    } 
    _next?.log(level, msg);
  }

  void write_message(String msg);
}

class ConsoleLogger extends Logger {
  ConsoleLogger(Set<LogLevel> levels) : super(levels);
  void write_message(String msg) => print("[Console]: $msg");
}

class EmailLogger extends Logger {
  EmailLogger(Set<LogLevel> levels) : super(levels);
  void write_message(String msg) => print("[Email]: $msg");
}

class FileLogger extends Logger {
  FileLogger(Set<LogLevel> levels) : super(levels);
  void write_message(String msg) => print("[File]: $msg");
}
```

## Strategy
### Nivel de aplicación
### Definición
### Cuando utilizarlo
### Beneficios
### Desventajas
### Estructura
### Ejemplo
Lenguaje escogido: Dart

