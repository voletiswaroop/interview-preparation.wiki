### Space complexity
- Big-O notation describes an asymptotic upper bound. It represents the algorithm’s scalability and performance.
- Simply put, it gives the worst-case scenario of an algorithm’s growth rate. We can say that: “the amount of space this algorithm takes will grow no more quickly than this f(x), but it could grow more slowly.”
- Let’s see a few examples of expressing space complexity using big-O notation, starting from slowest space growth (best) to fastest (worst):
  - O(1) – constant complexity – takes the same amount of space regardless of the input size.
  - O(log n) – logarithmic complexity – takes space proportional to the log of the input size.
  - O(n) – linear complexity – takes space directly proportional to the input size.
  - O(n log n) – log-linear/quasilinear complexity – also called “linearithmic”, its space complexity grows proportionally to the input size and a logarithmic factor.
  - O(n^2) – square/polynomial complexity – space complexity grows proportionally to the square of the input size.

----------------------------------------------------------------------------------------------------------------------------------------
### How to calculate space complexity?
- The ability to calculate space complexity is essential in considering an algorithm’s efficiency.
- We’ll measure it using big-O notation.
- Space complexity depends on a variety of things such as the programming language, the compiler, or even the machine running the algorithm.
```
function sum(a, b) {
    return a + b;
}
```
- In this example, three variables are used and allocated in memory:
  - the first int argument, a
  - the second int argument, b
  - the returned sum result which is also an int like a and b
- We can clearly see that the space complexity is constant, so it is O(1).
```
function sum(...a) {
 let dummy = []
 for(let i=0; i<a.length; i++){
   dummy.push(a[i])
 }
}
```
- In this example, we have used `array` as a variable, since `array` is growing variable the space complexity will be `n`. So, the space complexity of that operation is O(n).

----------------------------------------------------------------------------------------------------------------------------------------
