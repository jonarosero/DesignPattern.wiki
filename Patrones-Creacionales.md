# Patrones creacionales
Los patrones de diseño de creación están basados en la creación de nuevos objetos que de manera controlada nos ayuda a resolver un problema; dicho de otra manera son los que nos facilitan la creación de nuevos objetos de tal forma que su creación pueda ser desacoplada de la implementación de nuestra aplicación.
## Factory
### Definición
Este patrón define una interfaz para crear un objeto, pero permite que las subclases decidan qué clase instanciar; básicamente tenemos una clase genérica que delega la instancia a las subclases mediante un constructor virtual.
### Cuando Utilizarlo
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