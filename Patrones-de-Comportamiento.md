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
Objeto

### Definición
Strategy es un patrón de diseño de comportamiento que te permite definir una familia de algoritmos, colocar cada uno de ellos en una clase separada y hacer sus objetos intercambiables.

### Cuando utilizarlo
Cuando ser quiera utilizar distintas variantes de un algoritmo dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución.  O cuando tengas muchas clases similares que sólo se diferencien en la forma en que ejecutan cierto comportamiento.

### Beneficios
* Intercambiar algoritmos usados dentro de un objeto durante el tiempo de ejecución
* Aislar los detalles de implementación de un algoritmo del código que lo utiliza
* Sustituyes la herencia por composición

### Desventajas
* Los clientes deben conocer las diferencias entre estrategias para poder seleccionar la adecuada
* Si sólo tienes un par de algoritmos que raramente cambian, no hay una razón real para complicar el programa en exceso con nuevas clases e interfaces que vengan con el patrón

### Estructura
![](https://refactoring.guru/images/patterns/diagrams/strategy/structure.png)

### Ejemplo
Lenguaje escogido: Dart

Bienvenido al año 1987 Capcom ha lanzado un juego llamado Street Fighter les ha ido medianamente bien así que quieren sacar la secuela. En esta nueva versión el personaje puede tener cuatro movimientos: patear, golpear, esquivar y saltar. Todos los personajes tienen los movimientos de esquivar y golpear pero patear y saltar son opcionales. Tu como viajero en el tiempo que ya sabe sobre programación orientada a objetos y patrones de diseño has sido contratado para programar el comportamiento de los personajes. El primer instinto es crear la clase Fighter y que el resto de personajes hereden de Fighter.

¿Mmm, pero qué pasa si un personaje no realiza un movimiento de salto? Todavía hereda el comportamiento de salto de la superclase. Aunque puede anular el salto para no hacer nada en ese caso. Pero es posible que tenga que hacerlo para muchas clases existentes y ocuparse de eso también para las clases futuras. Esto también dificultaría el mantenimiento. Entonces no podemos usar la herencia aquí. 

Por suerte eres todo un pro de los patrones de diseño vienes del siglo XXI cuando ya se han resuelto muchos de estos problemas, así que puedes aplicar el patrón de Strategy. Lo primero es identificar los comportamientos que puedan variar entre diferentes clases en el futuro y separarlos. En nuestro caso saltar y patear tendremos que sacarlos de Fighter y crear un nuevo conjunto de clases para representar cada comportamiento.

La clase Fighter ahora delegará su comportamiento de patadas y saltos en lugar de utilizar los métodos de patadas y saltos definidos en la clase Fighter o su subclases.

```Dart
///Peleador Génerico
abstract class Fighter {
  KickBehavior kickBehavior;
  JumpBehavior jumpBehavior;

  Fighter(this.kickBehavior, this.jumpBehavior);

  setKickStrategy(KickBehavior kickBehavior){
    this.kickBehavior = kickBehavior;
  }
  
  setJumpStrategy(JumpBehavior jumpBehavior){
    this.jumpBehavior = jumpBehavior;
  }

  void kick() {
    kickBehavior.kick();
  }

  void jump() {
    jumpBehavior.jump();
  }

  void display();

  void dodge() {
    print("Esquiva");
  }

  void punch() {
    print("Golpea");
  }
}
```

```Dart
///Comportamiento de patada

abstract class KickBehavior {
   void kick();
}

class LightningKick implements KickBehavior {
    @override
    void kick() {
        print ("Hadouken")
    }
}

class TornadoKick implements KickBehavior {
    @override
    void kick(){
        print ("Tatsumaki Senpuu Kyaku")
    }
}
```

```Dart
///Comportamiento del salto

abstract class JumpBehavior{
   void kick();
}

class OneJump implements JumpBehavior{
    @override
    void jump() {
        print ("Shoryuken")
    }
}

class DoubleJump implements JumpBehavior{
    @override
    void jump(){
        print ("Shinkuu Hadouken")
    }
}
```

```Dart
///Luchador Ryu

class Ryu extends Fighter {
   Ryu (KickBehavior kickBehavior, JumpBehavior jumpBehavior) : 
      super(kickBehavior, jumpBehavior);

   @override
   void display(){
      print("¡Debes vencer a mi Puño del Dragón para tener una oportunidad!")
   }

   @override
   void dodge(){}
}
```
```Dart
///Luchador Ken

class ken extends Fighter {
   Ken (KickBehavior kickBehavior, JumpBehavior jumpBehavior) : 
      super(kickBehavior, jumpBehavior);

   @override
   void display(){
      print("¡Atácame si te atreves, te aplastaré!")
   }

   @override
   void dodge(){}
}
```

```Dart
///Implementar

main(){

   JumpBehavior oneJump = OneJump();
   JumpBehavior dobleJump = DobleJump();
   KickBehavior lightningKick = LightningKick();
   KickBehavior tornadoKick = TornadoKick();

   Fighter ryu = Ryu(tornadoKick, oneJump);
   ryu.display();

   ryu.punch();
   ryu.kick();
   ryu.jump();

   ryu.setJumpStrategy(DobleJump);
   ryu.setKickStrategy(lightningKick);
   
   ryu.dodge();
   ryu.kick();
   ryu.jump();
}
```

