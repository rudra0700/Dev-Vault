# Array Data Sturcture

### 1. What is array traversing and accessing?

To check all elements of an array is traversing and accessing is to access the specific element in an array.

#### Example of array traversing :

```javascript
const data = [2, 3, 4, 5, 76, 8, 6, 3, 54];

for (let i = 0; i < data.length; i++) {
  console.log(`Array ${i} is ${data[i]}`);
}
```

#### Example of array accessing using normally and using input value :

```javascript
const data = [2, 3, 4, 5, 76, 8, 6, 3, 54];

console.log(data[3]); // Normal accessing.
```

If you want to see the array element accessing through html input value, visit `/DSA/array_html/array_traversing.html`

### 2. Insert element in an array

```javascript
// Problem statement

// There is an array. You have to insert 90 in third position inside the array. (idea 1)

const data = [60, 30, 3, 9, 10, 50];
let position = 3;
let newVal = 90;

console.log(data);

for (let i = data.length - 1; i >= 0; i--) {
  if (i >= position) {
    data[i + 1] = data[i];
  }
}

data[position] = newVal;

console.log(data);

// There is an array. You have to insert 90 in third position inside the array. (idea 2)

const data = [60, 30, 3, 9, 10, 50];
let position = 3;
let newVal = 90;

console.log(data);

for (let i = data.length - 1; i >= 0; i--) {
  if (i >= position) {
    data[i + 1] = data[i];
    if (i == position) {
      data[position] = newVal;
    }
  }
}

console.log(data);
```

#### Explaination :

```javascript
const data = [60, 30, 3, 9, 10, 50];
// First understand the loop
for (let i = data.length - 1; i >= 0; i--) {
  if (i >= position) {
    data[i + 1] = data[i];
  }
}

// First iteration: i = 5
data[6] = data[5];


// Array becomes:
[60, 30, 3, 9, 10, 50, 50]

// Second iteration: i = 4
data[5] = data[4];

// Array becomes:
[60, 30, 3, 9, 10, 10, 50]

// Third iteration: i = 3
data[4] = data[3];

// Array becomes:
[60, 30, 3, 9, 9, 10, 50]

Notice something important? The original `9` is still at index `3`, and a copy of it is now at index `4`. That's why `9` appears twice!


// Why does this happen? Because of below statement:
data[i + 1] = data[i];


Above statement doesn't move an element. It copies its value into another index. JavaScript doesn't automatically remove the original value. You're essentially shifting values ​​to the right, not deleting or moving them.

// What does data[6] = data[5] actually mean?

data[6] = data[5];


Break it into two parts:
- data[6] → refers to the array element at index 6.
- data[5] → accesses the value stored at index 5.

That means `data[5] = 50` is the source at index 5 is going to set at the destination `data[6] = currently undfined`. After this statement `data[6] = data[5]`, data[6] will be 50 like that `data[6] = 50` and iteration continues until true condtion. But it will be just copy, the original value `data[5] = 50` will still be at the same position. we just copy the value and set it into another position.

// Important distinction :

data[6] = Element at index 6
data[5] = Element at index 5
data[6] = data[5] = Copy the value at index `5` into index `6`

JavaScript arrays are zero-indexed, and data[6] creates a new element because index 6 didn't previously exist

```

Javascript built-in `splice` method do the same thing.

```javascript
const data = [10, 20, 30, 40, 50];

data.splice(2, 0, 100);
console.log(data); // [10, 20, 100, 30, 40, 50]
```

if you want to see the input value illustration visit `/DSA/array_html/array_element_inserting.html`

### Deleting element from an array

```javascript
// Remove element from an array

const data = [10, 20, 30, 12, 19, 92];
let position = 2;

for(let i = position; i < data.length - 1; i++){
  data[i] = data[i+1]
}

data.length = data.length -1

// Explaination :

loop start from position and will continue till less that array length. If loop will continue till end the last value will be undifined because there will be no value at index 6
```

javascript `built-in` method to do the same thing :

```javascript
const data = [10, 20, 30, 40, 50];
let position = 2;
data.splice(position, 1);
```

if you want to see the array element deletion through input value , visit `/DSA/array_html/delete_element.html`

### Searching an element from an array :

There is multiple algorithm for searching an element and `linear search` is one of them. We will apply linear search algorithm here.

```javascript
const data = [10, 20, 30, 40, 50];
const item = 30;

for (i = 0; i < data.length; i++) {
  if (data[i] === item) {
    console.log(`Item ${item} is found on position ${i} `);
    break;
  }
}
```

```javascript
// What if an element duplicate in the array and we have to find both position

const data = [10, 20, 30, 40, 50, 30];
const item = 30;
let index = [];

for (i = 0; i < data.length; i++) {
  if (data[i] === item) {
    index.push(i);
  }
}

console.log(index);
```

```javascript
// We can use javascript built-in function to search the position of the element

const data = [10, 20, 30, 40, 50, 30];
const item = 30;

data.indexOf(item);
```

If you want to see the element searching in an array, visit `/DSA/array_html/search_element.html`

### Merge two or more array :

```javascript
// Merge 3 array with another

let arr1 = [10, 20, 30, 40, 50];
let arr2 = [60, 70, 80, 90, 100];
let arr3 = [110, 120, 130, 140, 150];

for (let i = 0; i < arr2.length; i++) {
  arr1.push(arr2[i]);
}

for (let i = 0; i < arr3.length; i++) {
  arr1.push(arr3[i]);
}

console.log(arr1);
```

```javascript
// Merge 3 array with another using/creating new array

let arr1 = [10, 20, 30, 40, 50];
let arr2 = [60, 70, 80, 90, 100];
let newArr = [];

for (let i = 0; i < arr1.length; i++) {
  newArr[i] = arr1[i];
}

for (let i = 0; i < arr2.length; i++) {
  newArr[newArr.length + 1] = arr2[i];
}

console.log(newArr);
```

```javascript
// you can also use javascript built-in function to merge the array.

let arr1 = [10, 20, 30, 40, 50];
let arr2 = [60, 70, 80, 90, 100];

// Using spread operator
let newArr = [...arr1, ...arr2];

// Using concat method
let newArr = arr1.concat(arr2);
```

### Merge two array using while loop :

```javascript
// Merge Two array using while loop:

// Array must be sort in this scenario

const data1 = [3, 7, 12, 13, 56, 90];
const data2 = [4, 9, 25, 45];
let newArr = [];

let d1 = 0;
let d2 = 0;
let d3 = 0;

while (d1 < data1.length && d2 < data2.length) {
  if (data1[d1] < data2[d2]) {
    newArr[d3] = data1[d1];
    d1++;
  } else {
    newArr[d3] = data2[d2];
    d2++;
  }
  d3++;
}

while (d1 < data1.length) {
  newArr[d3] = data1[d1];
  d1++;
  d3++;
}

while (d2 < data2.length) {
  newArr[d3] = data2[d2];
  d2++;
  d3++;
}

console.log(newArr);
```
