# Patrones creacionales
Los patrones de diseño de creación están basados en la creación de nuevos objetos que de manera controlada nos ayuda a resolver un problema; dicho de otra manera son los que nos facilitan la creación de nuevos objetos de tal forma que su creación pueda ser desacoplada de la implementación de nuestra aplicación.
## Factory
### Nivel de aplicación
Clases
### Definición
Este patrón define una interfaz para crear un objeto, pero permite que las subclases decidan qué clase instanciar; básicamente tenemos una clase genérica que delega la instancia a las subclases mediante un constructor virtual.
### Cuando utilizarlo
Cuando se necesita administrar colecciones de objetos que son diferentes pero que tienen propiedades o características muy parecidas.
### Beneficios
* Cumple con el principio de responsabilidad única
* Cumple con el principio de abierto/cerrado
### Desventajas
* El código puede volverse confuso al instanciar muchos tipos de subclases
### Estructura
![](https://lh3.googleusercontent.com/b21cw822kt5ZURFAJpleihQgisZ8pPVHWQa_ySwpj5Y2wLNzGYJ1-GvKbEdv-sMv-sd53bDuXLrRQJQ6vFxSabugKlK-5ci3B2AlR71J2OEKj6L12dc)
### Ejemplo
Lenguaje escogido: Javascript

En este ejemplo seremos dueños de una tienda de vehículos de todo tipo, en nuestro inventario tenemos por ahora:
* Bicicleta -> 2 ruedas, manual
* Motocicletas -> 2 ruedas, combustión
* Autos -> 4 ruedas, combustión
* Auto eléctrico -> 4 ruedas, eléctrico

Como todos son vehículos creamos una clase Vehicle de la que hereden las demás subclases:

```Javascript
//Vehicle
class Vehicle {
 constructor (wheeler, type, motor){
   this._wheeler = wheeler;
   this._type = type;
   this._motor = motor;
 }
 get wheeler(){
   return this._wheeler;
 }
 get type(){
  return this._type; 
 }
 get motor(){
  return this._motor; 
 }
 description(){
   return `Tengo ${this.wheeler} ruedas, un motor de tipo ${this.motor} y soy un ${this.type}`;
 }
}
```
```Javascript
//Bike
class Bike extends Vehicle{
  constructor() {
    super(2, 'Bicicleta', 'manual');
  }
}

//Motorcycle
class Motorcycle extends Vehicle{
  constructor() {
    super(2, 'Motocicleta', 'combustion');
  }
}

//Car
class Car extends Vehicle{
  constructor() {
    super(4, 'Auto', 'combustion');
  }
}

//Electric Car
class ElectricCar extends Vehicle{
  constructor() {
    super(6, 'Auto eléctrico', 'electric');
  }
}

import { Bike, Motorcycle, Car, ElectricCar}
```
Ahora crearemos la clases que nos permita instanciar cada vehículo, dependiendo de los parámetros enviados.

```Javascript
import { Bike, Motorcycle, Car, ElectricCar } from "./Vehicle";

class VehicleFactory {
  createVehicle(wheeler, motor){
    if(wheeler === 2 && motor === 'manual') {
      return new Bike();
    }
    
    if(wheeler === 2 && motor === 'combustion') {
      return new Motorcycle();
    }
    
    if(wheeler === 4 && motor === 'combustion') {
      return new Car();
    }
    
    if(wheeler === 4 && motor === 'electric') {
      return new ElectricCar();
    }
    
    console.log('Error')
  }
}
```
## Abstract Factory
### Nivel de aplicación
Objetos

### Definición
Este patrón crea diferentes familias de objetos, por lo que podemos considerarlo como un super-factory; dado que implementa uno o varios Factory.

### Cuando utilizarlo
Se recomienda su uso cuando existen varias familias de objetos, nos podemos dar cuenta por que estaremos creando varios grupos del patrón Factory.

### Beneficios
* Cumple con el principio de responsabilidad única
* Se pueden desarrollar interfaces más pequeñas o segmentadas.
* Se cumple el principio abierto/cerrado

### Desventajas
* El mantenimiento del código puede volverse muy complicado ya que se introducen muchas nuevas interfaces y clases junto con el patrón.

### Estructura

![](https://lh5.googleusercontent.com/C9plgsRJaiC2bF98ngyS1qew3FJLaSAQbJ4O8fKsTcKnzkHm1Fsf_5N3ewrpRQNx_G0EzZIxpDdpve9GQ7ZyeW5OR-Y9sunUF0hCoBI3JD8cMvIQcwA)

### Ejemplo
Lenguaje escogido: Javascript

Volvemos a nuestra tienda de vehículos, en esta ocasión vamos a vender motos y autos y los vamos a dividir de esta manera:
Autos
* Sedan
* Deportivo
* Camioneta
* Clásico
Motos
* Deportiva
* Motoneta
* Clásica
* Cuadrón 

Como vimos hemos dividido a los vehículos en 2 familias los autos y las motos, lo que haces es seguir el patrón Factory dentro de cada familia resultando MotoFactory y CarFactory; luego creamos un Factory para crear vehículos de cada familia obteniendo VehicleAbstractFactory.

```Javascript
///Vehículos
class Vehicle {
  constructor(type, model) {
    this._model = model;
    this._type = type;
  }
  get model(){
    return this._model;
  }
  get type(){
    return this._type;
  }
  description(){
    return `Soy un ${this.type} de clase ${this.model}`
  } 
}

export default Vehicle;
```

```Javascript
///Auto
import Vehicle from "./Vehicle";

class CarType1 extends Vehicle {
  constructor() {
    super("auto", "sedan");
  }
}

class CarType2 extends Vehicle {
  constructor() {
    super("auto", "deportivo");
  }
}

class CarType3 extends Vehicle {
  constructor() {
    super("auto", "camioneta");
  }
}

class CarType4 extends Vehicle {
  constructor() {
    super("auto", "clasico");
  }
}

export { CarType1, CarType2, CarType3, CarType4 };
```

```Javascript
///Motos
import Vehicle from "./Vehicle";

class MotoType1 extends Vehicle {
  constructor() {
    super("moto", "deportiva");
  }
}

class MotoType2 extends Vehicle {
  constructor() {
    super("moto", "motoneta");
  }
}

class MotoType3 extends Vehicle {
  constructor() {
    super("moto", "clasica");
  }
}

class MotoType4 extends Vehicle {
  constructor() {
    super("moto", "cuadron");
  }
}

export { MotoType1, MotoType2, MotoType3, MotoType4 };
```

```Javascript
///Factory para autos
import { CarType1, CarType2, CarType3, CarType4 } from "./Car";

class CarFactory {
  create(model) {
    switch (model) {
      case "sedan":
        return new CarType1();
      case "deportivo":
        return new CarType2();
      case "camioneta":
        return new CarType3();
      case "clasico":
        return new CarType4();
      default:
        console.log("Modelo no encontrado ", model);
        break;
    }
  }
}

export default CarFactory;
```

```Javascript
///Factory para motos
import { MotoType1, MotoType2, MotoType3, MotoType4 } from "./Moto";

class MotoFactory {
  create(model) {
    switch (model) {
      case "deportiva":
        return new MotoType1();
      case "motoneta":
        return new MotoType2();
      case "clasica":
        return new MotoType3();
      case "cuadron":
        return new MotoType4();
      default:
        console.log("Modelo no encontrado ", model);
        break;
    }
  }
}

export default MotorcycleFactory;
```

```Javascript
///Factory para todas las familias de vehículos
import CarFactory from "./CarFactory";
import MotoFactory from "./MotoFactory";

class VehicleAbstractFactory {
  createType(type) {
    if (type === "auto") {
      return new CarFactory();
    } else if (type === "moto") {
      return new MotoFactory();
    } else {
      console.log("Error type");
    }
  }
}

export default VehicleAbstractFactory;
```