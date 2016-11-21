Database Mapping
* Model --> DB Structure
* Model + DB  --> DB Delta Structure (migration script)
* Define type mapping  

```javascript
function add (a, b) {  
  return a + b
}

add(4, 5)

function Car (opts) {  
  this.name = opts.name
}

const LightningMcQueen = new Car({name: 'Lightning McQueen'}) 

function Car (opts) {  
  this.name = opts.name
}

const LightningMcQueen = new Car({name: 'Lightning McQueen'})  
const SallyCarrera = new Car({name: 'Sally Carrera'})  
const Mater = new Car({name: 'Mater'})  


function Engine (power) {  
  this.power = power
}
function Car (opts) {  
  this.name = opts.name
  this.engine = new Engine(opts.power)
}
let LightningMcQueen = new Car({name: 'Lightning McQueen', power: 900})  
let SallyCarrera = new Car({name: 'Sally Carrera', power: 500})  
let Mater = new Car({name: 'Mater', power: 100})  

Mater = undefined;
 
```
