### Promise.all polyfill
```
function customePromiseAll(data) {
  let dummy = [];
  let completedPromises = 0;
  return new Promise((reslove, reject) => {
    data.forEach((item, index) => {
      item.then(item => {
        dummy[index] = item;
        ++completedPromises
        if (completedPromises === data.length) {
          reslove(dummy)
        }
      }).catch((err) => {
        reject(err)
      })
    })
  })
}
customePromiseAll([Promise.resolve(3), Promise.resolve(2), Promise.resolve(6)])
customePromiseAll.then(data => {  console.log(data)  })
```
----------------------------------------------------------------------------------------------------------------------------------------
### Self Increment function without its property and using variable
```
const selfIncrement = function() {
  let x = 0;
  return function () {
    console.log(++x,'ds')
  }
}()
selfIncrement()
selfIncrement()
selfIncrement()
```
----------------------------------------------------------------------------------------------------------------------------------------
### Self Increment function with its property
```
const selfIncrement = function(){
   selfIncrement.n = selfIncrement.n || 0
   console.log( ++selfIncrement.n)
}
selfIncrement()
selfIncrement()
selfIncrement()
```
----------------------------------------------------------------------------------------------------------------------------------------
### Find height of the Binary tree
```
const heightTree = (root) => {
  if (root == null) return 0;
  return Math.max(root(root.left), root(root.right)) + 1;
};
```
----------------------------------------------------------------------------------------------------------------------------------------
### Tripplet with targeted value
```
function tripplet(arg, target) {
  let index, remaining;
  let sortData = arg.sort((a, b) => a - b);
  for (let i = 0; i < arg.length - 2; i++) {
    index = i + 1;
    remaining = arg.length - 1;
    console.log(index, remaining);
    while (index < remaining) {
      if (sortData[i] + sortData[index] + sortData[remaining] == target) {
        return sortData[i] + sortData[index] + sortData[remaining];
      }
    }
  }
}
tripplet([1, 2, 3, 4, 5, 6], 7);
```
----------------------------------------------------------------------------------------------------------------------------------------
### useState polyfill 
```
function useState(initialState) {
  let value = initialValue;
  function setState(nextValue) {
    value = nextValue;
  }
  return [value, setState];
}
```
----------------------------------------------------------------------------------------------------------------------------------------
### Array.flat polyfill
```
function customFlatArray(arr, depth) {
  const result = [];
  arr.forEach((item) => {
    if (Array.isArray(item) && depth > 0) {
      result.push(...customFlatArray(item, depth - 1));
    } else {
      result.push(item);
    }
  });
  return result;
}
console.log(customFlatArray([1, 2, [4, 5, [6, 7], 8], 9, 0], 2));
```
----------------------------------------------------------------------------------------------------------------------------------------
### Print Fibonacci numbers based on given number 
```
let fib = (n) => {
  if (n === 1) {
    return [0, 1]
  } else {
    let final = fib(n - 1);
    final.push(final[final.length - 1] + final[final.length - 2])
    return final
  }
}
console.log(fib(22)) // [0, 1, 1, 2, 3, 5]
```
----------------------------------------------------------------------------------------------------------------------------------------
### Returns a list of elements that exist in both arrays
```
const common_numbers = (a, b) => {
  const s = new Set(b);
  return [...new Set(a)].filter(x => s.has(x));
};
console.log(common_numbers([1, 2, 3, 5], [5, 4, 3, 2])); //[2, 3, 5]
```
----------------------------------------------------------------------------------------------------------------------------------------
### Auto complete OTP/passwords
```<input autocomplete="one-time-code" />```

