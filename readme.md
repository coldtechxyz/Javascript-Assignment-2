STRING MANIPULATIONS

1. Reverse a String: Write a function that reverses a given string.

function reverseSTRING (words) {
console.log(words.split("").reverse().join(""));
}
reverseSTRING("words");

2. Count Characters: Create a function that counts the number of characters in a string.

function countSTRING (letters) {
console.log(letters.length)
}

3. Capitalize Words: Implement a function that capitalizes the first letter of each word in a sentence.

function capitalizeWords(sentence) {
return sentence
.split(" ") // split into words
.map(word => word.charAt(0).toUpperCase() + word.slice(1)) // capitalize first letter
.join(" "); // join back into a sentence
}

Array Functions:

4. Find Maximum and Minimum: Write functions to find the maximum and minimum values in an array of numbers.

function array111 (figures) {
return Math.max(figures);
}

function array222 (numbers) {
return Math.min(numbers);
}

5. Sum of Array: Create a function that calculates the sum of all elements in an array.
function sumARRAY (numbers) {
      let sum = 0;
  for (let num of numbers) {
    sum += num;
  }
  return sum;
}


6. Filter Array: Implement a function that filters out elements from an array based on a given condition.

const ages = [32, 33, 16, 40];
const result = ages.filter(checkAdult);

function checkAdult(age) {
  return age <= 18;
}


7. Factorial: Write a function to calculate the factorial of a given number.

function factorial(n) {
  if (n < 0) return "Factorial not defined for negative numbers";

  let result = 1;
  for (let i = 1; i <= n; i++) {
    result *= i;
  }
  return result;
}

8. Prime Number Check: Create a function to check if a number is prime or not.

function isPrime(num) {
  if (num <= 1) return false; // 0 and 1 are not prime
  if (num === 2) return true; // 2 is prime
  if (num % 2 === 0) return false; // even numbers > 2 are not prime

  // check divisibility from 3 up to √num
  for (let i = 3; i <= Math.sqrt(num); i += 2) {
    if (num % i === 0) return false;
  }

  return true;
}

9. Fibonacci Sequence: Implement a function to generate the Fibonacci sequence up to a given number of terms. (search on the net )

function fibonacci(n) {
  const result = [];
  if (n >= 1) result.push(0);   // first Fibonacci number
  if (n >= 2) result.push(1);   // second Fibonacci number

  for (let i = 2; i < n; i++) {
    // sum of the previous two
    result[i] = result[i - 1] + result[i - 2];
  }

  return result;
}