### Working of Javascript & Execution context.

- Javascript is a synchronous single threaded language, because it can execute one command at a time in a specific order.
#### Execution context 
- Two components:
  - Memory/Variable Environment - Key value pairs, variable & it’s value(defined & value. Later discussed).
  - Code/Thread of Execution - Whole javascript code execution takes place here.
#### Global Execution 
- Global Execution context of javascript is created in two phases:
  - Memory creation phase: variables were allocated with undefined & functions get their code copied inside the memory execution phase.
  - Code execution phase: Javascript code is executed line by line. And variables in memory components get their values & functions(mini program) creates their own execution context inside the call stack
#### Call Stack: 
- Manages the creation, deletions & the control of execution context using call stack. Call stack pushes the execution contexts one by one & pops a particular execution context when return statement is executed. In this way call stack makes javascript working smooth.

----------------------------------------------------------------------------------------------------------------------------------------
### Why JavaScript is famous?
- JavaScript is the only native language to web browser.
- JavaScript can be used in web development, in server applications, mobile application development, in gaming, Machine learning etc.

----------------------------------------------------------------------------------------------------------------------------------------
### How JS engine work
- To run JS application we require JS engine which is available in all javascript runtime environments 
`Code -> Parsing -> Compilation -> Execution`
#### Parsing:
- It converts JS code into AST tokens
#### Compiler:
- It basically compiles the code before even code executing.
- It generates new code that is optimised, so it improve performance and code is fast
- Its more efficiency 
- Compiler optimization techniques
-- Inlining
-- Copy elision
-- It eliminates unnecessary copying of objects
-- Inline caching

#### Interpreter:
- It executes the code line by line, it doesn’t know what will happen in the next line.
- Its faster than compiler

- Js behaves like both interpreter n compiler lang, its completely depends on the jS engine
- JS engine initially using Interpreter but now most of the modern browsers using both together that mix it as Just in compile lang
Few js engines use: AOT - ahead of time compilation.

#### Execution:
- Execution can’t be done without memory heap and call-stack
- Memory heap
  - Memory collector (all the variables and functions allocation memory)
  - Garbage collector
    - It tries to sweep the not been used or settimeouts by using Mark & Sweep algorithm
    - Mark & Sweep: After clearing, it shifts all the remaining objects and creates a single chunk of free memory space, however it takes good amount of time bcaz it has to go through multiple times

----------------------------------------------------------------------------------------------------------------------------------------
### Array Methods in Javascript?
- push() :- We use this to add an element at the end of an array.
- pop() :-  We use this to remove the last element of an array.
- shift() :- We use this to remove the first element of an array.
- unshift() :- We use this to add an element at the begining of an array.
- join() :- We use this to concatenate or join all the elements in the array into one string. We can use our preferred connectors inside the ' '  single quotes.
- sort() :- We use this to sort the elements of an array
- indexOf() :- We use this to find the index of an element in an array
- reverse() :- We use this to reverse the elements in an array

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

### Deep clone obj in JS
```
JSON.parse(JSON.stringify(obj))
```
----------------------------------------------------------------------------------------------------------------------------------------

### Function Currying ?
Currying is when a function, rather than taking all arguments at once, takes the first one and returns a new function, which then takes the second 
one and returns a new function, and so on until all arguments are completed.

#### Uses of Function Currying:
- It helps us to avoid passing the same variable again and again.
- It separates our function into several smaller functions, each of which can handle a single duty. This ensures that our function is error-free 
and free of side effects.
- It is used in functional programming to create a higher-order function.
- It is extremely useful in event handling.
----------------------------------------------------------------------------------------------------------------------------------------

### Repeat a string in js?
```
const str = "hello"
str.repeat(3) // hello hello hello
```
----------------------------------------------------------------------------------------------------------------------------------------

### Web 1.0, Web 2.0 and Web 3.0?
- Web 1.0 was all about reading, and getting information. 
- Web 2.0 was all about reading, writing, and creating. 
- Web 3.0 is all about reading, writing and owning.
----------------------------------------------------------------------------------------------------------------------------------------

### Create custom Promise?
Custom promise can be create using async.
Adding 'async' turns the return type into promise
```
const customPromise = async () => return data
customPromise.then(result => console.log(result)) // data
```
----------------------------------------------------------------------------------------------------------------------------------------