----------------------------------------------------------------------------------------------------------------------------------------
### Generate array based on given number
```
function generateArray(num) {
  return Array(num).fill().map((_, i) => i + 1)
}
console.log(generateArray(3)) //[1, 2, 3]
```
----------------------------------------------------------------------------------------------------------------------------------------
### Write a function to validate date
```
const isValidateDate = (date) => {
  try {
  	new Date(date).toISOString();
  }catch(error){
  return false
  }
  return true
}
console.log(isValidateDate("15/12/1990")) // false
console.log(isValidateDate("12 Decemenber 1988")) //true
console.log(isValidateDate("12-15-1990")) // true
console.log(isValidateDate("12/15/1988")) // true
```
----------------------------------------------------------------------------------------------------------------------------------------
### Debounce
```
const debounceFun = (fun, delay) => {
  let debounceDelay;
  return function() {
    let context = this,
      args = arguments;
    clearTimeout(debounceDelay);
    debounceDelay = setTimeout(() => {
      fun.apply((context, args))
    }, delay)
  }
}
let extenstion = debounceFun(dummyFn, 2000)
```
----------------------------------------------------------------------------------------------------------------------------------------
### function to check given a string of braces(brackets) are balanced
```
function checkBraces(value) {
  let symbolMap = {
    ']': '[',
    '}': '{',
    ')': '('
  }
  const dummy = [];
  for (let i = 0; i < value.length; i++) {
    if (value[i] === '(' || value[i] === '{' || value[i] === '[') {
      dummy.push(value[i])
    } else if (dummy[dummy.length - 1] === symbolMap[value[i]]) {
      dummy.pop()
    } else {
      return false
    }
  }
  return dummy.length ? false : true

}

console.log(checkBraces('[{()}]'), '1');
console.log(checkBraces('[{}()]'), '2');
console.log(checkBraces('}[()]'), '3)');
console.log(checkBraces('[{)(}]'), '4');
console.log(checkBraces('[{}()'), '5');
console.log(checkBraces('[()]{}{[()()]()}'), '6');
console.log(checkBraces('[{{(})}]'), '7');
```
----------------------------------------------------------------------------------------------------------------------------------------
### Format a string?
- Based on the following conditions, format a given string:
  - Should accept only alphanumeric characters
  - Returns a string as a set of triplets
    - Display last two strings as a pair if the last string is one
```
function FormatString(s) {
  let formattedString = s.replace(/[^a-zA-Z0-9]/gi, '').match(/.{1,3}/g);
  let lastString = formattedString[formattedString.length - 1];
  let lastButOneString = formattedString[formattedString.length - 2];
  if (lastString.length === 1) {
    let getLastButOneStringLetter = lastButOneString.charAt(2)
    formattedString[formattedString.length - 2] = lastButOneString.slice(0, 2)
    formattedString[formattedString.length - 1] = getLastButOneStringLetter.concat(lastString)
  }
  return formattedString.join(' ')
}
console.log(FormatString('000 012-/3 212s*&^312s33w3f2d')) // "000 012 321 2s3 12s 33w 3f 2d"
```
----------------------------------------------------------------------------------------------------------------------------------------
### replaceAll in javascript?
```
const str = "welcome to front end interview tips" 
str.replace(/t/g,'a') or str.replaceAll('t','a')
```
----------------------------------------------------------------------------------------------------------------------------------------
            
### Skip elements in array using destructuring ?
```
const ary = ['test','test1','test2','test3','test4','test5','test6'];
const [,,...remaining] = ary
console.log(remaining)
```
----------------------------------------------------------------------------------------------------------------------------------------
            
### is Set case senstive - Yes 
```
Ex: const obj = new Set("Free fire")
    console.log(...obj) // "F", "r", "e", " ", "f", "i"
``` 
----------------------------------------------------------------------------------------------------------------------------------------

### Object deep clone in JS
```
JSON.parse(JSON.stringify(obj))
```
----------------------------------------------------------------------------------------------------------------------------------------
### output of given program
```
const p1 = new Promise((resolve, reject) => {
  console.log(1)
  resolve()
})
p1.then(() => {
  console.log(2)
})
console.log(3) // 1 3 2
```
----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 

----------------------------------------------------------------------------------------------------------------------------------------
### 
