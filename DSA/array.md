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

console.log(data[3]) // Normal accessing.

// Using input value
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Array Traversing and accessing elements</title>
    <script>
      const data = [2, 3, 4, 5, 76, 8, 6, 3, 54];

    // array traversing
      for (let i = 0; i < data.length; i++) {
        document.write(`Array ${i} is ${data[i]} <br>`);
      }

    // element accessing normally

      console.log(data[4])

    //  element accessing with html input
      function searchElement() {
        const el = document.getElementById("element").value;
        if (el >= 0 && el < data.length && typeof parseInt(el) === "number") {
          alert(`searching for ` + data[el]);
        }  else {
          alert("Element not found");
        }
      }
    </script>
  </head>
  <body>
    <input type="text" id="element" />
    <button onclick="searchElement()">Search</button>
  </body>
</html>
</html>
```
