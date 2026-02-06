# JAVASCRIPT_SMIT_BATCH_18_CLASS_34_ARRAY_METHODS

📘 JavaScript Array Methods
SMIT Batch 18 | Class 34
📌 Overview

JavaScript array methods help developers work with data efficiently. They allow checking values, transforming arrays, finding elements, filtering data, reducing arrays to single values, and looping through elements. These methods make code clean, readable, and professional.

🧩 Array Methods Covered

includes()

map()

find()

filter()

reduce()

forEach()

🔹 includes()

Checks if an array contains a specific value.
Returns true or false.

const fruits = ["apple", "banana", "mango"];
console.log(fruits.includes("banana")); // true

🔹 map()

Creates a new array by applying a function to each element.

const numbers = [1, 2, 3];
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6]

🔹 find()

Returns the first element that satisfies a condition.

const ages = [12, 18, 25];
const adult = ages.find(age => age >= 18);
console.log(adult); // 18

🔹 filter()

Returns a new array with all elements that match a condition.

const nums = [10, 20, 30, 40];
const result = nums.filter(num => num > 20);
console.log(result); // [30, 40]

🔹 reduce()

Converts an array into a single value (sum, total, etc).

const values = [1, 2, 3, 4];
const sum = values.reduce((total, num) => total + num, 0);
console.log(sum); // 10

🔹 forEach()

Executes a function for each element in the array.
Does not return a new array.

const colors = ["red", "blue", "green"];
colors.forEach(color => console.log(color));

✅ Conclusion

JavaScript array methods are essential for modern web development. Mastering these methods helps write efficient, clean, and scalable code.
