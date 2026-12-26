# Data Structure and algorithm using Javascript

Data sturcture is not about MNC or any programming language. Its all about `data specific`.

#### 1. what is data?

Data is simply a `piece of information` that a computer can store, process, or manipulate.

#### 2. what is data structure?

A data structure is a particular way of organizing and storing data so that we can access and manipulate it efficiently.

#### 3. what is an algorithm?

An algorithm is a finite sequence of well-defined steps designed to solve a particular problem.

#### Example :

You have these numbers:

```javascript
const numbers = [10, 5, 30, 20, 15];
```

Your task is to find the largest number. One possible algorithm:

```
1. Assume the first number is the largest.
2. Look at the next number.
3. Compare it with the current largest number.
4. If the new number is larger, update the largest number.
5. Repeat until you reach the end.
6. Return the largest number.
```

JavaScript implementation:

```javascript
function findLargest(numbers) {
  let largest = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > largest) {
      largest = numbers[i];
    }
  }

  return largest;
}

console.log(findLargest([10, 5, 30, 20, 15]));
// 30
```

Notice something important:

- The `array` is the data structure.
- The numbers inside it are the `data`.
- The `findLargest()` procedure is the algorithm.

#### 4. Can an algorithm exist without data or a data structure?

Yes!

An algorithm can exist without a particular data structure, but an algorithm generally needs some input or information to process. Consider these examples.

`Example A: An algorithm without a conventional data structure`

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
```

Is this an algorithm? `Yes!` It follows a well-defined procedure to solve a problem. Does it use an array, linked list, tree, or graph? `No`. It only uses two input values.

`Example B: An algorithm that doesn't need external input`

```javascript
function printNumbers() {
  for (let i = 1; i <= 5; i++) {
    console.log(i);
  }
}
```

This algorithm generates and prints numbers. It doesn't require external input or a pre-existing collection of data. However, it still works with values (i) internally. So, an algorithm doesn't necessarily need pre-existing data or a complex data structure.

`DSA is about learing to answer to fundanmental question` :

- 1. How should I organize my data? → `Data Structures`.

- 2. How should I solve a problem using that data? → `Algorithms`

#### 5. Difference between program and algorithm.

Suppose you build an application where users can search for products. Your program might contain:

```javascript
const products = [
  { id: 1, name: "Laptop", price: 800 },
  { id: 2, name: "Phone", price: 500 },
  { id: 3, name: "Keyboard", price: 50 },
];

function searchProduct(name) {
  return products.find(
    (product) => product.name.toLowerCase() === name.toLowerCase(),
  );
}

console.log(searchProduct("Laptop"));
```

Let's identify the three concepts:

- Program: The entire JavaScript code that performs the product-search functionality.

- Data: Product IDs, names, and prices.

- Data structure: The array that organizes the product records.

- Algorithm: The searching procedure that finds the requested product.

`One important distinction`

A program and an algorithm are not the same thing.

- An algorithm is the logical sequence of steps to solve a problem.

- A program is an implementation of instructions `(often including one or more algorithms)` in a programming language so a computer can execute them.

```
Algorithm = What steps should be followed?

Program = How do we express those instructions in code?
```

### Data sturcture

- `Primitive Data sturcture` - Integer, float, character, pointer

- `Non-primitive data sturcture` - `Arrays`, `list` ( linear list ( stacks, queues ), non-linear list( graphs, tress ) ), `files`.

#### Operation of data structure :

- Traversal
- Insertion
- Deletetion
- Searching
- Sorting
- Merging