### What is reduce function?
- The reduce() method executes a reducer function for array element. The reduce() method returns a single value: the function's accumulated result. The reduce() method does not execute the function for empty array elements. The reduce() method does not change the original array.
```
syntax: array.reduce(function(total, currentValue, currentIndex, arr), initialValue)
```
----------------------------------------------------------------------------------------------------------------------------------------
            
### What is forEach function?

- The forEach() method is used to execute the same code on every element in an array and will not create array with the result.
----------------------------------------------------------------------------------------------------------------------------------------
### What is Map function?

- The map() method is used to execute the same code on every element in an array returns a new array with the updated elements.
----------------------------------------------------------------------------------------------------------------------------------------
### ForEach vs Map vs Filter?

- The filter() method checks every element in an array to see if it meets a condition and returns a new array with the elements.
- The map() method is used to execute the same code on every element in an array returns a new array with the updated elements.
- The forEach() method is used to execute the same code on every element in an array and will not create array with the result.
----------------------------------------------------------------------------------------------------------------------------------------
### ForEach vs for loop ?

|For Loop	|forEach Loop|
| ------------- | ------------- |
| It is one of the original ways of iterating over an array.	|It is a newer way with lesser code to iterate over an array.|
|It is faster in performance.	|It is slower than the traditional loop in performance.|
|The break statement can be used to come out from the loop.	|The break statement cannot be used because of the callback function.|
|The parameters are the iterator, counter, and incrementor.	|The parameters are the iterator, index of item, and array to iterate.|
|It works with the await keyword.	|The await keyword cannot be used due to the callback function. It may lead to incorrect output.|
----------------------------------------------------------------------------------------------------------------------------------------
### for vs for in vs for as ?

For: help us to get only the value.
For-in: help us to get both value and key

```
Ex: var twoSum = function(nums, target) {
    let final = []
      for (let k in nums) {
        let i = parseInt(k)
        if (nums[i] + nums[i + 1] === target) {
        final.push(i, i + 1)
        }
      }
      return final;
};
```
----------------------------------------------------------------------------------------------------------------------------------------

### Arguments vs Rest in functions
- Arguments type of array but not real array
- Rest parameters are array instances
----------------------------------------------------------------------------------------------------------------------------------------

### Array Destructuring
- It makes it possible to unpack values from arrays, or properties from objects, into distinct variables.
```
const Blume ={ locations: ['Bangalore','US','Australia']} 
const{ locations: [Location]} = Blume
```
----------------------------------------------------------------------------------------------------------------------------------------

### Array.flat()
- The flat() method creates a new array with all sub-array elements concatenated into it recursively up to the specified depth.
```
const arr1 = [0, 1, 2, [3, 4]];
console.log(arr1.flat()); // output: [0, 1, 2, 3, 4]

const arr2 = [0, 1, 2, [[[3, 4]]]];
console.log(arr2.flat(1)); // output: [0, 1, 2, [3, 4]]

const arr4 = [1, 2, [3, 4, [5, 6, [7, 8, [9, 10]]]]];
arr4.flat(Infinity); // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```
----------------------------------------------------------------------------------------------------------------------------------------

### array.flatMap()
- Its a combination of both map n flat()
- It is identical to a map() followed by a flat() of depth 1.
```
let arr1 = [1, 2, 3, 4];
arr1 = arr1.map(x => [x * 2]); // [[2], [4], [6], [8]]
arr1.flat() // [2, 4, 6, 8]

arr1.flatMap(x => [x * 2]); // [2, 4, 6, 8]
// only one level is flattened

arr1.flatMap(x => [[x * 2]]); // [[2], [4], [6], [8]]
```
----------------------------------------------------------------------------------------------------------------------------------------

### Arrow vs Regular Functions

| Regular function | Arrow function |
|----------|-------------|
|**this:** This refers to global object in Regular fun | **this:** This refers to current function in arrow fun |
| **Constructor:** You can create constructor in regular fun `Ex: const Name = new People('name')` | **Constructor:** You can’t create constructor in arrow fun `Ex: const Name = new People('name')` // throws people is not a constructor error |
|**Return** We have to return the value in function to get it `function myFunction(num) { num + 1 }` // undefined | **Return** Inbuilt return in arrow function `function myFunction = (num) => num + 1` // returns n + 1 values |

----------------------------------------------------------------------------------------------------------------------------------------

