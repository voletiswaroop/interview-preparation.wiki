### ES10+ properties
- array.flatMap()
- array.map()
- object.fromentries()
- String.trimstart()
- String.trimend()


### ES9+ properties
- Object rest properties: Rest properties for object destructuring assignment.
```
let { fname, lname, ...rest } = { fname: "Swaroop", lname: "Voleti", location: "Earth", type: "Human" };
fname; //"Swaroop"
rest; // {location: "Earth", type: "Human"}
```
- Object spread properties: Spread properties for object destructuring assignment.
```
let info = {fname, lname, ...rest};
info; // { fname: "Swaroop", lname: "Voleti", location: "Earth", type: "Human" }
```
- Promise prototype finally: Promise API is extended by an optional finally block which is called in any case (after the Promise is resolved or is rejected).
```
function testFinally() {
  return new Promise((resolve,reject) => resolve())
}

testFinally().then(() => console.debug("resolved")).finally(() => console.debug("finally"))
// resolved
// finally
```

### ES8+ properties
- Object.values(): Access all the values of our object without any complication.
```
const countries = {    BR: 'Brazil',    DE: 'Germany',    RO: 'Romania',    US: 'United States of America'};
Object.values(countries); // ['Brazil', 'Germany', 'Romania', 'United States of America']
```
- Object.entries(): Turn your object attribute in an array of attributes:
```
Object.entries(countries);  // [['BR', 'Brazil'], ['DE', 'Germany'], ['RO', 'Romania'], ['US','United States of America']]
```

### ES7+ properties
- Exponential Operator: `a ** b ** c : 3**3 // 27 , 3*3*3`
- string.padStart(): pads the current string with a given string (repeated, if needed)
`Ex: 6115.padStart(6,’X’) // XXXXXX6115`
- string.padEnd(): pads the current string with a given string (repeated, if needed)
`Ex: 9880.padEnd(6,’*’) // 9880******`

### ES6+ properties
- Template Literals
```
Ex: earlier es6:
let name = 'Your name is ' + first + ' ' + last + '.'
In Es6: var name = `Your name is ${first} ${last}.`
```
- Multi-line Strings:

```
Ex: earlier es6:
var fourAgreements = 'You have the right to be you.\n\
You can only be you when you do your best.'
In Es6:
var fourAgreements = `You have the right to be you.
You can only be you when you do your best.`
```
- Arrow functions
- Spread operator
- Let and Const
- Classes
- Promises

### ES5+ properties
- "use strict": It helps you to write cleaner code, like preventing you from using undeclared variables.
- Array.indexOf()
- String.trim()
- Array.map()
- Array.forEach()
- Array.filter()
- JSON.parse()
- JSON.stringify()