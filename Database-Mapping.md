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
 
```