### debounce vs throttle
- The main difference between throttling and debouncing is that throttling executes the function at a regular interval, while debouncing executes the function only after some cooling period.
```
throttling: setInterval()
debouncing: setTimeout()
```
----------------------------------------------------------------------------------------------------------------------------------------

### Generator function in javascript
- When this function called, initially it will execute the code. Instead, it returns a special type of iterator, called a Generator. When a value is consumed by calling the generator's next method, the Generator function executes until it encounters the yield keyword.

----------------------------------------------------------------------------------------------------------------------------------------

### What is a Pure Function?
- A pure function is a function which, Given the same input, will always return the same output. Produces no side effects.
----------------------------------------------------------------------------------------------------------------------------------------

### What is a Promise?
-  The code does not directly or immediately return a value. Instead, it returns a promise that it will eventually provide the value at a later time. A promise in JavaScript is asynchronous, meaning it takes time to resolve or finish.
- Which will have 3 states
-- Fulfilled: onFulfilled() will be called (e.g., resolve() was called)
-- Rejected: onRejected() will be called (e.g., reject() was called)
-- Pending: not yet fulfilled or rejected

----------------------------------------------------------------------------------------------------------------------------------------

### encodeURI()
- The encodeURI() function encodes a URI by replacing each instance of certain characters by one, two, three, or four escape sequences representing the UTF-8 encoding of the character (will only be four escape sequences for characters composed of two "surrogate" characters).
----------------------------------------------------------------------------------------------------------------------------------------

### Lazing loading in JS
- 

----------------------------------------------------------------------------------------------------------------------------------------

### Splice in js
- Splice is used to remove or add elements from the existing array.
  - It will accept multiple arguments 
  - First argument is where it starts from.
  - Second argument is no.of items from the starting element.
  - After second argument we can have as many as we want, that will be added to the existed array.
```
let array = ["hello","welcome","to","my","world"];
array.splice(3,1,"the")
console.log(array) // hello welcome the my world 
```

----------------------------------------------------------------------------------------------------------------------------------------
### Object immutable
- Object.freeze will make the object shallow immutable.
```
const array = {name: "Hello", lang: "javascript"}
Object.freeze(array)
array.psudo = "js" // will not update and also will not trow any error

```
----------------------------------------------------------------------------------------------------------------------------------------
### How to Deep Freeze/immutable an Object in JavaScript
- By default js will not support deep immutable of an object/array, To do that, we can write a simple function like this:
```
const deepFreeze = obj => {
  Object.keys(obj).forEach(prop => {
    if (typeof obj[prop] === 'object') deepFreeze(obj[prop]);
  });
  return Object.freeze(obj);
};

deepFreeze(config);
```
----------------------------------------------------------------------------------------------------------------------------------------
### Seal(), Freeze() and preventExtentions()
- Object.freeze - Will make the object shallow immutable.
- Object.seal – We can not add a new property or delete existing properties of an object sealed with this method. But we can still update the value of existing properties.
- Object.preventExtensions – This method prevents new property creation. But you can update and delete existing properties.

| | CREATE | READ | UPDATE | DELETE|
| -- | -- | -- | -- | -- |
freeze | ❌ | ✔️ | ❌ | ❌ |
seal | ❌ | ✔️ | ✔️ | ❌ |
preventExtensions | ❌ | ✔️ | ✔️ | ✔️ |

----------------------------------------------------------------------------------------------------------------------------------------
### UnFreeze a Frozen Object
- There is no way to do this, once an object has been frozen there is no way to unfreeze it. This is technically correct as far as mutating the existing object. However, you can copy/clone the existing object and mutate it's properties now.

----------------------------------------------------------------------------------------------------------------------------------------
### What is higher-order function?
-A function that takes function as an argument or A function that returns a function is called as higher-order function.
```
e.g.
function x(){
  console.log("Rizwan")
}

function y(x){
  x()
}

x() -> callback function
y() -> higher-order function
```
- There are in-built javascript higher order functions:
  ``` 
.map()
.forEach()
.filter()
.reduce()
```
- Now you will ask me, how these array methods are higher-order functions?
  - Yes, the idea is we pass function as parameter to these methods written above and return our desired results.
```
e.g.
const numbers = [1, 2, 3, 4, 5];
const newArray = numbers.map((number) => number + 1);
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
----------------------------------------------------------------------------------------------------------------------------------------
### 