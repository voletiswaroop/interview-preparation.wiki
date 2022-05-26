- Create Chess board layout
- Promise polyfill
- Promise.all polyfill
- find sum of pair based on given number
- useState polyfill 
- SetInterval polyfill
- Array.flat polyfill
- Fibonacci numbers/series
- Return a list of elements that exist in both arrays
- Auto complete otp/passwords
- Memorize function
- Retry failure api based on given no.of times
- Write a function to validate date
- Generate array based on given number
- clearAllTimeout in JavaScript
- Reverse linked list
- Self increment function
- Find height of the Binary tree
- Triplet with targeted value
- Returns a list of elements that exist in both arrays
----------------------------------------------------------------------------------------------------------------------------------------
### Promise.all polypill code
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
`<input autocomplete="one-time-code" />`
----------------------------------------------------------------------------------------------------------------------------------------
### Generate array based on given number
```
function generateArray(num) {
  return Array(num).fill().map((_, i) => i + 1)
}
console.log(generateArray(3)) //[1, 2, 3]
```