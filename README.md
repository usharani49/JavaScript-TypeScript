# **JavaScript Fundamentals**

## **What is programming?**

A computer doesn't understand human instructions directly. It needs instructions written in a programming language.

Programming means giving a computer a set of instructions to perform a task.

For example, suppose you want a computer to add two numbers.

Your instruction:

1. Take the first number.
2. Take the second number.
3. Add both numbers.
4. Display the result.

JavaScript code:

```
let a = 10;
let b = 20;

let result = a + b;

console.log(result);
```

Output:

```
30
```

You just instructed the computer to perform an operation.

This is the foundation of programming.

## **Variables**

A variable is a named storage location for a value.

Think of it as a labelled container.

## **How a variable works**

**age**

# **25**

Variable name and value

**name**

# **Alex**

Variable name and value

```
let age = 25;
let name = "Alex";
```

In JavaScript, we mainly use three ways to declare variables.

### **A. var**

```
var age = 25;
```

- Older way of declaring variables.
- Function-scoped.
- Allows redeclaration.
- Avoid using it in modern JavaScript unless you have a specific reason.

### **B. let**

```
let age = 25;

age = 26;

console.log(age);
```

Output:

```
26
```

- Allows reassignment.
- Does not allow redeclaration in the same scope.
- Block-scoped.

### **C. const**

```
const name = "Alex";

console.log(name);
```

- Does not allow reassignment.
- Does not allow redeclaration in the same scope.
- Block-scoped.

Important interview concept:

```
const age = 25;

age = 26;
```

This produces a TypeError because you cannot reassign a `const` variable.

One important exception:

```
const person = {
    name: "Alex"
};

person.name = "John";

console.log(person.name);
```

Output:

```
John
```

Why?

Because `const` prevents reassignment of the variable itself. It does not freeze the object stored in it.

## **Data types in JavaScript**

A data type tells us what kind of value a variable contains.

JavaScript has seven primitive types and one non-primitive category, objects.

### **Primitive data types**

| Data type | Example         | Meaning             |
| --------- | --------------- | ------------------- |
| String    | `"Hello"`       | Text                |
| Number    | `100`, `10.5`   | Numeric values      |
| Boolean   | `true`, `false` | True or false       |
| Undefined | `undefined`     | Value not assigned  |
| Null      | `null`          | Intentionally empty |
| BigInt    | `123n`          | Large integers      |
| Symbol    | `Symbol("id")`  | Unique identifier   |

Examples:

```
let name = "Alex";
let age = 25;
let isEmployed = true;
let salary;
let address = null;
let bigNumber = 12345678901234567890n;
let id = Symbol("userId");
```

### **Non-primitive data type**

Objects store collections of information.

```
let employee = {
    name: "Alex",
    age: 25,
    department: "IT"
};
```

Here, `employee` is an object.

Arrays are also objects in JavaScript.

```
let numbers = [10, 20, 30, 40];
```

We will study arrays in detail in a later module.

## **How do you check a data type?**

JavaScript provides the `typeof` operator.

```
console.log(typeof "Hello");
console.log(typeof 100);
console.log(typeof true);
console.log(typeof undefined);
console.log(typeof {});
```

Output:

```
string
number
boolean
undefined
object
```

Important interview trap:

```
console.log(typeof null);
```

Output:

```
object
```

This is a historical JavaScript behaviour. `null` is a primitive value, even though `typeof null` returns `"object"`.

Another important example:

```
console.log(typeof []);
```

Output:

```
object
```

To check whether something is an array, use:

```
Array.isArray([]);
```

Output:

```
true
```

## **Type conversion and type coercion**

### **Type conversion**

You explicitly convert one data type into another.

Example:

```
let value = "100";

let result = Number(value);

console.log(result);
console.log(typeof result);
```

Output:

```
100
number
```

Other common conversions:

```
String(100);       // "100"
Number("25");      // 25
Boolean(1);        // true
parseInt("25px");  // 25
parseFloat("10.5");// 10.5
```

### **Type coercion**

JavaScript automatically converts values during certain operations.

Example:

```
console.log("10" + 5);
```

Output:

```
105
```

Why?

The `+` operator performs string concatenation when one operand is a string.

Another example:

```
console.log("10" - 5);
```

Output:

```
5
```

Why?

The subtraction operator converts `"10"` into a number.

Look at these interview examples:

```
console.log(10 + "20");
console.log(10 - "20");
console.log(true + 1);
console.log("5" * 2);
console.log(5 == "5");
console.log(5 === "5");
```

Output:

```
1020
-10
2
10
true
false
```

Understand the last two:

- `==` checks equality after allowing type conversion.
- `===` checks equality without type conversion.

In modern JavaScript, prefer `===` unless you have a specific reason to use loose equality.

## **Conditional statements**

Conditional statements allow a program to make decisions.

Suppose you want to check whether someone is eligible to vote based on an age of 18 or above.

```
let age = 20;

if (age >= 18) {
    console.log("Eligible to vote");
} else {
    console.log("Not eligible to vote");
}
```

Output:

```
Eligible to vote
```

The program checks the condition.

- If true, the `if` block executes.
- If false, the `else` block executes.

### **else if**

Use `else if` when you have multiple conditions.

```
let marks = 75;

if (marks >= 90) {
    console.log("Grade A");
} else if (marks >= 75) {
    console.log("Grade B");
} else if (marks >= 50) {
    console.log("Grade C");
} else {
    console.log("Fail");
}
```

Output:

```
Grade B
```

### **Logical operators**

| Operator | Meaning | Example                             |
| -------- | ------- | ----------------------------------- |
| `&&`     | AND     | Both conditions must be true        |
| `\|\|`   | OR      | At least one condition must be true |
| `!`      | NOT     | Reverses a boolean value            |

Example:

```
let age = 25;
let hasID = true;

if (age >= 18 && hasID === true) {
    console.log("Entry allowed");
}
```

Output:

```
Entry allowed
```

## **7. Loops**

Loops allow you to execute the same instructions repeatedly.

Suppose you want to print numbers from 1 to 5.

Without a loop:

```
console.log(1);
console.log(2);
console.log(3);
console.log(4);
console.log(5);
```

With a loop:

```
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

Output:

```
1
2
3
4
5
```

Understand the three parts:

```
for (let i = 1; i <= 5; i++)
```

- `let i = 1`: Starting point.
- `i <= 5`: Condition to continue.
- `i++`: Increase the value by one after each iteration.

### **while loop**

```
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

It produces the same output.

### **Difference**

- `for`: Useful when you know how many iterations you need.
- `while`: Useful when repetition depends on a condition.

## **Functions**

A function is a reusable block of code designed to perform a particular task.

Without a function:

```
let a = 10;
let b = 20;

console.log(a + b);
```

With a function:

```
function add(a, b) {
    return a + b;
}

let result = add(10, 20);

console.log(result);
```

Output:

```
30
```

Understand these terms:

- `function`: Declares a function.
- `add`: Function name.
- `a, b`: Parameters.
- `10, 20`: Arguments passed during the function call.
- `return`: Sends the result back to the caller.

Another example:

```
function isEven(number) {
    return number % 2 === 0;
}

console.log(isEven(10));
console.log(isEven(7));
```

Output:

```
true
false
```

The `%` operator returns the remainder.

10 divided by 2 leaves remainder 0, so 10 is even.

# **Knowledge check**

**Question 1. What is the output?**

let x = 10;\
x = 20;\
console.log(x);

10

20

undefined

Error

**Question 2. What is the output?**

console.log(typeof null);

null

undefined

object

boolean

**Question 3. What is the output?**

console.log("5" + 2);

7

52

Error

NaN

**Question 4. What is the output?**

console.log(5 === "5");

true

false

5

Error

**Question 5. How many times does this loop execute?**

for (let i = 1; i <= 4; i++) {\
    &#x20; console.log(i);\
}

3

4

5

Infinite

**Question 6. What does return do in a function?**

function add(a, b) {\
    &#x20; return a + b;\
}

Prints the result

Stops the entire program

Sends a value back to the caller

Declares a variable


# **Knowledge check answers**

| Question | Correct answer                      | Explanation                                         |
| -------- | ----------------------------------- | --------------------------------------------------- |
| 1        | B. 20                               | `let` allows reassignment.                          |
| 2        | C. object                           | `typeof null` returns `"object"`.                   |
| 3        | B. 52                               | String concatenation happens with `+`.              |
| 4        | B. false                            | `===` checks both value and data type.              |
| 5        | B. 4                                | The loop runs for 1, 2, 3 and 4.                    |
| 6        | C. Sends a value back to the caller | `return` gives the result back to the calling code. |


# **Practical coding assignment**

Open your JavaScript environment, preferably your existing VS Code setup.

Create a file named:

`day1-practice.js`

Complete these five tasks yourself.

1. Declare variables for your name, age and whether you are currently employed. Print all three.
2. Write a program to check whether a number is positive, negative or zero.
3. Print all even numbers between 1 and 20 using a loop.
4. Write a function that accepts two numbers and returns their multiplication.
5. Write a function that accepts an age and returns `true` if the person is eligible to vote, otherwise `false`.

# **Practical coding answers**

## **Declare variables and print them**

```
let name = "Alex";
let age = 25;
let isEmployed = true;

console.log(name);
console.log(age);
console.log(isEmployed);
```

Output:

```
Alex
25
true
```

Explanation:

- `name` stores a string.
- `age` stores a number.
- `isEmployed` stores a boolean.

## **Check whether a number is positive, negative or zero**

```
let number = -10;

if (number > 0) {
    console.log("Positive");
} else if (number < 0) {
    console.log("Negative");
} else {
    console.log("Zero");
}
```

Output:

```
Negative
```

Explanation:

There are three possible conditions:

- Greater than zero: Positive.
- Less than zero: Negative.
- Equal to zero: Zero.

## **Print even numbers between 1 and 20**

```
for (let i = 1; i <= 20; i++) {
    if (i % 2 === 0) {
        console.log(i);
    }
}
```

Output:

```
2
4
6
8
10
12
14
16
18
20
```

Explanation:

- The loop starts at 1.
- It continues until 20.
- `%` calculates the remainder.
- Even numbers have a remainder of zero when divided by 2.

An alternative approach:

```
for (let i = 2; i <= 20; i += 2) {
    console.log(i);
}
```

This is more efficient because it skips odd numbers entirely.

## **Function that multiplies two numbers**

```
function multiply(a, b) {
    return a * b;
}

let result = multiply(5, 4);

console.log(result);
```

Output:

```
20
```

Explanation:

- `a` and `b` are parameters.
- `5` and `4` are arguments.
- `return` sends the multiplication result back.
- `result` stores the returned value.

## **Check voting eligibility**

```
function checkVotingEligibility(age) {
    if (age >= 18) {
        return true;
    } else {
        return false;
    }
}

console.log(checkVotingEligibility(25));
console.log(checkVotingEligibility(16));
```

Output:

```
true
false
```

A shorter version:

```
function checkVotingEligibility(age) {
    return age >= 18;
}
```

Why does this work?

The expression `age >= 18` itself evaluates to either `true` or `false`. The function returns that result directly.

# **Interviewer review**

| Concept       | Important point          |
| ------------- | ------------------------ |
| `let`         | Reassignment allowed     |
| `const`       | Reassignment not allowed |
| `typeof null` | Returns object           |
| `==`          | Allows type coercion     |
| `===`         | Strict equality          |
| `%`           | Remainder operator       |
| `return`      | Sends a value back       |
| `for`         | Repeated execution       |
| `if/else`     | Decision making          |

## **One additional challenge**

Try answering this without executing the code.

```
function calculate(a, b) {
    let result = a + b;

    if (result > 10) {
        return result * 2;
    }

    return result;
}

console.log(calculate(4, 3));
console.log(calculate(6, 5));
```

What are the two outputs?

# **Previous challenge: Predict the output**

Given:

```
function calculate(a, b) {
    let result = a + b;

    if (result > 10) {
        return result * 2;
    }

    return result;
}

console.log(calculate(4, 3));
console.log(calculate(6, 5));
```

**First execution:**

```
calculate(4, 3);
```

Step by step:

1. `a = 4`, `b = 3`.
2. `result = 4 + 3`, which gives 7.
3. Is `7 > 10`? No.
4. The first return is skipped.
5. `return result` returns 7.

**Second execution:**

```
calculate(6, 5);
```

Step by step:

1. `a = 6`, `b = 5`.
2. `result = 6 + 5`, which gives 11.
3. Is `11 > 10`? Yes.
4. `return result * 2` returns 22.
5. The function stops immediately. The final return is not executed.

**Final output**

# **7**

# **22**

Important concept: Once JavaScript executes `return`, the function immediately terminates.

# **Interview preparation**

## **Question 1: Variable behaviour**

What will this code print?

```
let x = 10;

function test() {
    let x = 20;
    console.log(x);
}

test();

console.log(x);
```

Answer:

```
20
10
```

Why?

The function creates its own local variable named `x`.

The global `x` remains 10.

This introduces an important concept called scope.

- Global scope: Accessible from the surrounding global context.
- Local scope: A variable declared inside a function is accessible within that function.

## **Question 2: Predict the output**

```
console.log(1 + "2" + 3);
console.log(1 + 2 + "3");
console.log("10" - 5 + 2);
```

Answer:

```
123
33
7
```

Explanation:

First:

```
1 + "2" + 3
```

- `1 + "2"` becomes `"12"`.
- `"12" + 3` becomes `"123"`.

Second:

```
1 + 2 + "3"
```

- `1 + 2` becomes `3`.
- `3 + "3"` becomes `"33"`.

Third:

```
"10" - 5 + 2
```

- `"10" - 5` becomes 5.
- `5 + 2` becomes 7.

The order of evaluation matters.

## **Question 3: Understand truthy and falsy values**

JavaScript converts values into booleans when they appear in conditions.

Falsy values include:

```
false
0
-0
0n
""
null
undefined
NaN
```

Most other values are truthy.

For example:

```
if ("hello") {
    console.log("Executed");
}

if (0) {
    console.log("Not executed");
}

if ([]) {
    console.log("Array executed");
}
```

Output:

```
Executed
Array executed
```

Important: An empty array `[]` and an empty object `{}` are truthy in JavaScript.

# **Interview coding problems**

## **Problem 1: Find the largest of three numbers**

Write a function that accepts three numbers and returns the largest.

Example:

```
findLargest(10, 25, 15);
```

Expected output:

```
25
```

Solution:

```
function findLargest(a, b, c) {
    if (a >= b && a >= c) {
        return a;
    } else if (b >= a && b >= c) {
        return b;
    } else {
        return c;
    }
}

console.log(findLargest(10, 25, 15));
```

## **Problem 2: Reverse a number**

Input:

```
1234
```

Expected output:

```
4321
```

Solution:

```
function reverseNumber(num) {
    let reversed = 0;

    while (num > 0) {
        let digit = num % 10;

        reversed = reversed * 10 + digit;

        num = Math.floor(num / 10);
    }

    return reversed;
}

console.log(reverseNumber(1234));
```

Output:

```
4321
```

Understand the process:

| Iteration | Digit | Reversed |
| --------- | ----- | -------- |
| 1         | 4     | 4        |
| 2         | 3     | 43       |
| 3         | 2     | 432      |
| 4         | 1     | 4321     |

This is a good introduction to mathematical problem solving.

Note: This basic version assumes a non-negative integer input.

## **Problem 3: Check whether a number is prime**

A prime number is a number greater than 1 that has exactly two factors: 1 and itself.

Examples:

- 2 is prime.
- 3 is prime.
- 4 is not prime.
- 7 is prime.
- 9 is not prime.

Solution:

```
function isPrime(num) {
    if (num <= 1) {
        return false;
    }

    for (let i = 2; i <= Math.sqrt(num); i++) {
        if (num % i === 0) {
            return false;
        }
    }

    return true;
}

console.log(isPrime(7));
console.log(isPrime(9));
```

Output:

```
true
false
```

Why do we check only up to the square root?

If a number has a factor larger than its square root, it must also have a corresponding factor smaller than its square root.

This reduces unnecessary iterations.

For example, checking whether 49 is prime requires testing divisors only up to 7.

# **Additional interview concepts**

Consider these two programs.

**Approach A**

```
console.log(1);
console.log(2);
console.log(3);
console.log(4);
console.log(5);
```

**Approach B**

```
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

Both perform five print operations.

But what if you need to print 1,000 numbers?

The second approach scales more naturally.

This leads us to Big O notation, which measures how an algorithm's resource requirements grow as input size increases.

We'll study it properly later.

For now, remember:

| Complexity | Meaning     | Example                          |
| ---------- | ----------- | -------------------------------- |
| O(1)       | Constant    | Accessing an array element       |
| O(n)       | Linear      | Visiting every element           |
| O(n²)      | Quadratic   | Nested loops over the same input |
| O(log n)   | Logarithmic | Binary search                    |

# **Practical assessment**

1. Write a function to find the smallest of three numbers.
2. Write a function to check whether a number is even or odd.
3. Write a program to calculate the sum of numbers from 1 to N using a loop.
4. Write a function to count the digits in a positive integer.
5. Write a function to check whether a number is a palindrome. Example: 121 returns true, 123 returns false.
6. Write a function to calculate the factorial of a number. Example: 5 returns 120.

# **Practical assessment answers**

## **1. Find the smallest of three numbers**

**Problem:** Given three numbers, return the smallest number.

Example:

```
findSmallest(10, 25, 5);
```

Expected output: `5`

**Solution:**

```
function findSmallest(a, b, c) {
    if (a <= b && a <= c) {
        return a;
    } else if (b <= a && b <= c) {
        return b;
    } else {
        return c;
    }
}

console.log(findSmallest(10, 25, 5));
```

Output:

```
5
```

**Explanation:**

- First, check whether `a` is smaller than or equal to both other numbers.
- If not, check whether `b` is the smallest.
- Otherwise, return `c`.

The `<=` operator also handles cases where two or more numbers are equal.

## **2. Check whether a number is even or odd**

**Problem:** Return whether a number is even or odd.

**Solution:**

```
function checkEvenOdd(num) {
    if (num % 2 === 0) {
        return "Even";
    } else {
        return "Odd";
    }
}

console.log(checkEvenOdd(10));
console.log(checkEvenOdd(7));
```

Output:

```
Even
Odd
```

**Explanation:**

The `%` operator returns the remainder.

- 10 % 2 = 0, so 10 is even.
- 7 % 2 = 1, so 7 is odd.

Interview tip: You can also write this in one line:

```
function checkEvenOdd(num) {
    return num % 2 === 0 ? "Even" : "Odd";
}
```

This uses the ternary operator.

## **3. Calculate the sum of numbers from 1 to N**

**Problem:** Calculate the sum of all integers from 1 to N.

Example:

```
sumNumbers(5);
```

Expected calculation:

`1 + 2 + 3 + 4 + 5 = 15`

**Solution using a loop:**

```
function sumNumbers(n) {
    let sum = 0;

    for (let i = 1; i <= n; i++) {
        sum = sum + i;
    }

    return sum;
}

console.log(sumNumbers(5));
```

Output:

```
15
```

**Explanation:**

| Iteration | i | sum |
| --------- | - | --- |
| 1         | 1 | 1   |
| 2         | 2 | 3   |
| 3         | 3 | 6   |
| 4         | 4 | 10  |
| 5         | 5 | 15  |

At every iteration, we add the current number to `sum`.

**Interview improvement:**

There is a mathematical formula:

Sum = (N *( N + 1)) / 2

```
function sumNumbers(n) {
    return n * (n + 1) / 2;
}

console.log(sumNumbers(5));
```

Output: `15`

The loop takes O(n) time. The formula takes O(1) time.

This is an early example of algorithm optimisation.

## **4. Count the digits in a positive integer**

**Problem:** Count how many digits a number contains.

Example:

```
countDigits(12345);
```

Expected output: `5`

**Solution:**

```
function countDigits(num) {
    let count = 0;

    while (num > 0) {
        num = Math.floor(num / 10);
        count++;
    }

    return count;
}

console.log(countDigits(12345));
```

Output:

```
5
```

**Explanation:**

Every division by 10 removes the last digit.

| Iteration | Number after division | Count |
| --------- | --------------------- | ----- |
| 1         | 1234                  | 1     |
| 2         | 123                   | 2     |
| 3         | 12                    | 3     |
| 4         | 1                     | 4     |
| 5         | 0                     | 5     |

The loop stops when the number becomes zero.

Note: This version assumes a positive integer. For a more robust interview solution that also handles zero and negative numbers:

```
function countDigits(num) {
    num = Math.abs(num);

    if (num === 0) {
        return 1;
    }

    let count = 0;

    while (num > 0) {
        num = Math.floor(num / 10);
        count++;
    }

    return count;
}
```

## **5. Check whether a number is a palindrome**

**Problem:** A palindrome number reads the same forwards and backwards.

Examples:

- 121 → true
- 123 → false
- 1221 → true
- 12321 → true

**Solution:**

```
function isPalindrome(num) {
    let original = num;
    let reversed = 0;

    while (num > 0) {
        let digit = num % 10;

        reversed = reversed * 10 + digit;

        num = Math.floor(num / 10);
    }

    return original === reversed;
}

console.log(isPalindrome(121));
console.log(isPalindrome(123));
```

Output:

```
true
false
```

**Explanation:**

For input 121:

| Iteration | Extracted digit | Reversed number |
| --------- | --------------- | --------------- |
| 1         | 1               | 1               |
| 2         | 2               | 12              |
| 3         | 1               | 121             |

Finally:

- Original number = 121
- Reversed number = 121
- Both are equal, so return `true`.

Important: We preserve the original number because the `while` loop changes `num`.

## **6. Calculate factorial of a number**

**Problem:** Factorial means multiplying a number by all positive integers below it.

For example:

5! = 5 * 4 * 3 * 2 * 1 = 120

Remember:

0! = 1

**Solution:**

```
function factorial(num) {
    let result = 1;

    for (let i = 1; i <= num; i++) {
        result = result * i;
    }

    return result;
}

console.log(factorial(5));
console.log(factorial(0));
```

Output:

```
120
1
```

**Explanation:**

| Iteration | i | result |
| --------- | - | ------ |
| 1         | 1 | 1      |
| 2         | 2 | 2      |
| 3         | 3 | 6      |
| 4         | 4 | 24     |
| 5         | 5 | 120    |

We initialise `result` to 1 because multiplying by 1 does not change the value.

For a production-quality interview answer, validate the input as a non-negative integer. Also note that JavaScript's regular `Number` type has precision limits for large factorials.

# **Interviewer's evaluation: What you should learn**

These six problems introduce several important programming concepts.

| Problem           | Main concept                 | Time complexity |
| ----------------- | ---------------------------- | --------------- |
| Smallest of three | Conditions                   | O(1)            |
| Even or odd       | Modulo                       | O(1)            |
| Sum of N numbers  | Loops and optimisation       | O(n) or O(1)    |
| Count digits      | While loop and division      | O(log n)        |
| Palindrome        | Digit extraction             | O(log n)        |
| Factorial         | Iteration and multiplication | O(n)            |

These complexities assume ordinary fixed-width number operations.

# **Additional interview questions**

**Question 1: What is the difference between&#x20;**`break`**&#x20;and&#x20;**`continue`**?**

```
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        break;
    }

    console.log(i);
}
```

Output:

```
1
2
```

`break` terminates the loop entirely.

Now:

```
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

Output:

```
1
2
4
5
```

`continue` skips the current iteration and proceeds to the next one.

**Question 2: What is the difference between a parameter and an argument?**

```
function add(a, b) {
    return a + b;
}

add(10, 20);
```

- `a` and `b` are parameters.
- `10` and `20` are arguments.

**Question 3: What is the difference between&#x20;**`return`**&#x20;and&#x20;**`console.log()`**?**

```
function add(a, b) {
    return a + b;
}

let result = add(10, 20);

console.log(result);
```

- `return` sends a value back from the function.
- `console.log()` displays a value in the console.
- They serve different purposes.

## **Scope in JavaScript**

First, what is scope?

Scope determines where you can access a variable or function in your code.

JavaScript has three main types of scope:

- Global scope
- Function scope
- Block scope
### **A. Global scope**

A variable declared outside functions and blocks is generally accessible throughout its containing global scope.

```
let name = "Alex";

function greet() {
    console.log(name);
}

greet();

console.log(name);
```

Output:

```
Alex
Alex
```

Why?

`name` is declared outside the function. The function can access it.

### **B. Function scope**

Variables declared inside a function are accessible only inside that function.

```
function greet() {
    let message = "Hello";

    console.log(message);
}

greet();

console.log(message);
```

Output:

```
Hello
ReferenceError
```

Why?

`message` belongs to the `greet()` function.

The code outside the function cannot access it.

### **C. Block scope**

A block is a section of code enclosed within curly braces `{ }`.

For example:

```
{
    let age = 25;
    const name = "Alex";

    console.log(age);
    console.log(name);
}

console.log(age);
```

Output:

```
25
Alex
ReferenceError
```

Why?

`let` and `const` are block-scoped.

They are accessible inside the block but not outside it.

### **Important interview comparison**

| Declaration | Scope    | Redeclaration  | Reassignment |
| ----------- | -------- | -------------- | ------------ |
| var         | Function | Yes            | Yes          |
| let         | Block    | No, same scope | Yes          |
| const       | Block    | No, same scope | No           |

### **Special case: var**

Unlike `let` and `const`, `var` is not block-scoped.

```
if (true) {
    var a = 10;
    let b = 20;
}

console.log(a);
console.log(b);
```

Output:

```
10
ReferenceError
```

Why?

- `a` is declared using `var`, so it remains accessible outside the `if` block within the same function or global scope.
- `b` is block-scoped, so it is unavailable outside the block.

## **Hoisting in JavaScript**

What is hoisting?

Hoisting describes how JavaScript processes declarations before executing code within a scope.

Let's understand it through examples.

### **A. Hoisting with var**

```
console.log(a);

var a = 10;
```

Output:

```
undefined
```

Why?

JavaScript processes the `var` declaration before executing the code.

Conceptually, it behaves like this:

```
var a;

console.log(a);

a = 10;
```

The variable exists, but its value is initially `undefined`.

### **B. Hoisting with let**

```
console.log(a);

let a = 10;
```

Output:

```
ReferenceError
```

Why?

`let` declarations are also processed before execution, but they remain uninitialised until their declaration is evaluated.

The period between entering the scope and initialising the variable is called the Temporal Dead Zone (TDZ).

### **C. Hoisting with const**

```
console.log(a);

const a = 10;
```

Output:

```
ReferenceError
```

`const` also has a Temporal Dead Zone.

### **Interview comparison**

| Declaration | Hoisted? | Access before declaration |
| ----------- | -------- | ------------------------- |
| var         | Yes      | Returns undefined         |
| let         | Yes      | ReferenceError            |
| const       | Yes      | ReferenceError            |

Important: Don't say `let` and `const` are not hoisted. They are hoisted, but remain inaccessible in the TDZ before initialisation.

### **D. Function hoisting**

Consider this:

```
greet();

function greet() {
    console.log("Hello Google!");
}
```

Output:

```
Hello Google!
```

Why?

A function declaration is available before its position in the code.

But look at this:

```
greet();

var greet = function() {
    console.log("Hello");
};
```

Output:

```
TypeError
```

Why?

The variable `greet` is hoisted and initially set to `undefined`. The function assignment happens later.

Calling `undefined()` produces a TypeError.

Remember the difference between function declarations and function expressions.

## **JavaScript Execution Context**

Now let's understand what happens when JavaScript runs your code.

An execution context is the environment in which JavaScript executes code.

JavaScript creates two important kinds of execution contexts:

1. Global Execution Context.
2. Function Execution Context.

Let's use an example.

```
let a = 10;
let b = 20;

function add(x, y) {
    let result = x + y;
    return result;
}

let answer = add(a, b);

console.log(answer);
```

Output:

```
30
```

What happens internally?

**Step 1: Global execution context**

JavaScript creates the global environment and prepares declarations.

**Global variables**

- `a` = 10
- `b` = 20
- `add` = function
- `answer` = initially uninitialised

**Step 2: Function execution context**

When `add(a, b)` runs, JavaScript creates a new function execution context.

**Function: add**

- `x` = 10
- `y` = 20
- `result` = 30

**Step 3: Return**

The function returns 30.

Its execution context is removed from the call stack.

**Step 4: Global execution continues**

`answer` receives 30 and `console.log(answer)` prints it.

### **What is the Call Stack?**

The call stack tracks which function is currently executing.

Example:

```
function first() {
    second();
    console.log("First");
}

function second() {
    console.log("Second");
}

first();
```

Output:

```
Second
First
```

Why?

1. `first()` is called.
2. `first()` calls `second()`.
3. `second()` executes first.
4. `second()` finishes.
5. Execution returns to `first()`.
6. `first()` prints its message.

This is called Last In, First Out (LIFO).

**Call stack illustration**

**first()**

**second()**

Currently executing

second() finishes first, then first() resumes.

# **4. Interview questions**

### **Question 1: Scope**

What is the output?

```
let x = 10;

function test() {
    let x = 20;

    if (true) {
        let x = 30;
        console.log(x);
    }

    console.log(x);
}

test();

console.log(x);
```

Answer:

```
30
20
10
```

Explanation:

There are three separate variables named `x`, each belonging to a different scope.

### **Question 2: Hoisting**

Predict the output.

```
console.log(a);

var a = 10;

function test() {
    console.log(a);
    var a = 20;
    console.log(a);
}

test();

console.log(a);
```

Answer:

```
undefined
undefined
20
10
```

Explanation:

Inside `test()`, the local `var a` is hoisted.

It shadows the global `a` throughout the function.

So the first `console.log(a)` inside the function accesses the local variable, which is initially `undefined`.

### **Question 3: Function hoisting**

```
sayHello();

function sayHello() {
    console.log("Hello");
}

sayHello();
```

Answer:

```
Hello
Hello
```

Both calls work because the function declaration is available throughout its scope.

### **Question 4: Call stack**

Predict the output.

```
function one() {
    console.log("One");
    two();
    console.log("Four");
}

function two() {
    console.log("Two");
    three();
}

function three() {
    console.log("Three");
}

one();
```

Answer:

```
One
Two
Three
Four
```

The call stack executes the innermost function first and returns to the previous function.

# **Practical coding exercises**

### **Exercise 1: Scope debugging**

Find the error and explain why it happens.

```
function calculate() {
    let total = 100;
}

calculate();

console.log(total);
```

### **Exercise 2: Hoisting prediction**

Without running the code, predict the output.

```
console.log(a);

var a = 5;

function test() {
    console.log(a);
    var a = 15;
}

test();
```

### **Exercise 3: Call stack**

Write down the exact output.

```
function a() {
    console.log("A");
    b();
    console.log("B");
}

function b() {
    console.log("C");
    c();
}

function c() {
    console.log("D");
}

a();
```

### **Exercise 4: Coding challenge**

Write a function that accepts a number and returns the sum of its digits.

Example:

```
sumOfDigits(1234);
```

Expected output:

```
10
```

Hint:

- Use `% 10` to extract the last digit.
- Use `Math.floor(num / 10)` to remove the last digit.
- Use a loop until the number becomes zero.

# **Practical exercise answers**

## **1. Scope debugging**

**Given code:**

```
function calculate() {
    let total = 100;
}

calculate();

console.log(total);
```

Correct answer

Output:

```
ReferenceError: total is not defined
```

**Why?**

1. The function `calculate()` is called.
2. Inside the function, `total` is declared using `let`.
3. The variable exists only inside the function.
4. Outside the function, JavaScript cannot access `total`.

**How to fix it?**

Use `return` to send the value outside the function.

```
function calculate() {
    let total = 100;
    return total;
}

let result = calculate();

console.log(result);
```

Output:

```
100
```

Interview takeaway: Understand the difference between local variables and returned values.

## **2. Hoisting prediction**

**Given code:**

```
console.log(a);

var a = 5;

function test() {
    console.log(a);
    var a = 15;
}

test();
```

Correct answer

Output:

```
undefined
undefined
```

Let's understand why.

**First console.log:**

```
console.log(a);
var a = 5;
```

Because `var` is hoisted, JavaScript processes it conceptually as:

```
var a;

console.log(a);

a = 5;
```

So the output is `undefined`.

**Inside the function:**

```
function test() {
    console.log(a);
    var a = 15;
}
```

The local `var a` is hoisted within the function.

Conceptually:

```
function test() {
    var a;

    console.log(a);

    a = 15;
}
```

Therefore, the second output is also `undefined`.

Important interview concept: The local variable shadows the global variable throughout the function, even before its assignment.

## **3. Call stack**

**Given code:**

```
function a() {
    console.log("A");
    b();
    console.log("B");
}

function b() {
    console.log("C");
    c();
}

function c() {
    console.log("D");
}

a();
```

Correct answer

Output:

```
A
C
D
B
```

**Execution step by step:**

| Step | Execution         | Output |
| ---- | ----------------- | ------ |
| 1    | `a()` starts      | A      |
| 2    | `a()` calls `b()` |        |
| 3    | `b()` starts      | C      |
| 4    | `b()` calls `c()` |        |
| 5    | `c()` starts      | D      |
| 6    | `c()` finishes    |        |
| 7    | `b()` finishes    |        |
| 8    | `a()` resumes     | B      |

The call stack follows LIFO, Last In, First Out.

**Call stack execution**

a()

b()

c()&#x20;

Executes first to finish



When c() finishes, control returns to b(), then a().

Interview takeaway: When one function calls another, the calling function pauses until the called function finishes.

## **4. Coding challenge: Sum of digits**

**Problem:** Write a function that accepts a number and returns the sum of its digits.

Example:

```
sumOfDigits(1234);
```

Expected output:

```
10
```

**Solution:**

```
function sumOfDigits(num) {
    let sum = 0;

    while (num > 0) {
        let digit = num % 10;

        sum = sum + digit;

        num = Math.floor(num / 10);
    }

    return sum;
}

console.log(sumOfDigits(1234));
```

Output:

```
10
```

**Step-by-step execution:**

| Iteration | Number | Extracted digit | Sum |
| --------- | ------ | --------------- | --- |
| 1         | 1234   | 4               | 4   |
| 2         | 123    | 3               | 7   |
| 3         | 12     | 2               | 9   |
| 4         | 1      | 1               | 10  |

Let's understand the two important operations.

`num % 10`

Extracts the last digit.

Example: `1234 % 10 = 4`

`Math.floor(num / 10)`

Removes the last digit.

Example: `Math.floor(1234 / 10) = 123`

We repeat until the number becomes zero.

**Improved version that handles zero and negative inputs:**

```
function sumOfDigits(num) {
    num = Math.abs(num);

    let sum = 0;

    while (num > 0) {
        let digit = num % 10;
        sum += digit;
        num = Math.floor(num / 10);
    }

    return sum;
}

console.log(sumOfDigits(1234));  // 10
console.log(sumOfDigits(-1234)); // 10
console.log(sumOfDigits(0));     // 0
```

## **Important concepts and definitions**

| Concept                  | Definition                                                                                                                                            |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Scope                    | The region of a program where a variable or function is accessible.                                                                                   |
| Global scope             | A variable declared outside functions and blocks. It is accessible throughout the relevant program scope.                                             |
| Function scope           | Variables declared inside a function are accessible within that function.                                                                             |
| Block scope              | Variables declared with `let` or `const` inside `{ }` are accessible only within that block.                                                          |
| Hoisting                 | JavaScript processes declarations before executing the code. This affects when variables and functions are accessible.                                |
| Temporal Dead Zone (TDZ) | The period between entering a scope and reaching a `let` or `const` declaration. Accessing the variable during this period causes a `ReferenceError`. |
| Shadowing                | Declaring a variable inside a scope with the same name as a variable in an outer scope. The inner variable takes precedence within its scope.         |
| Execution context        | The environment JavaScript creates to execute code. It tracks variables, functions and the current execution.                                         |
| Call stack               | A structure JavaScript uses to track function calls. It follows Last In, First Out (LIFO).                                                            |
| Parameter                | A variable listed in a function definition that receives an input value.                                                                              |
| Argument                 | The actual value passed to a function when calling it.                                                                                                |
| Return                   | The statement that sends a result back from a function and ends that function's current execution.                                                    |
| `console.log()`          | A method used to display information in the console. It does not return the displayed value.                                                          |
| Modulo (`%`)             | An operator that returns the remainder after division.                                                                                                |
| `Math.floor()`           | A JavaScript method that rounds a number down to the nearest integer.                                                                                 |
| Recursion                | A technique where a function calls itself to solve a smaller version of a problem.                                                                    |
| Base case                | The condition that stops a recursive function from calling itself.                                                                                    |
| Recursive case           | The part of a recursive function that calls itself with a smaller or simpler input.                                                                   |
| Time complexity          | A measure of how an algorithm's running time grows as its input size increases.                                                                       |
| Space complexity         | A measure of how an algorithm's memory usage grows as its input size increases.                                                                       |
| Big O notation           | A way to describe the growth rate of an algorithm's time or space requirements.                                                                       |

## **Recursion**

### **What is recursion?**

Recursion is a programming technique in which a function calls itself to solve a problem.

Instead of solving the entire problem at once, the function breaks it into smaller versions of the same problem.

Consider this task:

Print numbers from 5 down to 1.

You can solve it using a loop:

```
for (let i = 5; i >= 1; i--) {
  console.log(i);
}
```

You can also solve it using recursion:

```
function countDown(n) {
  if (n === 0) {
    return;
  }

  console.log(n);
  countDown(n - 1);
}

countDown(5);
```

Output:

```
5
4
3
2
1
```

### **Two essential parts of recursion**

Every properly designed recursive function needs two parts.

**Base case**

The condition that stops the function from calling itself.

```
if (n === 0) {
  return;
}
```

Without a base case, the function keeps calling itself until JavaScript runs out of call stack space.

**Recursive case**

The part where the function calls itself with a smaller or simpler input.

```
countDown(n - 1);
```

Here, `n` decreases by one each time. This moves the function towards the base case.

### **Understand how recursion executes**

For this call:

```
countDown(3);
```

The execution happens like this:

## **Function calls**

1. `countDown(3)` prints 3 and calls `countDown(2)`.
2. `countDown(2)` prints 2 and calls `countDown(1)`.
3. `countDown(1)` prints 1 and calls `countDown(0)`.
4. `countDown(0)` reaches the base case and returns.

Output: 3, 2, 1

Each function call gets its own execution context. The call stack tracks these calls until they return.

### **Recursion example: Factorial**

First, understand factorial.

The factorial of a positive integer is the product of all positive integers from 1 up to that number.

For example:

4! = 4 * 3 * 2 * 1 = 24

Special rule:

0! = 1

Now let's write a recursive function.

```
function factorial(n) {
  if (n === 0 || n === 1) {
    return 1;
  }

  return n * factorial(n - 1);
}

console.log(factorial(4));
```

Output:

```
24
```

**How does&#x20;**`factorial(4)`**&#x20;work?**

The function keeps calling itself:

```
factorial(4)
4 * factorial(3)

factorial(3)
3 * factorial(2)

factorial(2)
2 * factorial(1)

factorial(1)
Returns 1
```

Now the calls return in reverse order:

```
factorial(1) = 1
factorial(2) = 2 * 1 = 2
factorial(3) = 3 * 2 = 6
factorial(4) = 4 * 6 = 24
```

**Remember the two directions**

Going down

`4 → 3 → 2 → 1`

Returning

`1 → 2 → 6 → 24`

### **Recursion versus iteration**

Iteration means repeating instructions using loops.

Recursion means repeating work through function calls.

| Factor             | Iteration      | Recursion       |
| ------------------ | -------------- | --------------- |
| Repetition         | Loops          | Function calls  |
| Stopping condition | Loop condition | Base case       |
| Memory             | Usually less   | Uses call stack |
| Common risk        | Infinite loop  | Stack overflow  |

Both approaches solve many of the same problems. Recursion is especially useful for trees, graphs and divide-and-conquer algorithms.

### **Common recursion mistakes**

**Mistake 1: Missing base case**

```
function test(n) {
  console.log(n);
  test(n - 1);
}
```

This function never stops on its own. It eventually causes a stack overflow.

**Mistake 2: Not moving towards the base case**

```
function test(n) {
  if (n === 0) return;

  test(n);
}
```

The value never changes. The base case is never reached.

**Mistake 3: Forgetting to return the recursive result**

```
function factorial(n) {
  if (n === 1) return 1;

  n * factorial(n - 1);
}
```

This function calculates the multiplication but does not return the result to its caller. The correct statement is:

```
return n * factorial(n - 1);
```

### **Another interview example: Sum of numbers using recursion**

Task: Find the sum of numbers from 1 to 5.

Expected result:

1+2+3+4+5=15

Code:

```
function sum(n) {
  if (n === 0) {
    return 0;
  }

  return n + sum(n - 1);
}

console.log(sum(5));
```

Output:

```
15
```

Execution:

```
sum(5) = 5 + sum(4)
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
sum(1) = 1 + sum(0)
sum(0) = 0
```

Returning:

```
1 + 0  = 1
2 + 1  = 3
3 + 3  = 6
4 + 6  = 10
5 + 10 = 15
```

### **Recursion practice questions**

These are useful for checking your understanding.

**Question 1. Predict the output.**

```
function print(n) {
  if (n === 0) return;

  console.log(n);
  print(n - 1);
}

print(4);
```

Answer:

```
4
3
2
1
```

**Question 2. Predict the output.**

```
function calculate(n) {
  if (n === 1) return 1;

  return n + calculate(n - 1);
}

console.log(calculate(4));
```

Answer:

```
10
```

Because 4+3+2+1=10.

**Question 3. What is the base case?**

```
function powerOfTwo(n) {
  if (n === 0) return 1;

  return 2 * powerOfTwo(n - 1);
}
```

Answer: `n === 0`. It stops further function calls.

**Question 4. What happens if a recursive function has no valid stopping condition?**

Answer: It keeps making function calls until the call stack limit is reached, resulting in a stack overflow error.

## **JavaScript Modules**

### **What is a JavaScript module?**

A module is a separate JavaScript file that contains code you want to organize and reuse.

For example, consider an Employee Management System.

You might have:

- `employee.js` for employee-related functions.
- `department.js` for department-related functions.
- `salary.js` for salary calculations.
- `app.js` for the main application.

Instead of writing everything in one file, you divide your code into modules.

### **Why do we use modules?**

Modules help you:

- Reuse code across files.
- Keep code organized.
- Avoid polluting the global scope.
- Maintain large applications.
- Control which functions and variables other files can access.

### **Named exports**

Suppose you have an `employee.js` file.

```

export const employeeName = "Rahul";

export function getEmployeeDetails() {
    return "Employee details loaded";
}

export function calculateSalary(basicSalary, bonus) {
    return basicSalary + bonus;
}

```

The `export` keyword makes selected values available to other modules.

Now import them into `app.js`.

```

import {
    employeeName,
    getEmployeeDetails,
    calculateSalary
} from "./employee.js";

console.log(employeeName);
console.log(getEmployeeDetails());
console.log(calculateSalary(30000, 5000));

```

Output:

```
Rahul
Employee details loaded
35000
```

You can export multiple variables and functions from one file.

### **Default exports**

A module also supports one default export.

`employee.js`

```

export default function getEmployee() {
    return {
        id: 101,
        name: "Rahul",
        role: "Developer"
    };
}

```

`app.js`

```

import getEmployee from "./employee.js";

console.log(getEmployee());

```

Notice the difference:

- Named exports require matching exported names, unless you use an alias.
- Default exports allow you to choose the imported name.

For example:

```
import employee from "./employee.js";
```

This works even though the exported function is named `getEmployee`.

### **Named export vs Default export**

| Named export              | Default export             |
| ------------------------- | -------------------------- |
| Multiple per file         | One per file               |
| Import by exported name   | Import with any local name |
| Uses `{ }` when importing | No `{ }`                   |
| Supports aliases          | No import alias needed     |

You can combine named and default exports in one module.

### **Import aliases**

You can rename an imported value.

```
import { calculateSalary as getSalary } from "./employee.js";

console.log(getSalary(30000, 5000));
```

You can also rename exports:

```
function calculateSalary() {
    return 35000;
}

export { calculateSalary as getSalary };
```

### **What is the difference between ES Modules and CommonJS?**

JavaScript has two common module systems.

ES Modules:

```
export const name = "Rahul";
import { name } from "./employee.js";
```

CommonJS:

```
const name = "Rahul";

module.exports = { name };
```

Importing with CommonJS:

```
const { name } = require("./employee");
```

| ES Modules                        | CommonJS                            |
| --------------------------------- | ----------------------------------- |
| `import` and `export`             | `require()` and `module.exports`    |
| Standard JavaScript module system | Traditional Node.js module system   |
| Supports static analysis          | Loads modules through `require()`   |
| Supports top-level `await`        | Does not support it in the same way |

Modern frontend applications, including Vue projects built with Vite, commonly use ES Modules.

### **Important interview concepts**

- Each ES module has its own scope.
- Modules run in strict mode automatically.
- Named exports are live bindings. Importers see updates to exported bindings.
- You cannot directly assign a new value to an imported binding.
- Static imports must appear at the top-level of a module.
- Dynamic imports use `import()` and return a Promise.

Example of dynamic import:

```
async function loadEmployeeModule() {
    const employeeModule = await import("./employee.js");

    console.log(employeeModule.employeeName);
}
```

This is useful when you want to load code only when required.

## **Interview questions with answers**

Q1. Can one JavaScript file have multiple default exports?

Answer: No. A module supports only one default export. It supports multiple named exports.

Q2. What happens if you import a named export without curly braces?

Answer: You get a module import error because the syntax does not match the named export.

Q3. What is dynamic import?

Answer: Dynamic import loads a module when needed using `import()`. It returns a Promise.

Q4. Why do we use modules instead of putting all code in one file?

Answer: Modules improve organization, reuse, maintainability and separation of concerns.

Q5. Are ES Modules automatically in strict mode?

Answer: Yes. You do not need to write `"use strict"` inside an ES module.

### **Practical coding example**

Suppose your Employee Management System has these files:

```
src/
  employee.js
  salary.js
  app.js
```

`salary.js`

```
export function calculateSalary(basic, bonus) {
    return basic + bonus;
}
```

`employee.js`

```
export const employee = {
    id: 101,
    name: "Rahul"
};
```

`app.js`

```
import { employee } from "./employee.js";
import { calculateSalary } from "./salary.js";

const salary = calculateSalary(30000, 5000);

console.log(employee.name);
console.log(salary);
```

Output:

```
Rahul
35000
```

You have now seen how separate files work together.

## **Error Handling**

Error handling helps you detect errors and prevent your application from crashing unexpectedly.

For example, in your Employee Management System:

- An employee ID might not exist.
- An API request might fail.
- A user might enter invalid salary data.
- A calculation might receive an unexpected value.

JavaScript provides `try`, `catch`, `finally` and `throw` to handle these situations.

## **What is an error?**

An error is a problem that occurs while JavaScript executes your code.

Consider:

```
console.log(employeeName);
```

If `employeeName` was never declared, JavaScript throws:

```
ReferenceError: employeeName is not defined
```

The program stops executing at that point unless you handle the error.

## **Types of JavaScript errors**

There are several built-in error types.

| Error          | Meaning                                    |
| -------------- | ------------------------------------------ |
| SyntaxError    | Invalid JavaScript syntax                  |
| ReferenceError | Accessing an undeclared variable           |
| TypeError      | Performing an invalid operation on a value |
| RangeError     | Using a value outside its allowed range    |
| URIError       | Incorrect use of URI functions             |
| EvalError      | Related to incorrect use of `eval()`       |

Examples:

SyntaxError:

```
if (true {
    console.log("Hello");
}
```

The closing parenthesis is missing.

ReferenceError:

```
console.log(age);
```

`age` has not been declared.

TypeError:

```
const employee = null;

console.log(employee.name);
```

You cannot access a property on `null`.

RangeError:

```
const numbers = new Array(-5);
```

An array length cannot be negative.

## **What is try...catch?**

`try...catch` lets you handle runtime errors without allowing them to terminate the rest of the program.

Syntax:

```
try {
    // Code that might throw an error
} catch (error) {
    // Code that handles the error
}
```

Example:

```
try {
    const result = 10 / 0;

    console.log(result);

    console.log(employeeName);
} catch (error) {
    console.log("Something went wrong");
    console.log(error.message);
}

console.log("Application continues");
```

Output:

```
Infinity
Something went wrong
employeeName is not defined
Application continues
```

Notice:

1. JavaScript executes the `try` block.
2. `10 / 0` produces `Infinity`. It does not throw an error.
3. JavaScript encounters the undeclared variable.
4. It immediately moves to the `catch` block.
5. It skips the remaining statements in `try`.
6. Execution continues after `catch`.

Important: `try...catch` does not catch every possible error. For example, it does not automatically catch errors thrown later inside an asynchronous callback.

## **Understanding the error object**

The `catch` block receives an error object.

Three useful properties are:

```
try {
    console.log(employee.name);
} catch (error) {
    console.log(error.name);
    console.log(error.message);
    console.log(error.stack);
}
```

- `error.name`: Type of error.
- `error.message`: Description of the error.
- `error.stack`: Stack trace showing where the error occurred.

## **What is finally?**

The `finally` block executes after `try` and `catch`, whether an error occurs or not.

Syntax:

```
try {
    // Risky code
} catch (error) {
    // Handle error
} finally {
    // Cleanup code
}
```

Example:

```
try {
    console.log("Fetching employee data");

    throw new Error("Server unavailable");
} catch (error) {
    console.log(error.message);
} finally {
    console.log("Request completed");
}
```

Output:

```
Fetching employee data
Server unavailable
Request completed
```

Even if there is no error:

```
try {
    console.log("Employee data loaded");
} catch (error) {
    console.log(error.message);
} finally {
    console.log("Cleanup completed");
}
```

Output:

```
Employee data loaded
Cleanup completed
```

Common use cases:

- Closing database connections.
- Releasing resources.
- Hiding loading indicators.
- Cleaning up temporary operations.

Important: A `return` inside `finally` overrides a previous `return` or can suppress an error. Avoid returning from `finally` in normal application code.

## **What is throw?**

The `throw` keyword lets you create and raise your own errors.

Example:

```
const salary = -5000;

if (salary < 0) {
    throw new Error("Salary cannot be negative");
}

console.log("Salary is valid");
```

Output:

```
Error: Salary cannot be negative
```

The program stops at the thrown error unless something catches it.

You can combine `throw` with `try...catch`:

```
try {
    const salary = -5000;

    if (salary < 0) {
        throw new Error("Salary cannot be negative");
    }

    console.log("Salary is valid");
} catch (error) {
    console.log(error.message);
}
```

Output:

```
Salary cannot be negative
```

## **Custom errors**

You can create your own error classes to represent specific application problems.

For example:

```
class InvalidSalaryError extends Error {
    constructor(message) {
        super(message);
        this.name = "InvalidSalaryError";
    }
}
```

Use the custom error:

```
function calculateSalary(salary) {
    if (salary < 0) {
        throw new InvalidSalaryError(
            "Salary must be greater than or equal to zero"
        );
    }

    return salary + 5000;
}

try {
    console.log(calculateSalary(-1000));
} catch (error) {
    console.log(error.name);
    console.log(error.message);
}
```

Output:

```
InvalidSalaryError
Salary must be greater than or equal to zero
```

Why use custom errors?

Imagine your application has different problems:

- Invalid employee ID.
- Invalid salary.
- Employee not found.
- Unauthorized access.

Custom error classes help you identify and handle each situation separately.

## **Error handling with Promises**

Promises introduce another important error-handling mechanism.

Example:

```
fetchEmployee()
    .then((employee) => {
        console.log(employee);
    })
    .catch((error) => {
        console.log("Failed to fetch employee");
        console.log(error.message);
    });
```

The `.catch()` handles a rejection in the Promise chain.

You can also use `try...catch` with `async/await`.

```
async function loadEmployee() {
    try {
        const employee = await fetchEmployee();

        console.log(employee);
    } catch (error) {
        console.log("Failed to fetch employee");
        console.log(error.message);
    }
}
```

Important distinction:

- A rejected Promise is not caught by a surrounding synchronous `try...catch` unless you `await` it or otherwise handle its rejection.
- An error thrown inside an `async` function becomes a rejected Promise.

## **Practical example: Employee validation**

Let's build a small validation function.

```
function addEmployee(name, salary) {
    try {
        if (!name) {
            throw new Error("Employee name is required");
        }

        if (typeof salary !== "number") {
            throw new TypeError("Salary must be a number");
        }

        if (salary <= 0) {
            throw new Error("Salary must be positive");
        }

        return {
            name: name,
            salary: salary
        };

    } catch (error) {
        console.log(error.name + ": " + error.message);
        return null;
    }
}

console.log(addEmployee("Rahul", 30000));
console.log(addEmployee("", 30000));
console.log(addEmployee("Priya", -5000));
```

Output:

```
{ name: "Rahul", salary: 30000 }
Error: Employee name is required
Error: Salary must be positive
```

In a real application, you might let the error reach a central error handler rather than catching it inside every function.

## **Interview questions with answers**

Q1. What is the difference between `throw` and `try...catch`?

Answer:

- `throw` raises an error.
- `try...catch` handles an error.

Q2. Does `finally` execute if there is a return statement inside `try`?

Answer: Yes. The `finally` block normally executes before the function returns.

Q3. Can we use `try` without `catch`?

Answer: Yes, if you provide a `finally` block.

```
try {
    console.log("Working");
} finally {
    console.log("Cleanup");
}
```

Q4. Can we have multiple catch blocks in JavaScript?

Answer: No. JavaScript allows one `catch` block per `try`. Use conditional checks inside it to handle different error types.

Q5. Does `try...catch` catch errors inside `setTimeout()` callbacks?

Answer: No, not when the callback executes later.

```
try {
    setTimeout(() => {
        throw new Error("Something went wrong");
    }, 1000);
} catch (error) {
    console.log("Caught");
}
```

The outer `catch` does not catch this error because the callback runs after the synchronous `try...catch` has finished.

Q6. What is the difference between `throw new Error()` and `throw "error"`?

Answer: `throw new Error()` creates a proper error object with a name, message and stack trace. Throwing a string lacks those useful error properties. Prefer throwing Error objects.

Q7. How do you handle errors in an async function?

Answer: Use `try...catch` around the awaited operation.

```
async function getData() {
    try {
        const response = await fetch("/api/employees");

        if (!response.ok) {
            throw new Error("Request failed");
        }

        return await response.json();
    } catch (error) {
        console.log(error.message);
    }
}
```

Notice that `fetch()` does not reject for HTTP errors such as 404 or 500. Check `response.ok` yourself.

## **Key points to remember**

- `try` contains code that might fail.
- `catch` handles thrown errors.
- `finally` runs for cleanup.
- `throw` raises an error.
- Custom errors help distinguish application problems.
- Use `try...catch` with `await` to handle rejected Promises.
- Prefer throwing Error objects instead of strings.

## **Topic 3: Iterators and Generators**

## **What is iteration?**

Iteration means accessing values one after another.

Consider an array:

```
const employees = ["Rahul", "Priya", "Arun"];
```

You can access its values using a loop:

```
for (const employee of employees) {
    console.log(employee);
}
```

Output:

```
Rahul
Priya
Arun
```

Each time the loop runs, it accesses the next value.

This process is called iteration.

## **What is an iterable?**

An iterable is an object that follows JavaScript's iterable protocol.

In simple terms, an iterable is an object that provides a method named `Symbol.iterator`.

Examples of built-in iterables:

- Arrays
- Strings
- Maps
- Sets
- Typed arrays

Example:

```
const name = "CHAT";

for (const letter of name) {
    console.log(letter);
}
```

Output:

```
C
H
A
T
```

A plain object is not iterable by default.

```
const employee = {
    name: "Rahul",
    age: 25
};

for (const value of employee) {
    console.log(value);
}
```

This throws a TypeError because the object does not implement the iterable protocol.

## **What is an iterator?**

An iterator is an object that produces values one at a time.

It must have a `next()` method.

Every call to `next()` returns an object containing:

- `value`: The current value.
- `done`: Whether iteration has finished.

Example:

```
const numbers = [10, 20, 30];

const iterator = numbers[Symbol.iterator]();

console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
```

Output:

```
{ value: 10, done: false }
{ value: 20, done: false }
{ value: 30, done: false }
{ value: undefined, done: true }
```

Let's understand what happens.

| Call            | Value     | Done  |
| --------------- | --------- | ----- |
| First `next()`  | 10        | false |
| Second `next()` | 20        | false |
| Third `next()`  | 30        | false |
| Fourth `next()` | undefined | true  |

The iterator remembers its current position.

It does not start from the beginning on every call.

## **What is Symbol.iterator?**

`Symbol.iterator` is a built-in JavaScript symbol used to define an object's default iteration behavior.

For example:

```
const numbers = [10, 20, 30];

console.log(numbers[Symbol.iterator]);
```

This gives you the iterator method.

Calling it creates an iterator:

```
const iterator = numbers[Symbol.iterator]();
```

You can now retrieve values with `next()`.

Important distinction:

- Iterable: An object that provides `Symbol.iterator`.
- Iterator: An object that provides `next()`.

An object can be both iterable and an iterator, but they are not the same concept.

## **Creating your own iterator**

You can create an iterator without using arrays or built-in iteration methods.

Let's create an iterator that produces numbers from 1 to 3.

```
const myIterator = {
    current: 1,

    next() {
        if (this.current <= 3) {
            return {
                value: this.current++,
                done: false
            };
        }

        return {
            value: undefined,
            done: true
        };
    }
};

console.log(myIterator.next());
console.log(myIterator.next());
console.log(myIterator.next());
console.log(myIterator.next());
```

Output:

```
{ value: 1, done: false }
{ value: 2, done: false }
{ value: 3, done: false }
{ value: undefined, done: true }
```

We manually created the iterator logic.

However, this object is not iterable yet because it does not provide `Symbol.iterator`.

Let's add it:

```
const myIterable = {
    start: 1,
    end: 3,

    [Symbol.iterator]() {
        let current = this.start;
        const end = this.end;

        return {
            next() {
                if (current <= end) {
                    return {
                        value: current++,
                        done: false
                    };
                }

                return {
                    value: undefined,
                    done: true
                };
            }
        };
    }
};

for (const number of myIterable) {
    console.log(number);
}
```

Output:

```
1
2
3
```

Now our custom object works with `for...of`.

## **What is a generator?**

A generator is a special JavaScript function that produces values one at a time.

You define a generator using `function*`.

It uses the `yield` keyword to pause execution and produce a value.

Example:

```
function* generateNumbers() {
    yield 10;
    yield 20;
    yield 30;
}

const generator = generateNumbers();

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
```

Output:

```
{ value: 10, done: false }
{ value: 20, done: false }
{ value: 30, done: false }
{ value: undefined, done: true }
```

Notice how similar this looks to our manually created iterator.

That is because a generator automatically creates an iterator for you.

## **Understanding yield**

`yield` pauses the generator function and returns a value.

Consider:

```
function* employeeGenerator() {
    console.log("First step");

    yield "Rahul";

    console.log("Second step");

    yield "Priya";

    console.log("Third step");

    yield "Arun";
}

const employees = employeeGenerator();

console.log(employees.next());
console.log(employees.next());
console.log(employees.next());
console.log(employees.next());
```

Output:

```
First step
{ value: "Rahul", done: false }

Second step
{ value: "Priya", done: false }

Third step
{ value: "Arun", done: false }

{ value: undefined, done: true }
```

Let's understand the execution:

1. Calling `employeeGenerator()` does not execute its body immediately.
2. The first `next()` starts execution.
3. It reaches the first `yield` and pauses.
4. The second `next()` resumes from where it paused.
5. This continues until the function finishes.

The generator remembers its execution state between calls.

## **Difference between return and yield**

This is important for interviews.

`return` ends the generator.

`yield` pauses the generator and allows it to continue later.

Example:

```
function* testGenerator() {
    yield 10;
    return 20;
    yield 30;
}

const generator = testGenerator();

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
```

Output:

```
{ value: 10, done: false }
{ value: 20, done: true }
{ value: undefined, done: true }
```

Why didn't we get 30?

Because `return 20` ended the generator. The next `yield` never executes.

## **Passing values into a generator**

You can also pass a value into a generator through `next(value)`.

Example:

```
function* calculate() {
    const result = yield 10;

    yield result * 2;
}

const generator = calculate();

console.log(generator.next());
console.log(generator.next(5));
```

Output:

```
{ value: 10, done: false }
{ value: 10, done: false }
```

How does this work?

First call:

```
generator.next();
```

The generator pauses at:

```
const result = yield 10;
```

It produces `10`.

Second call:

```
generator.next(5);
```

The value `5` becomes the result of the paused `yield` expression.

Therefore:

```
const result = 5;
```

Then:

```
yield result * 2;
```

Produces `10`.

Important: The value passed to the first `next()` call is ignored because the generator has not started yet.

## **Using generators with for...of**

Generators are automatically iterable.

Example:

```
function* generateEmployees() {
    yield "Rahul";
    yield "Priya";
    yield "Arun";
}

for (const employee of generateEmployees()) {
    console.log(employee);
}
```

Output:

```
Rahul
Priya
Arun
```

The `for...of` loop repeatedly calls `next()` until `done` becomes true.

## **Practical example: Employee ID generator**

Suppose your application needs to generate employee IDs one at a time.

```
function* employeeIdGenerator() {
    let id = 1001;

    while (true) {
        yield id++;
    }
}

const generateId = employeeIdGenerator();

console.log(generateId.next().value);
console.log(generateId.next().value);
console.log(generateId.next().value);
```

Output:

```
1001
1002
1003
```

This is an infinite generator. It produces an ID whenever you request the next value.

It does not generate all IDs in advance.

## **Why use generators?**

Generators are useful when:

- You want to generate values on demand.
- You want to avoid storing a large collection in memory.
- You are processing data streams.
- You need custom iteration behavior.
- You want to pause and resume execution.

For example, suppose you need to generate one million numbers.

Creating an array stores all one million numbers in memory.

A generator produces each number when requested, so it does not need to store the entire sequence.

This is called lazy evaluation.

## **Iterator vs Generator**

| Iterator                           | Generator                          |
| ---------------------------------- | ---------------------------------- |
| Object with `next()`               | Function declared with `function*` |
| You write iteration logic manually | JavaScript manages iteration state |
| Returns `{ value, done }`          | Returns `{ value, done }`          |
| Can implement `Symbol.iterator`    | Automatically iterable             |
| More manual code                   | Less code                          |

Remember: Every generator object is an iterator and an iterable.

## **Interview questions with answers**

Q1. What is an iterator?

Answer: An object with a `next()` method that returns an object containing `value` and `done`.

Q2. What is an iterable?

Answer: An object that implements the `Symbol.iterator` method and returns an iterator.

Q3. What is a generator?

Answer: A special function declared with `function*` that can pause and resume execution using `yield`.

Q4. Does a generator execute immediately when called?

Answer: No. Calling it creates a generator object. Its body starts executing when `next()` is called.

Q5. What is the difference between `yield` and `return`?

Answer: `yield` pauses execution. `return` completes the generator.

Q6. Can we use `for...of` with a generator?

Answer: Yes. Generator objects are iterable.

Q7. What is lazy evaluation?

Answer: Lazy evaluation means calculating or producing a value only when it is requested.

Q8. Can a generator produce infinite values?

Answer: Yes. An infinite loop inside a generator works because each `yield` pauses execution until the next request.

Q9. What happens when `next()` is called after a generator finishes?

Answer: It returns `{ value: undefined, done: true }`.

Q10. What is the difference between an iterable and an iterator?

Answer: An iterable provides `Symbol.iterator`. An iterator provides `next()`. A generator object provides both.

## **Coding interview examples**

### **Problem 1: Generate even numbers from 2 to 10**

Solution:

```
function* evenNumbers() {
    for (let number = 2; number <= 10; number += 2) {
        yield number;
    }
}

for (const number of evenNumbers()) {
    console.log(number);
}
```

Output:

```
2
4
6
8
10
```

Explanation:

- The loop starts at 2.
- Each iteration increases the number by 2.
- `yield` produces the current number.
- The generator pauses until the next request.

Time complexity: O(1) per generated number.

Auxiliary space: O(1).

### **Problem 2: Create a custom iterable for an employee list**

Solution:

```
const employeeList = {
    employees: ["Rahul", "Priya", "Arun"],

    [Symbol.iterator]() {
        let index = 0;
        const employees = this.employees;

        return {
            next() {
                if (index < employees.length) {
                    return {
                        value: employees[index++],
                        done: false
                    };
                }

                return {
                    value: undefined,
                    done: true
                };
            }
        };
    }
};

for (const employee of employeeList) {
    console.log(employee);
}
```

Output:

```
Rahul
Priya
Arun
```

Explanation:

- `Symbol.iterator` creates an iterator.
- `index` tracks the current position.
- `next()` returns one employee.
- Once all employees are processed, `done` becomes true.

Time complexity: O(n) for the full iteration.

Auxiliary space: O(1), excluding the existing employee array.

## **Important points to remember**

- Iterable means an object supports `Symbol.iterator`.
- Iterator means an object supports `next()`.
- Generators use `function*`.
- `yield` pauses execution.
- `return` ends execution.
- Generators automatically create iterators.
- Generators support lazy evaluation.

## **Topic 4: Map, Set, WeakMap and WeakSet**

These four data structures help you store and manage data efficiently.

## **What is Map?**

A `Map` is a collection of key-value pairs.

It is similar to an object, but it offers more flexible keys and built-in methods for managing entries.

Example:

```
const employee = new Map();

employee.set("id", 101);
employee.set("name", "Rahul");
employee.set("salary", 30000);

console.log(employee);
```

Output:

```
Map(3) {
  'id' => 101,
  'name' => 'Rahul',
  'salary' => 30000
}
```

### **Important Map methods**

| Method            | Purpose                    |
| ----------------- | -------------------------- |
| `set(key, value)` | Add or update an entry     |
| `get(key)`        | Retrieve a value           |
| `has(key)`        | Check whether a key exists |
| `delete(key)`     | Remove an entry            |
| `clear()`         | Remove all entries         |
| `size`            | Get the number of entries  |

Example:

```
const employee = new Map();

employee.set("id", 101);
employee.set("name", "Rahul");

console.log(employee.get("name")); // Rahul
console.log(employee.has("id"));   // true
console.log(employee.size);        // 2

employee.delete("id");

console.log(employee.size);        // 1
```

Remember: `size` is a property, not a method. Use `employee.size`, not `employee.size()`.

## **Map vs Object**

Both store key-value pairs, but they behave differently.

```
const employeeObject = {
    name: "Rahul",
    age: 25
};
```

Equivalent Map:

```
const employeeMap = new Map();

employeeMap.set("name", "Rahul");
employeeMap.set("age", 25);
```

| Feature                      | Object                                  | Map                                 |
| ---------------------------- | --------------------------------------- | ----------------------------------- |
| Keys                         | Strings and Symbols                     | Any value                           |
| Size                         | Calculate manually                      | Built-in `size`                     |
| Iteration                    | Not directly iterable with `for...of`   | Directly iterable                   |
| Key order                    | Defined property-order rules            | Insertion order                     |
| Built-in methods             | General object methods                  | `set`, `get`, `has`, `delete`       |
| Frequent additions/deletions | Works, but not its main specialized API | Designed for frequent entry changes |

### **Important: Map supports object keys**

This is one of its biggest differences.

```
const employee1 = { id: 101 };
const employee2 = { id: 102 };

const employeeMap = new Map();

employeeMap.set(employee1, "Rahul");
employeeMap.set(employee2, "Priya");

console.log(employeeMap.get(employee1)); // Rahul
console.log(employeeMap.get(employee2)); // Priya
```

Objects are compared by reference, not by their contents.

For example:

```
console.log(employeeMap.get({ id: 101 }));
```

Output:

```
undefined
```

Why?

The newly created `{ id: 101 }` is a different object from `employee1`.

## **How does Map compare keys?**

Map uses SameValueZero equality for keys.

Important examples:

```
const map = new Map();

map.set(10, "Number");
map.set("10", "String");

console.log(map.size); // 2

console.log(map.get(10));   // Number
console.log(map.get("10")); // String
```

A number and a string are different keys.

But:

```
const map = new Map();

map.set(NaN, "Found");

console.log(map.get(NaN)); // Found
```

`NaN` is treated as equal to itself for Map key matching.

Also, `+0` and `-0` are treated as the same key.

## **Iterating over a Map**

A Map preserves insertion order.

```
const employeeMap = new Map();

employeeMap.set("id", 101);
employeeMap.set("name", "Rahul");
employeeMap.set("salary", 30000);

for (const [key, value] of employeeMap) {
    console.log(key, value);
}
```

Output:

```
id 101
name Rahul
salary 30000
```

Other iteration methods:

```
employeeMap.keys();    // Iterator of keys
employeeMap.values();  // Iterator of values
employeeMap.entries(); // Iterator of key-value pairs
```

You can also use:

```
employeeMap.forEach((value, key) => {
    console.log(key, value);
});
```

Notice the callback argument order: value first, key second.

## **What is Set?**

A `Set` is a collection of unique values.

It does not allow duplicate values.

Example:

```
const numbers = new Set();

numbers.add(10);
numbers.add(20);
numbers.add(10);
numbers.add(30);

console.log(numbers);
```

Output:

```
Set(3) { 10, 20, 30 }
```

The second occurrence of `10` is ignored.

### **Set methods**

| Method          | Purpose                      |
| --------------- | ---------------------------- |
| `add(value)`    | Add a value                  |
| `has(value)`    | Check whether a value exists |
| `delete(value)` | Remove a value               |
| `clear()`       | Remove all values            |
| `size`          | Number of unique values      |

Example:

```
const employees = new Set(["Rahul", "Priya", "Arun"]);

console.log(employees.has("Rahul")); // true
console.log(employees.size);         // 3

employees.delete("Priya");

console.log(employees.size);         // 2
```

## **Removing duplicate values using Set**

This is a common JavaScript interview question.

Problem: Remove duplicate numbers from an array.

Input:

```
const numbers = [10, 20, 10, 30, 20, 40];
```

Solution:

```
const uniqueNumbers = [...new Set(numbers)];

console.log(uniqueNumbers);
```

Output:

```
[10, 20, 30, 40]
```

Explanation:

1. `new Set(numbers)` creates a collection of unique values.
2. The spread operator `...` extracts those values.
3. The array brackets create a new array.

Time complexity: O(n) expected.

Space complexity: O(n).

## **How does Set compare values?**

Set uses SameValueZero equality.

Primitive values are compared by value.

Objects are compared by reference.

Example:

```
const set = new Set();

set.add(10);
set.add(10);

console.log(set.size); // 1
```

But:

```
const set = new Set();

set.add({ id: 101 });
set.add({ id: 101 });

console.log(set.size); // 2
```

Why?

Each object literal creates a separate object in memory.

Even though their contents are identical, their references differ.

## **Map vs Set**

| Map                          | Set                   |
| ---------------------------- | --------------------- |
| Stores key-value pairs       | Stores unique values  |
| Uses `set(key, value)`       | Uses `add(value)`     |
| Retrieve values with `get()` | No `get()` method     |
| Keys must be unique          | Values must be unique |
| Uses `size`                  | Uses `size`           |

Practical examples:

- Map: Employee ID mapped to employee details.
- Set: Unique employee IDs.
- Map: Product ID mapped to stock quantity.
- Set: Unique product categories.

## **What is WeakMap?**

A `WeakMap` is similar to a Map, but it holds its object keys weakly.

This is mainly useful for memory management.

First, understand a normal Map:

```
let employee = {
    name: "Rahul"
};

const employeeMap = new Map();

employeeMap.set(employee, "Employee data");

employee = null;
```

Even though we set `employee` to `null`, the Map still holds a strong reference to the original object.

Therefore, the object remains reachable through the Map.

Now consider WeakMap:

```
let employee = {
    name: "Rahul"
};

const employeeMap = new WeakMap();

employeeMap.set(employee, "Employee data");

employee = null;
```

Now the WeakMap does not keep the object alive by itself.

If no other strong references to the object exist, it becomes eligible for garbage collection.

Important: Garbage collection is automatic. You cannot predict exactly when it will happen.

### **WeakMap restrictions**

- Keys must be objects or non-registered symbols.
- Values can be any type.
- No `size` property.
- Cannot iterate over entries.
- No `keys()`, `values()` or `entries()` methods.
- Supports `set()`, `get()`, `has()` and `delete()`.

Example:

```
const weakMap = new WeakMap();

const employee = { id: 101 };

weakMap.set(employee, "Private employee data");

console.log(weakMap.get(employee)); // Private employee data
console.log(weakMap.has(employee)); // true
```

This is invalid:

```
weakMap.set("employee", "Rahul");
```

It throws a TypeError because a string is not a valid WeakMap key.

## **Practical WeakMap example**

Suppose you want to store additional internal information about employee objects without adding properties directly to them.

```
const employeeDetails = new WeakMap();

const employee = {
    id: 101,
    name: "Rahul"
};

employeeDetails.set(employee, {
    accessLevel: "Admin",
    internalCode: "EMP101"
});

console.log(employeeDetails.get(employee));
```

Output:

```
{
    accessLevel: "Admin",
    internalCode: "EMP101"
}
```

The internal information stays outside the employee object.

This is useful for associating metadata with objects without extending their visible structure.

However, WeakMap is not a security or privacy boundary. Code holding the WeakMap can still retrieve its values.

## **What is WeakSet?**

A `WeakSet` is similar to a Set, but it stores objects weakly.

Example:

```
const weakSet = new WeakSet();

const employee1 = { id: 101 };
const employee2 = { id: 102 };

weakSet.add(employee1);
weakSet.add(employee2);

console.log(weakSet.has(employee1)); // true
```

You cannot add primitive values.

```
weakSet.add(100);
```

This throws a TypeError.

### **WeakSet restrictions**

- Stores objects and non-registered symbols.
- Values are held weakly.
- No `size` property.
- Cannot be iterated.
- No `forEach()`.
- Supports `add()`, `has()` and `delete()`.

## **Practical WeakSet example**

Suppose you want to track which employee objects have already been processed.

```
const processedEmployees = new WeakSet();

const employee1 = { id: 101, name: "Rahul" };
const employee2 = { id: 102, name: "Priya" };

processedEmployees.add(employee1);

console.log(processedEmployees.has(employee1)); // true
console.log(processedEmployees.has(employee2)); // false
```

You can check whether an employee object has already been processed.

The WeakSet does not keep an otherwise unreachable employee object alive.

## **Map vs WeakMap vs Set vs WeakSet**

| Feature               | Map                       | WeakMap               | Set                      | WeakSet                 |
| --------------------- | ------------------------- | --------------------- | ------------------------ | ----------------------- |
| Stores                | Key-value pairs           | Key-value pairs       | Unique values            | Unique objects          |
| Object keys/values    | Yes                       | Keys only             | Objects allowed          | Objects only            |
| Primitive keys/values | Yes                       | No primitive keys     | Yes                      | No primitive values     |
| Strong references     | Yes                       | No for keys           | Yes                      | No for values           |
| Iterable              | Yes                       | No                    | Yes                      | No                      |
| Size property         | Yes                       | No                    | Yes                      | No                      |
| Garbage collection    | Entries retain references | Keys can be collected | Values retain references | Values can be collected |

A registered symbol created using `Symbol.for()` is not a valid WeakMap key or WeakSet value. Non-registered symbols are supported in modern JavaScript engines.

## **Common interview questions with answers**

Q1. What is the difference between Map and Object?

Answer: Map supports keys of any type, has a built-in size property and is directly iterable. Object keys are strings or symbols and objects have different property-order rules.

Q2. Can a Map have an object as a key?

Answer: Yes. Map supports objects, functions and other values as keys. Object keys are compared by reference.

Q3. Does Set allow duplicate values?

Answer: No. Set stores unique values according to SameValueZero equality.

Q4. Why do we use WeakMap?

Answer: WeakMap associates data with object keys without keeping those objects alive solely because of the association.

Q5. Why can't we iterate over a WeakMap?

Answer: Its keys can disappear through garbage collection at unpredictable times. Exposing iteration or size would make its contents dependent on garbage-collection timing.

Q6. Can WeakMap use a string as a key?

Answer: No. WeakMap keys must be objects or non-registered symbols.

Q7. What is the difference between WeakMap and WeakSet?

Answer: WeakMap stores key-value pairs with weak keys. WeakSet stores unique objects with weak references.

Q8. Does setting a variable to `null` immediately destroy its object?

Answer: No. It removes that variable's reference. The object becomes eligible for garbage collection only if no other strong references keep it reachable.

Q9. Which is better for removing duplicates from an array, Map or Set?

Answer: Set, because it directly stores unique values.

Q10. Does Map preserve insertion order?

Answer: Yes. Map iteration follows the order in which keys were first inserted. Updating an existing key does not move it to the end.

## **Coding interview problems**

### **Problem 1: Count the frequency of each number**

Input:

```
const numbers = [1, 2, 2, 3, 1, 2];
```

Solution:

```
function countFrequency(numbers) {
    const frequency = new Map();

    for (const number of numbers) {
        frequency.set(
            number,
            (frequency.get(number) || 0) + 1
        );
    }

    return frequency;
}

console.log(countFrequency(numbers));
```

Output:

```
Map(3) {
  1 => 2,
  2 => 3,
  3 => 1
}
```

Explanation:

- Start with an empty Map.
- For each number, check its current count.
- If it exists, increase the count.
- Otherwise, start its count at 1.

Time complexity: O(n) expected.

Space complexity: O(k), where k is the number of distinct values.

### **Problem 2: Find the first non-repeating character**

Input:

```
const text = "swiss";
```

Solution:

```
function firstNonRepeating(text) {
    const frequency = new Map();

    for (const character of text) {
        frequency.set(
            character,
            (frequency.get(character) || 0) + 1
        );
    }

    for (const character of text) {
        if (frequency.get(character) === 1) {
            return character;
        }
    }

    return null;
}

console.log(firstNonRepeating("swiss"));
```

Output:

```
w
```

Explanation:

First pass:

| Character | Frequency |
| --------- | --------- |
| s         | 3         |
| w         | 1         |
| i         | 1         |

Second pass:

- `s` appears three times.
- `w` appears once.
- Return `w`.

Time complexity: O(n) expected.

Space complexity: O(k), where k is the number of distinct characters.

### **Problem 3: Find common elements in two arrays**

Input:

```
const first = [1, 2, 3, 4];
const second = [3, 4, 5, 6];
```

Solution:

```
function findCommon(first, second) {
    const values = new Set(first);
    const result = [];

    for (const number of second) {
        if (values.has(number)) {
            result.push(number);
            values.delete(number);
        }
    }

    return result;
}

console.log(findCommon(first, second));
```

Output:

```
[3, 4]
```

Explanation:

- Store the first array's values in a Set.
- Check each value in the second array.
- If it exists, add it to the result.
- Delete it to avoid returning duplicates.

Time complexity: O(n + m) expected.

Space complexity: O(n + r), where n is the first array size and r is the result size.

## **Final revision**

Remember these distinctions:

- Map: Key-value storage with flexible keys.
- Set: Unique values.
- WeakMap: Object keys that do not stay alive solely because of the WeakMap.
- WeakSet: Objects that do not stay alive solely because of the WeakSet.


## **Symbols and Property Descriptors**

This topic covers two JavaScript features:

1. Symbols, which create unique property keys.
2. Property descriptors, which control how object properties behave.

These concepts are useful when working with complex objects, libraries and JavaScript internals.

# **Symbols**

## **What is a Symbol?**

A Symbol is a primitive data type in JavaScript.

It creates a unique value, often used as an object property key.

Syntax:

```
const id = Symbol();
```

Every call to `Symbol()` creates a unique value.

Example:

```
const symbol1 = Symbol();
const symbol2 = Symbol();

console.log(symbol1 === symbol2);
```

Output:

```
false
```

Even though both symbols look identical, they are different values.

## **Symbols with descriptions**

You can provide a description when creating a Symbol.

```
const employeeId = Symbol("employeeId");
const departmentId = Symbol("departmentId");

console.log(employeeId);
console.log(employeeId.description);
```

Output:

```
Symbol(employeeId)
employeeId
```

The description helps developers understand what the Symbol represents.

Important: The description does not determine uniqueness.

```
const first = Symbol("id");
const second = Symbol("id");

console.log(first === second); // false
```

## **Using Symbols as object property keys**

Consider this object:

```
const employee = {
    name: "Rahul",
    age: 25
};
```

You can add a Symbol property:

```
const employeeId = Symbol("employeeId");

employee[employeeId] = 101;

console.log(employee.name);
console.log(employee[employeeId]);
```

Output:

```
Rahul
101
```

Notice the syntax:

```
employee[employeeId]
```

You must use square brackets.

This will not access the Symbol property:

```
employee.employeeId
```

That looks for a normal string property named `"employeeId"`.

## **Why use Symbols?**

Symbols help avoid property-name collisions.

Imagine two developers independently add properties to the same object.

Developer 1:

```
employee.id = 101;
```

Developer 2:

```
employee.id = "HR";
```

The second assignment overwrites the first.

Using Symbols avoids this collision:

```
const developerOneId = Symbol("id");
const developerTwoId = Symbol("id");

const employee = {};

employee[developerOneId] = 101;
employee[developerTwoId] = "HR";

console.log(employee[developerOneId]); // 101
console.log(employee[developerTwoId]); // HR
```

Both properties coexist.

## **Are Symbol properties visible in loops?**

Consider:

```
const id = Symbol("id");

const employee = {
    name: "Rahul",
    age: 25,
    [id]: 101
};

for (const key in employee) {
    console.log(key);
}
```

Output:

```
name
age
```

Symbol properties are skipped by `for...in`.

They are also skipped by `Object.keys()`.

```
console.log(Object.keys(employee));
```

Output:

```
["name", "age"]
```

But you can retrieve Symbol properties using:

```
console.log(Object.getOwnPropertySymbols(employee));
```

Output:

```
[Symbol(id)]
```

To retrieve all own property keys, including Symbols:

```
console.log(Reflect.ownKeys(employee));
```

This returns both string keys and Symbol keys.

Important: Symbol properties are not private. Other code can retrieve them using reflection methods.

## **What is Symbol.for()?**

JavaScript provides a global Symbol registry.

`Symbol.for()` creates or retrieves a Symbol using a key from this registry.

Example:

```
const first = Symbol.for("employee");
const second = Symbol.for("employee");

console.log(first === second);
```

Output:

```
true
```

Why?

Both calls retrieve the same registered Symbol.

Compare this with:

```
const first = Symbol("employee");
const second = Symbol("employee");

console.log(first === second);
```

Output:

```
false
```

Remember:

- `Symbol()` always creates a new Symbol.
- `Symbol.for()` retrieves or creates a registered Symbol.

You can retrieve its registry key:

```
const id = Symbol.for("employee");

console.log(Symbol.keyFor(id));
```

Output:

```
employee
```

For a normal Symbol:

```
const id = Symbol("employee");

console.log(Symbol.keyFor(id));
```

Output:

```
undefined
```

## **Well-known Symbols**

JavaScript has predefined Symbols that let objects customize built-in language behavior.

Some important ones:

| Symbol                 | Purpose                                                |
| ---------------------- | ------------------------------------------------------ |
| `Symbol.iterator`      | Defines default iteration behavior                     |
| `Symbol.toPrimitive`   | Controls conversion to primitive values                |
| `Symbol.toStringTag`   | Customizes the object tag                              |
| `Symbol.hasInstance`   | Customizes the behavior of `instanceof`                |
| `Symbol.asyncIterator` | Defines asynchronous iteration                         |
| `Symbol.species`       | Controls constructors used by certain built-in methods |

You have already studied `Symbol.iterator` in the previous topic.

Let's see another example.

### **Symbol.toStringTag**

```
const employee = {
    [Symbol.toStringTag]: "Employee"
};

console.log(Object.prototype.toString.call(employee));
```

Output:

```
[object Employee]
```

It customizes the tag returned by `Object.prototype.toString()`.

### **Symbol.hasInstance**

This Symbol customizes how `instanceof` behaves.

```
class Employee {
    static [Symbol.hasInstance](value) {
        return value && value.isEmployee === true;
    }
}

const person = {
    name: "Rahul",
    isEmployee: true
};

console.log(person instanceof Employee);
```

Output:

```
true
```

Normally, `instanceof` checks the prototype chain. Here, the custom `Symbol.hasInstance` method controls the result.

# **Property Descriptors**

## **What is a property descriptor?**

Every ordinary object property has attributes that control its behavior.

For example:

```
const employee = {
    name: "Rahul"
};
```

The `name` property has these attributes:

- `value`: The stored value.
- `writable`: Whether the value can be changed.
- `enumerable`: Whether it appears in normal enumeration.
- `configurable`: Whether the property can be deleted or reconfigured.

Let's understand each one.

## **writable**

`writable` controls whether a property's value can be changed through normal assignment.

Example:

```
const employee = {};

Object.defineProperty(employee, "salary", {
    value: 30000,
    writable: false
});

employee.salary = 50000;

console.log(employee.salary);
```

Output in non-strict code:

```
30000
```

The assignment fails silently.

In strict mode, the assignment throws a TypeError.

Why?

Because `writable` is false.

## **enumerable**

`enumerable` controls whether a property appears in common enumeration operations.

Example:

```
const employee = {};

Object.defineProperty(employee, "id", {
    value: 101,
    enumerable: false
});

employee.name = "Rahul";

console.log(Object.keys(employee));
```

Output:

```
["name"]
```

The `id` property exists, but it does not appear in `Object.keys()`.

You can still access it:

```
console.log(employee.id);
```

Output:

```
101
```

Other common operations that skip non-enumerable properties include:

- `for...in`
- `Object.values()`
- `Object.entries()`
- Object spread

## **configurable**

`configurable` controls whether a property can be deleted or have its descriptor changed.

Example:

```
const employee = {};

Object.defineProperty(employee, "id", {
    value: 101,
    configurable: false
});

delete employee.id;

console.log(employee.id);
```

Output in non-strict code:

```
101
```

The property cannot be deleted.

In strict mode, attempting to delete it throws a TypeError.

A non-configurable property also cannot normally be changed from non-enumerable to enumerable or redefined with incompatible attributes.

Important: `configurable: false` does not automatically make a property's value immutable. If `writable` is true, its value can still be changed.

## **Default descriptor values**

This is an important interview detail.

When you create a property using `Object.defineProperty()`, omitted descriptor flags default to false.

Example:

```
const employee = {};

Object.defineProperty(employee, "id", {
    value: 101
});

console.log(
    Object.getOwnPropertyDescriptor(employee, "id")
);
```

Output:

```
{
    value: 101,
    writable: false,
    enumerable: false,
    configurable: false
}
```

But properties created through normal object literal syntax have different defaults.

```
const employee = {
    id: 101
};

console.log(
    Object.getOwnPropertyDescriptor(employee, "id")
);
```

Output:

```
{
    value: 101,
    writable: true,
    enumerable: true,
    configurable: true
}
```

Remember this distinction.

## **Object.getOwnPropertyDescriptor()**

This method retrieves the descriptor of a property.

Syntax:

```
Object.getOwnPropertyDescriptor(object, propertyName);
```

Example:

```
const employee = {
    name: "Rahul"
};

const descriptor = Object.getOwnPropertyDescriptor(
    employee,
    "name"
);

console.log(descriptor);
```

Output:

```
{
    value: "Rahul",
    writable: true,
    enumerable: true,
    configurable: true
}
```

For all own property descriptors:

```
console.log(
    Object.getOwnPropertyDescriptors(employee)
);
```

## **Object.defineProperty()**

This method creates or modifies a property with specific descriptor attributes.

Example:

```
const employee = {};

Object.defineProperty(employee, "salary", {
    value: 30000,
    writable: true,
    enumerable: true,
    configurable: false
});

console.log(employee.salary);
```

You can update its value because `writable` is true.

But you cannot delete the property because `configurable` is false.

## **Getters and Setters**

JavaScript properties can also use getter and setter functions.

A getter runs when you read a property.

A setter runs when you assign a value to a property.

Example:

```
const employee = {
    firstName: "Rahul",
    lastName: "Kumar",

    get fullName() {
        return this.firstName + " " + this.lastName;
    },

    set fullName(value) {
        const names = value.split(" ");

        this.firstName = names[0];
        this.lastName = names[1];
    }
};

console.log(employee.fullName);

employee.fullName = "Priya Sharma";

console.log(employee.firstName);
console.log(employee.lastName);
```

Output:

```
Rahul Kumar
Priya
Sharma
```

Notice the syntax:

```
employee.fullName
```

You do not use parentheses because `fullName` behaves like a property.

### **Why use getters and setters?**

They help you:

- Validate assigned values.
- Calculate values dynamically.
- Control how properties are accessed.
- Hide internal implementation details.

## **Getter and setter using Object.defineProperty()**

You can define them without object literal syntax.

```
const employee = {
    firstName: "Rahul",
    lastName: "Kumar"
};

Object.defineProperty(employee, "fullName", {
    get() {
        return this.firstName + " " + this.lastName;
    },

    set(value) {
        const names = value.split(" ");

        this.firstName = names[0];
        this.lastName = names[1];
    },

    enumerable: true,
    configurable: true
});

console.log(employee.fullName);

employee.fullName = "Priya Sharma";

console.log(employee.fullName);
```

Output:

```
Rahul Kumar
Priya Sharma
```

Important: A property descriptor uses either a data property configuration (`value` and/or `writable`) or an accessor configuration (`get` and/or `set`). You cannot combine both forms in the same descriptor.

# **Practical JavaScript Object Controls**

## **Object.preventExtensions()**

Prevents new properties from being added to an object.

```
const employee = {
    name: "Rahul"
};

Object.preventExtensions(employee);

employee.age = 25;

console.log(employee.age);
```

Output in non-strict code:

```
undefined
```

Existing properties can still be modified or deleted if their descriptors allow it.

## **Object.seal()**

Prevents adding or deleting properties.

```
const employee = {
    name: "Rahul",
    salary: 30000
};

Object.seal(employee);

employee.salary = 40000;
employee.age = 25;

delete employee.name;

console.log(employee);
```

Output:

```
{
    name: "Rahul",
    salary: 40000
}
```

You can modify existing writable properties, but you cannot add or delete properties.

## **Object.freeze()**

Prevents adding, deleting or changing existing own data-property values through normal assignment.

```
const employee = {
    name: "Rahul",
    salary: 30000
};

Object.freeze(employee);

employee.salary = 50000;
employee.age = 25;

console.log(employee);
```

Output:

```
{
    name: "Rahul",
    salary: 30000
}
```

### **preventExtensions vs seal vs freeze**

| Method                | Add properties | Delete properties    | Change existing data values |
| --------------------- | -------------- | -------------------- | --------------------------- |
| `preventExtensions()` | No             | Yes, if configurable | Yes, if writable            |
| `seal()`              | No             | No                   | Yes, if writable            |
| `freeze()`            | No             | No                   | No                          |

Important: `Object.freeze()` is shallow.

Example:

```
const employee = {
    name: "Rahul",
    address: {
        city: "Hyderabad"
    }
};

Object.freeze(employee);

employee.name = "Priya";
employee.address.city = "Bengaluru";

console.log(employee);
```

Output:

```
{
    name: "Rahul",
    address: {
        city: "Bengaluru"
    }
}
```

The nested object was not frozen.

You would need a carefully implemented deep-freeze function to freeze nested objects too.

# **Interview Questions**

Q1. What is a Symbol in JavaScript?

Answer: A Symbol is a primitive value that is unique. It is often used as an object property key to prevent naming collisions.

Q2. What is the difference between `Symbol()` and `Symbol.for()`?

Answer: `Symbol()` always creates a new Symbol. `Symbol.for()` retrieves or creates a shared Symbol from the global registry.

Q3. Are Symbol properties private?

Answer: No. They are not included in normal enumeration, but reflection methods such as `Object.getOwnPropertySymbols()` can retrieve them.

Q4. What does `writable: false` mean?

Answer: Normal assignment cannot change the property's value. In strict mode, assignment throws a TypeError.

Q5. What does `enumerable: false` mean?

Answer: The property is skipped by common enumeration operations such as `Object.keys()` and `for...in`.

Q6. What does `configurable: false` mean?

Answer: The property cannot be deleted or freely reconfigured.

Q7. What is the difference between a getter and a setter?

Answer:

- Getter runs when a property is read.
- Setter runs when a value is assigned.

Q8. What is the difference between `Object.seal()` and `Object.freeze()`?

Answer: Seal prevents adding and deleting properties but allows modification of writable values. Freeze also prevents modification of existing own data-property values.

Q9. Is Object.freeze() deep or shallow?

Answer: Shallow. Nested objects remain mutable unless they are frozen separately.

Q10. Can you change a non-writable property's value?

Answer: Not through normal assignment. You might still redefine it if it is configurable, subject to descriptor rules. If it is also non-configurable, its value cannot be changed.

# **Coding Interview Examples**

## **Problem 1: Create a read-only employee ID**

Requirement: Create an employee object whose ID cannot be changed through normal assignment.

Solution:

```
const employee = {
    name: "Rahul"
};

Object.defineProperty(employee, "id", {
    value: 101,
    writable: false,
    enumerable: true,
    configurable: false
});

employee.id = 200;

console.log(employee.id);
```

Output:

```
101
```

Explanation:

- `writable: false` prevents value changes.
- `enumerable: true` makes the property appear in enumeration.
- `configurable: false` prevents deletion and reconfiguration.

## **Problem 2: Create a calculated property**

Requirement: Calculate an employee's annual salary from monthly salary.

Solution:

```
const employee = {
    monthlySalary: 30000,

    get annualSalary() {
        return this.monthlySalary * 12;
    }
};

console.log(employee.annualSalary);
```

Output:

```
360000
```

Explanation:

The getter calculates the value whenever you access `annualSalary`.

You do not need to store the annual salary separately.

## **Problem 3: Validate salary using a setter**

Requirement: Do not allow negative salary values.

Solution:

```
const employee = {
    _salary: 30000,

    get salary() {
        return this._salary;
    },

    set salary(value) {
        if (value < 0) {
            throw new Error("Salary cannot be negative");
        }

        this._salary = value;
    }
};

employee.salary = 40000;

console.log(employee.salary);
```

Output:

```
40000
```

If you try:

```
employee.salary = -5000;
```

It throws:

```
Error: Salary cannot be negative
```

The underscore in `_salary` is a naming convention. It does not make the property private.

## **Final revision**

- Symbol creates unique primitive values.
- Symbol properties avoid property-name collisions.
- `Symbol.for()` uses the global Symbol registry.
- Property descriptors control property behavior.
- `writable` controls value modification.
- `enumerable` controls normal enumeration.
- `configurable` controls deletion and reconfiguration.
- Getters read calculated values.
- Setters control assignments.
- `preventExtensions`, `seal` and `freeze` restrict object modification.

## **Memory Management and Garbage Collection**

This topic explains how JavaScript stores data in memory, how it releases unused memory, and why applications sometimes become slow because of memory leaks.

These concepts are important for JavaScript interviews and frontend performance.

# **Understanding Memory**

## **What is memory management?**

When you run JavaScript code, the JavaScript engine needs memory to store:

- Variables.
- Objects and arrays.
- Functions.
- Strings and other values.
- Execution information.

Memory management is the process of allocating memory, using it and releasing it when it is no longer needed.

JavaScript handles most memory management automatically.

You do not manually allocate and free memory like you might in languages such as C.

## **Stack memory and Heap memory**

JavaScript engines commonly use stack-like storage for execution contexts and heap storage for dynamically allocated objects. The exact implementation is engine-dependent.

**Stack memory**

**Function execution**

calculateSalary() local execution data

loadEmployee() execution data

Global execution context

**Heap memory**

**Dynamically allocated data**

Employee object

Employees array

Other objects and functions

Conceptual illustration. Actual memory layout depends on the JavaScript engine.

### **Stack memory**

The stack is used for function execution and related execution information.

Example:

```
function calculateSalary() {
    const salary = 30000;
    const bonus = 5000;

    return salary + bonus;
}

calculateSalary();
```

When `calculateSalary()` runs:

1. JavaScript creates an execution context for the function.
2. It tracks local bindings such as `salary` and `bonus`.
3. It executes the function.
4. The function returns.
5. Its execution context is removed from the active call stack.

### **Heap memory**

The heap is used for dynamically allocated data such as objects and arrays.

Example:

```
const employee = {
    id: 101,
    name: "Rahul",
    salary: 30000
};
```

The object is stored in dynamically allocated memory.

The variable `employee` holds a reference to the object.

Important: Do not assume every primitive always lives on the stack or every object reference always lives on the stack. JavaScript specifications describe behavior, not a mandatory physical memory layout.

## **Understanding references**

Consider:

```
const employee1 = {
    name: "Rahul"
};

const employee2 = employee1;

employee2.name = "Priya";

console.log(employee1.name);
console.log(employee2.name);
```

Output:

```
Priya
Priya
```

Why?

Both variables refer to the same object.

**employee1**

**employee2**

**One shared object**

{ name: "Priya" }

Changing the object through either reference affects the same object.

### **Compare with primitive values**

```
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20
```

Primitive values are copied by value. Reassigning `b` does not change `a`.

This is different from copying an object reference.

## **What is memory allocation?**

Memory allocation means reserving memory to store data.

Example:

```
const employee = {
    id: 101,
    name: "Rahul"
};
```

JavaScript allocates memory for the object.

When you create another object:

```
const department = {
    name: "Engineering"
};
```

JavaScript allocates memory for that object too.

You do not need to request memory manually.

## **What is garbage collection?**

Garbage collection is the process of identifying memory that is no longer reachable and reclaiming it.

Consider:

```
let employee = {
    name: "Rahul"
};

employee = null;
```

Initially, the variable refers to the object.

After assigning `null`, the variable no longer refers to it.

If no other references to the object exist, it becomes eligible for garbage collection.

Important: Eligible for garbage collection does not mean immediately deleted. The JavaScript engine decides when to collect it.

# **How Garbage Collection Works**

## **What is reachability?**

Reachability means whether an object can still be accessed through references starting from certain roots.

Common roots include:

- Global variables.
- Currently executing function contexts.
- Active references maintained by the JavaScript engine.

If an object is reachable from these roots, it must remain available.

Example:

```
let employee = {
    name: "Rahul"
};

let manager = employee;

employee = null;

console.log(manager.name);
```

Output:

```
Rahul
```

Why isn't the object collected?

Because `manager` still references it.

Now:

```
manager = null;
```

If there are no other references, the object becomes eligible for garbage collection.

## **Mark-and-Sweep algorithm**

Modern JavaScript engines commonly use garbage collection techniques based on reachability, including Mark-and-Sweep.

It works in two main stages.

**Step 1: Mark**

The garbage collector starts from reachable roots and marks every object it can reach.

**Global reference**

Reachable

**Employee object**

Reachable

**Department object**

Reachable

**Step 2: Sweep**

The collector reclaims objects that were not marked.

**Unused temporary object**

Unreachable

Unreachable memory becomes eligible for reclamation.

Example:

```
let employee = {
    name: "Rahul"
};

let department = {
    name: "Engineering"
};

employee = null;
department = null;
```

If nothing else references either object, both become eligible for collection.

## **What is a circular reference?**

A circular reference occurs when objects reference each other.

Example:

```
let employee = {};
let manager = {};

employee.manager = manager;
manager.employee = employee;
```

Here:

- Employee references manager.
- Manager references employee.

Does this cause a memory leak?

Not necessarily.

Modern garbage collectors use reachability-based collection. If neither object is reachable from the roots, both can be collected even though they reference each other.

This is an important interview point.

Older reference-counting-only approaches struggled with circular references. Modern JavaScript engines use more advanced garbage collection techniques.

## **What is a memory leak?**

A memory leak happens when an application keeps references to data it no longer needs.

Because the data remains reachable, the garbage collector cannot reclaim it.

Memory leaks increase memory consumption and can cause:

- Slow application performance.
- High memory usage.
- Browser tab instability.
- Application crashes in severe cases.

Let's study common causes.

### **Cause 1: Accidental global variables**

```
function createEmployee() {
    employeeName = "Rahul";
}

createEmployee();
```

Without a declaration, this can create a global property in non-strict classic scripts.

ES modules and strict mode throw a ReferenceError instead.

Better:

```
function createEmployee() {
    const employeeName = "Rahul";
}
```

Always declare your variables using `const` or `let` unless you have a specific reason to do otherwise.

### **Cause 2: Unremoved event listeners**

Consider:

```
const button = document.querySelector("#submit");

function handleClick() {
    console.log("Submitted");
}

button.addEventListener("click", handleClick);
```

If you repeatedly create components and attach listeners without removing them, references and handlers might remain longer than intended.

Better:

```
button.addEventListener("click", handleClick);

// When the component is removed:
button.removeEventListener("click", handleClick);
```

You must use the same function reference when removing the listener.

### **Cause 3: Unremoved timers**

```
const timer = setInterval(() => {
    console.log("Running");
}, 1000);
```

This interval continues running until cleared.

Better:

```
const timer = setInterval(() => {
    console.log("Running");
}, 1000);

// When no longer needed:
clearInterval(timer);
```

The same principle applies to timeouts that have not yet fired.

### **Cause 4: Unnecessary references in arrays**

```
const employees = [];

function addEmployee() {
    const employee = {
        name: "Rahul"
    };

    employees.push(employee);
}
```

Every call adds another object.

If you never remove old entries, the array keeps references to them.

Better:

```
employees.length = 0;
```

Use this only when you intend to remove every entry.

### **Cause 5: Closures retaining unnecessary data**

Closures retain access to their surrounding lexical environment.

Consider:

```
function createHandler() {
    const largeData = new Array(1000000).fill("data");

    return function () {
        console.log("Button clicked");
    };
}

const handler = createHandler();
```

The returned function does not use `largeData`. Modern engines might optimize away unused bindings, so this example does not guarantee a leak.

But if the closure uses a large object, it keeps that object reachable:

```
function createHandler() {
    const largeData = new Array(1000000).fill("data");

    return function () {
        console.log(largeData.length);
    };
}

const handler = createHandler();
```

As long as `handler` remains reachable, its closure needs access to `largeData`.

If you no longer need the handler:

```
handler = null;
```

This requires `handler` to have been declared with `let`, not `const`.

## **What is a closure's relationship with memory?**

You studied closures earlier.

A closure allows a function to retain access to variables from its outer lexical scope.

Example:

```
function counter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const increment = counter();

console.log(increment()); // 1
console.log(increment()); // 2
console.log(increment()); // 3
```

Why does `count` still exist after `counter()` finishes?

Because the returned function still references it.

The closure keeps the necessary binding available.

This is useful for maintaining private state, but unnecessary retained references can contribute to memory leaks.

# **Advanced Memory Concepts**

## **What is a WeakRef?**

A `WeakRef` lets you hold a weak reference to an object.

Unlike a normal reference, a WeakRef does not keep its target object alive by itself.

Example:

```
let employee = {
    name: "Rahul"
};

const weakEmployee = new WeakRef(employee);

console.log(weakEmployee.deref());
```

`deref()` attempts to retrieve the object.

If the object has already been collected, it returns `undefined`.

Important:

- Do not rely on a WeakRef target remaining available.
- Garbage collection timing is unpredictable.
- WeakRef is for specialized memory-management cases, not ordinary application state.

## **What is FinalizationRegistry?**

`FinalizationRegistry` lets you register a callback to run after an object becomes eligible for cleanup and is collected.

Example:

```
const registry = new FinalizationRegistry((value) => {
    console.log("Cleaned up:", value);
});

let employee = {
    name: "Rahul"
};

registry.register(employee, "Employee object");

employee = null;
```

The callback might eventually execute.

But there is no guarantee about exactly when, or even whether, the callback will execute before the application exits.

Do not use it for essential application logic or guaranteed resource cleanup.

## **What is shallow copy vs deep copy from a memory perspective?**

You already studied this topic, but let's connect it to memory.

Shallow copy:

```
const employee1 = {
    name: "Rahul",
    address: {
        city: "Hyderabad"
    }
};

const employee2 = { ...employee1 };

employee2.address.city = "Bengaluru";

console.log(employee1.address.city);
```

Output:

```
Bengaluru
```

Why?

The outer object was copied, but the nested address object is shared.

Deep copy:

```
const employee1 = {
    name: "Rahul",
    address: {
        city: "Hyderabad"
    }
};

const employee2 = structuredClone(employee1);

employee2.address.city = "Bengaluru";

console.log(employee1.address.city);
```

Output:

```
Hyderabad
```

`structuredClone()` creates an independent deep copy for supported values.

It does not support every JavaScript value or preserve every custom object behavior. For example, functions cannot be structured-cloned.

## **What is stack overflow?**

The JavaScript call stack has a finite capacity.

If a function calls itself too many times without reaching a base case, the stack can overflow.

Example:

```
function count() {
    count();
}

count();
```

This produces an error similar to:

```
RangeError: Maximum call stack size exceeded
```

Why?

Each function call adds another execution frame to the call stack.

The calls keep accumulating until the engine reaches its stack limit.

A correct recursive function needs a base case:

```
function count(number) {
    if (number === 0) {
        return;
    }

    console.log(number);

    count(number - 1);
}

count(5);
```

Output:

```
5
4
3
2
1
```

This connects directly to the recursion and complexity topics you studied in DSA.

## **How do you debug memory leaks?**

In frontend development, Chrome DevTools provides useful memory debugging features.

Practical workflow:

1. Open your application in Chrome.
2. Open DevTools using F12.
3. Select the Memory panel.
4. Take a Heap Snapshot.
5. Perform the action suspected of causing a leak.
6. Repeat the action several times.
7. Take another Heap Snapshot.
8. Compare retained objects and memory usage.
9. Inspect objects that remain reachable unexpectedly.

Useful terms:

- Heap Snapshot: A record of objects currently in the JavaScript heap.
- Retained Size: Memory that would become reclaimable if an object and the objects retained through it were removed.
- Shallow Size: Memory directly occupied by an object.
- Detached DOM node: A DOM node removed from the document but still referenced by JavaScript.

A common real-world example is repeatedly opening and closing a modal while old event listeners or DOM references remain.

# **Interview Questions**

Q1. What is garbage collection?

Answer: It is the automatic process of reclaiming memory occupied by objects that are no longer reachable.

Q2. What is the difference between stack and heap memory?

Answer: Stack-like memory supports execution contexts and call frames. Heap memory stores dynamically allocated objects and other data. The exact physical layout depends on the JavaScript engine.

Q3. What is Mark-and-Sweep?

Answer: The garbage collector marks objects reachable from roots, then reclaims unmarked objects.

Q4. Does setting an object to `null` immediately delete it?

Answer: No. It removes one reference. The object becomes eligible for collection only when no strong references keep it reachable.

Q5. Do circular references always cause memory leaks?

Answer: No. Modern JavaScript garbage collectors can collect unreachable groups of objects even if they reference each other.

Q6. What is a memory leak?

Answer: A memory leak occurs when an application unnecessarily retains references to objects it no longer needs.

Q7. Can closures cause memory leaks?

Answer: Yes, if they retain references to large objects or data that the application no longer needs.

Q8. What is WeakMap's relationship with garbage collection?

Answer: WeakMap does not keep its object keys alive solely through its entries. If a key becomes otherwise unreachable, its entry can be removed during garbage collection.

Q9. What is the difference between WeakRef and a normal reference?

Answer: A normal reference keeps an object reachable. A WeakRef does not keep its target alive by itself.

Q10. How do you identify memory leaks in a browser?

Answer: Use Chrome DevTools Memory panel, take heap snapshots, compare them and inspect objects that remain retained unexpectedly.

Q11. What is stack overflow?

Answer: It occurs when the call stack exceeds its available capacity, often because of excessive or infinite recursion.

Q12. Does JavaScript guarantee when garbage collection runs?

Answer: No. Garbage collection timing is controlled by the JavaScript engine.

# **Practical Coding Problems**

## **Problem 1: Identify whether an object is still referenced**

```
let employee1 = {
    name: "Rahul"
};

let employee2 = employee1;

employee1 = null;

console.log(employee2.name);
```

Output:

```
Rahul
```

Explanation:

`employee2` still holds a strong reference to the original object.

Therefore, the object remains reachable.

## **Problem 2: Fix a memory leak caused by an interval**

Problematic code:

```
function startTimer() {
    setInterval(() => {
        console.log("Running");
    }, 1000);
}

startTimer();
```

The interval runs indefinitely.

Improved code:

```
function startTimer() {
    const timer = setInterval(() => {
        console.log("Running");
    }, 1000);

    return function stopTimer() {
        clearInterval(timer);
    };
}

const stop = startTimer();

// When the timer is no longer needed:
stop();
```

Explanation:

- `setInterval()` returns a timer ID.
- The closure retains that ID.
- Calling `stop()` clears the interval.
- The timer stops running.

## **Problem 3: Fix an event listener cleanup problem**

Problematic code:

```
function attachListener(button) {
    button.addEventListener("click", () => {
        console.log("Clicked");
    });
}
```

The anonymous function reference is not stored, making removal difficult.

Improved code:

```
function attachListener(button) {
    function handleClick() {
        console.log("Clicked");
    }

    button.addEventListener("click", handleClick);

    return function cleanup() {
        button.removeEventListener("click", handleClick);
    };
}
```

Usage:

```
const cleanup = attachListener(button);

// When the listener is no longer needed:
cleanup();
```

This pattern is useful in component-based frontend applications.

## **Final revision**

| Concept            | What to remember                                   |
| ------------------ | -------------------------------------------------- |
| Stack              | Function execution and call frames                 |
| Heap               | Dynamically allocated objects                      |
| References         | Variables can refer to the same object             |
| Garbage collection | Reclaims unreachable memory                        |
| Mark-and-Sweep     | Marks reachable objects and reclaims unmarked ones |
| Memory leak        | Unnecessary references keep objects alive          |
| Closure            | Retains access to outer lexical bindings           |
| WeakRef            | Does not keep its target alive                     |
| WeakMap            | Does not keep object keys alive                    |
| Stack overflow     | Call stack exceeds its capacity                    |


## **Browser Storage**

Browser storage lets our web application save data on the user's device.

For example, when you:

- Log in to a website and remain logged in after refreshing.
- Add products to a cart and refresh the page without losing them.
- Select dark mode and see the same theme when you return.
- Save a form temporarily while filling it out.

The browser provides several storage mechanisms. Each has a different purpose.

## **The four main browser storage mechanisms**

| Feature                      | Cookies                            | localStorage           | sessionStorage         | IndexedDB              |
| ---------------------------- | ---------------------------------- | ---------------------- | ---------------------- | ---------------------- |
| Storage type                 | Small key-value data               | String key-value data  | String key-value data  | Structured database    |
| Lifetime                     | Configurable                       | Until removed          | Until tab session ends | Until removed          |
| Capacity                     | Small, usually a few KB per cookie | Browser-dependent      | Browser-dependent      | Browser-dependent      |
| JavaScript access            | Depends on cookie flags            | Yes                    | Yes                    | Yes, asynchronous      |
| Automatically sent to server | When cookie rules match            | No                     | No                     | No                     |
| Best use                     | Session and server-related data    | Persistent preferences | Temporary tab data     | Larger structured data |

Let's understand each one.

## **Cookies**

A cookie is a small piece of data stored by the browser.

Websites often use cookies for:

- Managing login sessions.
- Remembering user preferences.
- Tracking user activity.
- Maintaining server-side sessions.

### **Creating a cookie**

```
document.cookie = "username=John";
```

This creates a cookie named `username` with the value `John`.

### **Reading cookies**

```
console.log(document.cookie);
```

Example output:

```
username=John; theme=dark
```

The browser returns accessible cookies as a string.

### **Setting an expiration date**

```
document.cookie =
  "username=John; max-age=3600";
```

`max-age=3600` means the cookie expires after 3,600 seconds, or one hour.

You can also use `expires`:

```
document.cookie =
  "username=John; expires=Fri, 31 Dec 2027 23:59:59 GMT";
```

### **Important cookie attributes**

| Attribute  | Purpose                                     |
| ---------- | ------------------------------------------- |
| `Expires`  | Sets an expiration date                     |
| `Max-Age`  | Sets lifetime in seconds                    |
| `Path`     | Controls which URL paths receive the cookie |
| `Domain`   | Controls which domain receives the cookie   |
| `Secure`   | Sends the cookie only over HTTPS            |
| `HttpOnly` | Prevents JavaScript from reading the cookie |
| `SameSite` | Controls cross-site cookie sending          |

Example:

```
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

Important points:

- `HttpOnly` cookies are not accessible through `document.cookie`.
- JavaScript cannot create an `HttpOnly` cookie. The server must set it.
- `Secure` protects cookie transmission by restricting it to HTTPS.
- `SameSite` helps reduce cross-site request forgery (CSRF) risks.
- Cookies are sent automatically with matching HTTP requests, subject to their attributes and browser policies.

### **When should you use cookies?**

Use cookies when the server needs to receive stored data with matching requests.

A common example is a server-managed login session.

## **localStorage**

`localStorage` stores key-value pairs in the browser.

Its data remains after:

- Page refresh.
- Browser tab closure.
- Browser restart.

The data stays until your application or the user removes it, or the browser clears it.

### **Store data**

```
localStorage.setItem("username", "John");

localStorage.setItem("theme", "dark");
```

### **Retrieve data**

```
const username = localStorage.getItem("username");

console.log(username);
```

Output:

```
John
```

### **Remove one item**

```
localStorage.removeItem("username");
```

### **Remove all items for the current origin**

```
localStorage.clear();
```

### **Check the number of stored items**

```
console.log(localStorage.length);
```

### **Important: localStorage stores strings**

Consider this:

```
localStorage.setItem("age", 25);

console.log(localStorage.getItem("age"));
```

Output:

```
"25"
```

The value comes back as a string.

What if you want to store an object?

You need `JSON.stringify()`.

```
const employee = {
  id: 101,
  name: "John",
  role: "Developer"
};

localStorage.setItem(
  "employee",
  JSON.stringify(employee)
);
```

Retrieve the object using `JSON.parse()`.

```
const storedEmployee = JSON.parse(
  localStorage.getItem("employee")
);

console.log(storedEmployee.name);
```

Output:

```
John
```

### **Handle invalid or missing JSON safely**

`JSON.parse()` throws an error if the stored string is invalid JSON.

```
function getStoredEmployee() {
  try {
    const data = localStorage.getItem("employee");

    return data ? JSON.parse(data) : null;
  } catch (error) {
    console.error("Invalid stored data:", error);
    return null;
  }
}
```

### **Practical example: Remember the user's theme**

```
function setTheme(theme) {
  localStorage.setItem("theme", theme);
}

function getTheme() {
  return localStorage.getItem("theme") || "light";
}

setTheme("dark");

console.log(getTheme());
```

A Vue application could call `getTheme()` when it starts and apply the saved theme.

### **Important limitation**

`localStorage` is synchronous.

This means JavaScript waits for the storage operation to finish before continuing.

Avoid storing large amounts of data in localStorage because it can block the main thread.

## **sessionStorage**

`sessionStorage` works much like `localStorage`, but its lifetime is different.

Its data:

- Survives page refreshes.
- Remains available while the tab's page session is active.
- Is normally removed when that tab or window session ends.
- Is separate between independent tabs.

### **Store data**

```
sessionStorage.setItem("formStep", "2");
```

### **Retrieve data**

```
const step = sessionStorage.getItem("formStep");

console.log(step);
```

### **Remove data**

```
sessionStorage.removeItem("formStep");
```

### **Clear all session data**

```
sessionStorage.clear();
```

### **Practical example: Multi-step form**

Suppose an employee registration form has three steps:

1. Personal details.
2. Job details.
3. Confirmation.

You can save the current step:

```
sessionStorage.setItem("currentStep", "2");
```

After refreshing the page:

```
const currentStep =
  sessionStorage.getItem("currentStep");

console.log(currentStep);
```

The user can return to step 2 during the same tab session.

Note: A newly opened tab normally has a separate session. A tab opened with an opener can initially receive a copy of the opener's session storage, but subsequent changes are separate.

## **IndexedDB**

`IndexedDB` is a browser-based database.

Unlike localStorage, it supports:

- Structured JavaScript data.
- Large amounts of data.
- Objects and arrays.
- Indexes for searching records.
- Asynchronous operations.
- Transactions.

Use IndexedDB when your application needs to store more complex data locally.

Examples:

- Offline applications.
- Large product catalogs.
- Cached employee records.
- Draft documents.
- Applications that need to work without an internet connection.

### **How IndexedDB works**

Think of it like a small database inside the browser.

| Database concept          | IndexedDB equivalent |
| ------------------------- | -------------------- |
| Database                  | Database             |
| Table                     | Object store         |
| Row                       | Record               |
| Column used for searching | Index                |
| Database operation group  | Transaction          |

### **Basic IndexedDB example**

First, open a database:

```
const request = indexedDB.open("EmployeeDB", 1);
```

Create an object store when the database is first created or upgraded:

```
request.onupgradeneeded = function (event) {
  const db = event.target.result;

  db.createObjectStore("employees", {
    keyPath: "id"
  });
};
```

Handle a successful connection:

```
request.onsuccess = function (event) {
  const db = event.target.result;

  console.log("Database opened");
};
```

Handle an error:

```
request.onerror = function (event) {
  console.error("Database error", event.target.error);
};
```

Now suppose you want to insert an employee.

```
const transaction = db.transaction(
  "employees",
  "readwrite"
);

const store = transaction.objectStore("employees");

store.add({
  id: 101,
  name: "John",
  role: "Developer"
});
```

To retrieve that employee:

```
const transaction = db.transaction(
  "employees",
  "readonly"
);

const store = transaction.objectStore("employees");

const request = store.get(101);

request.onsuccess = function () {
  console.log(request.result);
};
```

IndexedDB uses asynchronous requests. It does not block the main JavaScript thread in the same way as localStorage.

For larger applications, developers often wrap IndexedDB operations in Promises or use a library to simplify the API.

## **Cache API**

There is another browser storage mechanism worth knowing.

The Cache API stores HTTP request and response pairs.

It is commonly used with service workers to support offline functionality.

Example:

```
async function savePage() {
  const cache = await caches.open("app-cache-v1");

  await cache.add("/index.html");
}
```

Retrieve a cached response:

```
async function getCachedPage() {
  const cache = await caches.open("app-cache-v1");

  const response = await cache.match("/index.html");

  return response;
}
```

Important distinction:

- localStorage stores string data.
- IndexedDB stores structured records.
- Cache API stores request and response objects.

Cache API is useful for Progressive Web Apps (PWAs) and offline experiences.

## **Browser storage security**

This is an important interview topic.

### **Problem 1: Cross-Site Scripting (XSS)**

Suppose your application stores an authentication token in localStorage:

```
localStorage.setItem("token", "secret-token");
```

If an attacker manages to execute malicious JavaScript through an XSS vulnerability, the script can read that token:

```
const token = localStorage.getItem("token");
```

The attacker might then send the token to an external server.

Therefore, avoid storing sensitive authentication credentials in localStorage when a safer session design is available.

### **Problem 2: Cookies and CSRF**

Cookies are automatically included in matching requests.

An attacker might trick a logged-in user's browser into sending a request to a website.

This is the basis of Cross-Site Request Forgery (CSRF).

Common protections include:

- Appropriate `SameSite` cookie settings.
- CSRF tokens.
- Checking request origin where appropriate.
- Secure server-side request validation.

`HttpOnly` helps protect cookies from JavaScript theft, but it does not by itself prevent CSRF.

### **General security rules**

1. Use HTTPS.
2. Set authentication cookies with appropriate `Secure`, `HttpOnly` and `SameSite` attributes.
3. Do not trust data retrieved from browser storage.
4. Validate data on the server.
5. Avoid storing passwords or sensitive personal data in browser storage.
6. Protect your application against XSS.

## **Practical comparison: Which one should you choose?**

Consider an Employee Management System.

| Requirement                             | Suitable storage |
| --------------------------------------- | ---------------- |
| Server-managed login session            | HttpOnly cookie  |
| Remember dark/light theme               | localStorage     |
| Remember current form step              | sessionStorage   |
| Store many employee records offline     | IndexedDB        |
| Cache application pages for offline use | Cache API        |

Remember: the right choice depends on the data, its lifetime, security requirements and how the application uses it.

## **Interview questions with answers**

### **Q1. What is the difference between localStorage and sessionStorage?**

Answer:

Both store string key-value pairs in the browser.

- localStorage persists until removed.
- sessionStorage normally lasts for the current tab's page session.
- Both survive page refreshes.
- Neither is automatically sent to the server.

### **Q2. Are localStorage and sessionStorage synchronous or asynchronous?**

Answer:

Both are synchronous.

Their operations execute on the main JavaScript thread and can block it.

IndexedDB provides asynchronous operations.

### **Q3. Can localStorage store JavaScript objects directly?**

Answer:

No. It stores strings.

Use `JSON.stringify()` to convert an object into a string and `JSON.parse()` to convert it back.

### **Q4. What happens when you close a browser tab?**

Answer:

- localStorage data remains.
- sessionStorage data for that tab's session is normally cleared.
- Cookies follow their expiration and session rules.
- IndexedDB data remains until removed or evicted by the browser.

### **Q5. Are cookies and localStorage automatically sent to the server?**

Answer:

Cookies are automatically sent with matching requests, subject to cookie attributes and browser policies.

localStorage data is not automatically sent. JavaScript must explicitly include it in a request.

### **Q6. Why is IndexedDB better for large amounts of structured data?**

Answer:

IndexedDB:

- Supports structured records.
- Performs asynchronous operations.
- Supports indexes and transactions.
- Handles larger datasets than simple key-value storage mechanisms.

### **Q7. Can JavaScript read an HttpOnly cookie?**

Answer:

No.

The `HttpOnly` attribute prevents JavaScript access through APIs such as `document.cookie`.

The browser still sends the cookie with eligible HTTP requests.

### **Q8. Does clearing localStorage clear cookies?**

Answer:

No.

These are separate storage mechanisms.

```
localStorage.clear();
```

Clears localStorage only. It does not clear cookies, sessionStorage or IndexedDB.

### **Q9. What is the difference between Cache API and localStorage?**

Answer:

- Cache API stores HTTP requests and responses.
- localStorage stores string key-value pairs.

Cache API is commonly used for offline web applications.

### **Q10. What is the same-origin policy?**

Answer:

The same-origin policy restricts how documents and scripts from one origin interact with resources from another origin.

An origin consists of:

```
scheme + hostname + port
```

For example:

```
https://example.com:443
```

A page on another origin generally cannot directly read this origin's localStorage.


## **Coding interview problems**

### **Problem 1: Save and retrieve an employee**

Requirement: Store an employee object in localStorage and retrieve it.

Solution:

```
function saveEmployee(employee) {
  localStorage.setItem(
    "employee",
    JSON.stringify(employee)
  );
}

function getEmployee() {
  const data = localStorage.getItem("employee");

  return data ? JSON.parse(data) : null;
}

const employee = {
  id: 101,
  name: "John",
  department: "IT"
};

saveEmployee(employee);

console.log(getEmployee());
```

Explanation:

1. `JSON.stringify()` converts the object into a string.
2. `setItem()` stores the string.
3. `getItem()` retrieves the string.
4. `JSON.parse()` converts it back into an object.

### **Problem 2: Store multiple employees**

Requirement: Save an array of employees and retrieve it.

Solution:

```
function saveEmployees(employees) {
  localStorage.setItem(
    "employees",
    JSON.stringify(employees)
  );
}

function getEmployees() {
  const data = localStorage.getItem("employees");

  return data ? JSON.parse(data) : [];
}

const employees = [
  { id: 1, name: "John" },
  { id: 2, name: "David" },
  { id: 3, name: "Sarah" }
];

saveEmployees(employees);

const result = getEmployees();

console.log(result);
```

Explanation:

The entire array is converted into one JSON string.

When retrieved, `JSON.parse()` restores the array.

### **Problem 3: Update an employee in localStorage**

Requirement: Change employee 2's name to "Michael".

Solution:

```
function updateEmployee(id, newName) {
  const employees = JSON.parse(
    localStorage.getItem("employees") || "[]"
  );

  const updatedEmployees = employees.map(employee => {
    if (employee.id === id) {
      return {
        ...employee,
        name: newName
      };
    }

    return employee;
  });

  localStorage.setItem(
    "employees",
    JSON.stringify(updatedEmployees)
  );
}

updateEmployee(2, "Michael");
```

Explanation:

1. Retrieve the existing array.
2. Use `map()` to create an updated array.
3. Match the employee using `id`.
4. Use spread syntax to preserve the other employee properties.
5. Save the updated array.

## **Topic 7 revision**

| Storage        | Main purpose                     | Key point                       |
| -------------- | -------------------------------- | ------------------------------- |
| Cookies        | Server-related session data      | Sent with matching requests     |
| localStorage   | Persistent browser data          | Synchronous                     |
| sessionStorage | Temporary tab data               | Session-scoped                  |
| IndexedDB      | Structured browser database      | Asynchronous                    |
| Cache API      | Offline request/response caching | Often used with service workers |

You should now understand how browser storage works, when to use each mechanism, and the main security risks.

## **DOM Manipulation and Event Propagation**

DOM stands for Document Object Model.

When a browser loads an HTML page, it creates a tree-like representation of the page. JavaScript uses this representation to read and modify HTML elements.

This is how JavaScript makes web pages interactive.

## **What is the DOM?**

Consider this HTML:

```
<!DOCTYPE html>
<html>
  <body>
    <h1 id="heading">Employee Management</h1>
    <p class="message">Welcome!</p>
    <button id="saveBtn">Save</button>
  </body>
</html>
```

The browser represents it as a tree:

```
document
  └── html
       └── body
            ├── h1
            ├── p
            └── button
```

Each HTML element becomes a DOM node.

JavaScript uses the `document` object to access the page.

```
console.log(document);
```

The DOM is an API provided by the browser. It is not part of the JavaScript language itself.

## **Selecting HTML elements**

Before changing an element, you need to select it.

### **A. getElementById()**

Selects an element using its ID.

```
const heading = document.getElementById("heading");

console.log(heading);
```

An ID should be unique within the document.

### **B. getElementsByClassName()**

Selects elements using their class name.

```
const messages =
  document.getElementsByClassName("message");

console.log(messages);
```

It returns an HTMLCollection.

You can access an element using its index:

```
console.log(messages[0]);
```

### **C. getElementsByTagName()**

Selects elements using their HTML tag.

```
const buttons =
  document.getElementsByTagName("button");

console.log(buttons);
```

This also returns an HTMLCollection.

### **D. querySelector()**

Selects the first element matching a CSS selector.

```
const heading = document.querySelector("#heading");

const message = document.querySelector(".message");

const button = document.querySelector("button");
```

You can use CSS selectors such as:

- `#heading` for an ID.
- `.message` for a class.
- `button` for a tag.
- `div p` for a paragraph inside a div.

### **E. querySelectorAll()**

Selects all elements matching a CSS selector.

```
const allMessages =
  document.querySelectorAll(".message");
```

It returns a static NodeList.

You can iterate over it:

```
allMessages.forEach(message => {
  console.log(message.textContent);
});
```

### **HTMLCollection vs NodeList**

| Feature        | HTMLCollection             | NodeList                     |
| -------------- | -------------------------- | ---------------------------- |
| Example        | `getElementsByClassName()` | `querySelectorAll()`         |
| Contains       | HTML elements              | Nodes                        |
| Live or static | Usually live               | Depends on the API           |
| `forEach()`    | Not supported directly     | Supported by modern browsers |

Important distinction:

- A live collection updates when the DOM changes.
- A static collection represents the elements selected at that moment.

For example:

```
const liveItems =
  document.getElementsByClassName("item");

const staticItems =
  document.querySelectorAll(".item");
```

If you add another element with class `item`, `liveItems` reflects the change. `staticItems` does not.

## **Changing element content**

JavaScript provides several properties for changing content.

### **A. textContent**

Changes or reads the text inside an element.

```
const heading = document.querySelector("#heading");

heading.textContent = "Employee Dashboard";
```

This treats the assigned value as text.

### **B. innerHTML**

Reads or changes the HTML inside an element.

```
const message = document.querySelector(".message");

message.innerHTML = "<strong>Welcome, John!</strong>";
```

This creates a strong element inside the paragraph.

Important security warning:

Do not insert untrusted user input directly into `innerHTML`. It creates an XSS risk.

Use `textContent` when you need to display plain text.

### **C. innerText**

Reads or changes rendered text.

```
message.innerText = "Employee added successfully";
```

Difference:

- `textContent` reads text from the DOM, including text in hidden descendants.
- `innerText` reflects rendered text and is affected by CSS visibility and layout.

For most plain-text updates, prefer `textContent`.

## **Changing attributes**

HTML elements have attributes such as `id`, `class`, `src`, `href` and `disabled`.

### **getAttribute()**

```
const button = document.querySelector("#saveBtn");

console.log(button.getAttribute("id"));
```

### **setAttribute()**

```
button.setAttribute("disabled", "");
```

This disables the button.

### **removeAttribute()**

```
button.removeAttribute("disabled");
```

### **hasAttribute()**

```
console.log(button.hasAttribute("disabled"));
```

Returns `true` if the attribute exists.

You can also use common DOM properties:

```
button.disabled = true;

console.log(button.disabled);
```

For standard HTML properties, direct property access is often convenient.

## **Changing CSS styles**

JavaScript can modify an element's inline styles.

```
const heading = document.querySelector("#heading");

heading.style.color = "blue";
heading.style.backgroundColor = "lightgray";
heading.style.fontSize = "28px";
```

Notice the property names:

```
background-color  → backgroundColor
font-size         → fontSize
```

JavaScript uses camelCase for these style properties.

### **Better approach: classList**

Instead of changing many individual styles, use CSS classes.

HTML:

```
<h1 id="heading">Employee Dashboard</h1>
```

CSS:

```
.highlight {
  color: blue;
  background-color: lightgray;
  padding: 10px;
}
```

JavaScript:

```
const heading = document.querySelector("#heading");

heading.classList.add("highlight");
```

Useful methods:

```
heading.classList.add("active");

heading.classList.remove("active");

heading.classList.toggle("active");

console.log(heading.classList.contains("active"));
```

`toggle()` adds the class if it is absent and removes it if it is present.

## **Creating and removing elements**

Suppose you want to add a new employee to a list.

HTML:

```
<ul id="employeeList">
  <li>John</li>
  <li>Sarah</li>
</ul>
```

### **Step 1: Create an element**

```
const newEmployee = document.createElement("li");
```

### **Step 2: Add content**

```
newEmployee.textContent = "David";
```

### **Step 3: Find the parent**

```
const employeeList =
  document.querySelector("#employeeList");
```

### **Step 4: Append the element**

```
employeeList.appendChild(newEmployee);
```

The final list now contains John, Sarah and David.

### **Other insertion methods**

```
employeeList.append(newEmployee);

employeeList.prepend(newEmployee);
```

- `append()` inserts at the end.
- `prepend()` inserts at the beginning.
- `appendChild()` inserts a node at the end and returns the inserted node.

### **Remove an element**

```
newEmployee.remove();
```

You can also remove a child through its parent:

```
employeeList.removeChild(employeeList.firstElementChild);
```

### **Replace an element**

```
const replacement = document.createElement("li");

replacement.textContent = "Michael";

employeeList.replaceChild(
  replacement,
  employeeList.firstElementChild
);
```

## **DOM traversal**

DOM traversal means moving between related elements.

Consider:

```
<div id="parent">
  <p id="first">First</p>
  <p id="second">Second</p>
</div>
```

Select the second paragraph:

```
const second = document.querySelector("#second");
```

Find its parent:

```
console.log(second.parentElement);
```

Find its previous sibling:

```
console.log(second.previousElementSibling);
```

Find its next sibling:

```
console.log(second.nextElementSibling);
```

Find its first child through the parent:

```
const parent = document.querySelector("#parent");

console.log(parent.firstElementChild);
```

Important properties:

| Property                 | Purpose                  |
| ------------------------ | ------------------------ |
| `parentElement`          | Parent element           |
| `children`               | Child elements           |
| `firstElementChild`      | First child element      |
| `lastElementChild`       | Last child element       |
| `nextElementSibling`     | Next sibling element     |
| `previousElementSibling` | Previous sibling element |

The `Element` versions skip text nodes and comments.

## **Event handling**

An event is an action or occurrence in the browser.

Examples:

- Clicking a button.
- Typing into an input.
- Submitting a form.
- Moving the mouse.
- Pressing a keyboard key.
- Loading a page.

JavaScript listens for these events and executes a function when they occur.

### **A. Inline event handling**

```
<button onclick="showMessage()">Click Me</button>
```

```
function showMessage() {
  console.log("Button clicked");
}
```

This works, but it mixes HTML and JavaScript. Avoid this approach in larger applications.

### **B. Using an event property**

```
const button = document.querySelector("#saveBtn");

button.onclick = function () {
  console.log("Saved");
};
```

One assignment replaces the previous handler for the same event property.

### **C. Using addEventListener()**

This is the preferred approach in most vanilla JavaScript applications.

```
button.addEventListener("click", function () {
  console.log("Employee saved");
});
```

You can register multiple listeners for the same event:

```
button.addEventListener("click", function () {
  console.log("First handler");
});

button.addEventListener("click", function () {
  console.log("Second handler");
});
```

Both handlers execute when the button is clicked.

## **The event object**

The browser passes an event object to the event handler.

```
button.addEventListener("click", function (event) {
  console.log(event);
});
```

It contains information about the event.

Important properties:

| Property              | Purpose                                       |
| --------------------- | --------------------------------------------- |
| `event.target`        | Element where the event originated            |
| `event.currentTarget` | Element whose listener is currently executing |
| `event.type`          | Event name                                    |
| `event.timeStamp`     | Time associated with the event                |
| `event.key`           | Keyboard key, for keyboard events             |
| `event.clientX`       | Mouse X coordinate relative to viewport       |
| `event.clientY`       | Mouse Y coordinate relative to viewport       |

Example:

```
button.addEventListener("click", function (event) {
  console.log(event.target);
  console.log(event.currentTarget);
  console.log(event.type);
});
```

When you click the button itself, `target` and `currentTarget` are usually the same element.

They differ when an event originates from a child and bubbles to a parent listener.

We will examine this next.

## **Event bubbling**

Event bubbling means an event starts at the element where it occurred and then moves upward through its ancestors.

Consider:

```
<div id="parent">
  <button id="child">Click Me</button>
</div>
```

JavaScript:

```
const parent = document.querySelector("#parent");
const child = document.querySelector("#child");

parent.addEventListener("click", function () {
  console.log("Parent clicked");
});

child.addEventListener("click", function () {
  console.log("Child clicked");
});
```

When you click the button, the output is:

```
Child clicked
Parent clicked
```

Why?

The click starts on the button. It then bubbles up to the parent div.

The path is:

```
button → div → body → html → document
```

This is called event bubbling.

## **Event capturing**

Capturing is the opposite direction.

The event travels from the outer ancestors toward the target element.

You enable capturing by passing `true` or an options object with `capture: true`.

```
parent.addEventListener(
  "click",
  function () {
    console.log("Parent capturing");
  },
  true
);

child.addEventListener("click", function () {
  console.log("Child clicked");
});
```

Clicking the button produces:

```
Parent capturing
Child clicked
```

The event travels down to the target before the target's listener runs.

## **The three phases of event propagation**

The browser processes events through three phases.

## **Event propagation flow**

**1. Capturing phase**

document → ancestors → target

**2. Target phase**

Event reaches the clicked element

**3. Bubbling phase**

target → ancestors → document

Example using both capturing and bubbling:

```
parent.addEventListener(
  "click",
  () => console.log("Parent capture"),
  true
);

child.addEventListener(
  "click",
  () => console.log("Child listener")
);

parent.addEventListener(
  "click",
  () => console.log("Parent bubble")
);
```

Output:

```
Parent capture
Child listener
Parent bubble
```

The target phase occurs between capturing and bubbling.

## **stopPropagation()**

Sometimes you want an event to stop moving to parent elements.

Use `event.stopPropagation()`.

```
parent.addEventListener("click", function () {
  console.log("Parent clicked");
});

child.addEventListener("click", function (event) {
  event.stopPropagation();

  console.log("Child clicked");
});
```

Output:

```
Child clicked
```

The parent listener does not run because the event no longer propagates.

Important: `stopPropagation()` does not stop other listeners on the same element.

For that, JavaScript provides `stopImmediatePropagation()`.

Use these methods only when needed. Stopping propagation without a clear reason can make application event handling harder to understand.

## **preventDefault()**

`preventDefault()` stops the browser's default action for an event.

For example, clicking a link normally navigates to another page.

```
<a href="https://example.com" id="myLink">
  Visit website
</a>
```

```
const link = document.querySelector("#myLink");

link.addEventListener("click", function (event) {
  event.preventDefault();

  console.log("Navigation prevented");
});
```

The browser does not navigate to the link.

Another example is form submission:

```
<form id="employeeForm">
  <input type="text" id="employeeName">
  <button type="submit">Submit</button>
</form>
```

```
const form = document.querySelector("#employeeForm");

form.addEventListener("submit", function (event) {
  event.preventDefault();

  console.log("Form submitted without page reload");
});
```

Important difference:

| Method                       | Purpose                                           |
| ---------------------------- | ------------------------------------------------- |
| `preventDefault()`           | Stops the browser's default action                |
| `stopPropagation()`          | Stops the event from travelling to ancestors      |
| `stopImmediatePropagation()` | Also stops remaining listeners on the same target |

These methods solve different problems.

## **Event delegation**

This is one of the most important DOM interview concepts.

Suppose you have 100 employee rows, each with a Delete button.

One approach is to attach a click listener to every button.

```
const buttons = document.querySelectorAll(".deleteBtn");

buttons.forEach(button => {
  button.addEventListener("click", function () {
    console.log("Delete employee");
  });
});
```

This works, but it requires a listener for each button.

What happens when you add a new employee row dynamically?

The new button does not automatically receive the listeners.

Event delegation solves this problem.

Instead of attaching listeners to every button, attach one listener to their common parent.

HTML:

```
<ul id="employeeList">
  <li>
    John
    <button class="deleteBtn">Delete</button>
  </li>

  <li>
    Sarah
    <button class="deleteBtn">Delete</button>
  </li>
</ul>
```

JavaScript:

```
const employeeList =
  document.querySelector("#employeeList");

employeeList.addEventListener("click", function (event) {
  if (event.target.classList.contains("deleteBtn")) {
    console.log("Delete clicked");
  }
});
```

How does this work?

1. You click a Delete button.
2. The click event starts on the button.
3. The event bubbles to the `ul`.
4. The `ul` listener receives the event.
5. `event.target` identifies the clicked button.
6. The condition checks whether it has the `deleteBtn` class.

This also works for buttons added later, as long as they are inside the parent and the event bubbles.

### **A more robust version using closest()**

Sometimes the button contains an icon or another child element.

For example:

```
<button class="deleteBtn">
  <span>Delete</span>
</button>
```

If you click the span, `event.target` is the span, not the button.

Use `closest()`:

```
employeeList.addEventListener("click", function (event) {
  const deleteButton = event.target.closest(".deleteBtn");

  if (!deleteButton || !employeeList.contains(deleteButton)) {
    return;
  }

  const employeeRow = deleteButton.closest("li");

  employeeRow.remove();
});
```

Now clicking either the button or its text removes the corresponding row.

### **Why is event delegation useful?**

- Fewer event listeners.
- Works with dynamically added elements.
- Reduces repeated code.
- Simplifies event handling for large lists.

## **Removing event listeners**

You can remove a listener using `removeEventListener()`.

But you need to pass the same function reference used when registering it.

Correct:

```
function handleClick() {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);

button.removeEventListener("click", handleClick);
```

Incorrect:

```
button.addEventListener("click", function () {
  console.log("Clicked");
});

button.removeEventListener("click", function () {
  console.log("Clicked");
});
```

Why is the second example incorrect?

Each function expression creates a different function object.

The browser cannot match the new function to the previously registered listener.

You also need to use matching capture settings when removing listeners.

### **once option**

You can tell the browser to run a listener only once:

```
button.addEventListener(
  "click",
  function () {
    console.log("This runs only once");
  },
  { once: true }
);
```

After the first click, the browser removes the listener automatically.

## **Other important browser events**

| Event              | When it occurs                              |
| ------------------ | ------------------------------------------- |
| `click`            | Element is clicked                          |
| `dblclick`         | Element is double-clicked                   |
| `input`            | Input value changes                         |
| `change`           | A value change is committed                 |
| `submit`           | Form is submitted                           |
| `keydown`          | Keyboard key is pressed                     |
| `keyup`            | Keyboard key is released                    |
| `focus`            | Element receives focus                      |
| `blur`             | Element loses focus                         |
| `DOMContentLoaded` | HTML parsing completes                      |
| `load`             | Page and dependent resources finish loading |
| `resize`           | Window size changes                         |
| `scroll`           | Scrolling occurs                            |

### **input vs change**

For a text input:

```
const input = document.querySelector("#employeeName");

input.addEventListener("input", function (event) {
  console.log("Current value:", event.target.value);
});

input.addEventListener("change", function (event) {
  console.log("Committed value:", event.target.value);
});
```

- `input` fires as the user edits the value.
- `change` generally fires when the change is committed, such as when a text input loses focus after being edited.

For checkboxes and select elements, `change` fires when the selected state or value changes.

### **keydown vs keyup**

```
document.addEventListener("keydown", function (event) {
  console.log("Pressed:", event.key);
});

document.addEventListener("keyup", function (event) {
  console.log("Released:", event.key);
});
```

`keydown` fires when the key is pressed. `keyup` fires when it is released.

## **DOMContentLoaded vs load**

These two events are often asked in interviews.

```
document.addEventListener("DOMContentLoaded", function () {
  console.log("HTML parsed");
});

window.addEventListener("load", function () {
  console.log("Page resources loaded");
});
```

`DOMContentLoaded` fires after the HTML has been parsed and deferred scripts have executed. It does not wait for images and other resources to finish loading.

`load` waits for the page's dependent resources, such as images and stylesheets, to finish loading.

## **Practical Employee Management System example**

Let's combine DOM selection, event handling, form submission and event delegation.

HTML:

```
<h2>Employee Management</h2>

<form id="employeeForm">
  <input
    type="text"
    id="employeeName"
    placeholder="Enter employee name"
    required
  >

  <button type="submit">Add Employee</button>
</form>

<ul id="employeeList"></ul>
```

JavaScript:

```
const form = document.querySelector("#employeeForm");
const input = document.querySelector("#employeeName");
const employeeList = document.querySelector("#employeeList");

form.addEventListener("submit", function (event) {
  event.preventDefault();

  const name = input.value.trim();

  if (!name) {
    return;
  }

  const li = document.createElement("li");

  li.textContent = name + " ";

  const deleteButton = document.createElement("button");

  deleteButton.textContent = "Delete";
  deleteButton.classList.add("deleteBtn");

  li.appendChild(deleteButton);
  employeeList.appendChild(li);

  input.value = "";
});

employeeList.addEventListener("click", function (event) {
  const deleteButton = event.target.closest(".deleteBtn");

  if (!deleteButton || !employeeList.contains(deleteButton)) {
    return;
  }

  deleteButton.closest("li").remove();
});
```

What happens?

1. The user enters an employee name.
2. The user submits the form.
3. `preventDefault()` prevents a page reload.
4. JavaScript reads and validates the name.
5. JavaScript creates an `li` and a Delete button.
6. The new row gets added to the list.
7. The user clicks Delete.
8. The click bubbles to the list.
9. Event delegation identifies the Delete button.
10. The corresponding employee row gets removed.

Notice that we registered only one click listener for the entire employee list. It handles both existing and newly created Delete buttons.

## **Interview questions with answers**

### **Q1. What is the DOM?**

Answer:

The Document Object Model is a programming interface that represents an HTML document as a tree of objects.

JavaScript uses it to access and modify page content, structure and styles.

### **Q2. What is the difference between&#x20;**`querySelector()`**&#x20;and&#x20;**`querySelectorAll()`**?**

Answer:

- `querySelector()` returns the first matching element.
- `querySelectorAll()` returns all matching elements in a static NodeList.

### **Q3. What is the difference between&#x20;**`innerHTML`**&#x20;and&#x20;**`textContent`**?**

Answer:

- `innerHTML` reads or parses HTML markup.
- `textContent` reads or sets text content.

Use `textContent` for untrusted plain text to reduce XSS risks.

### **Q4. What is event bubbling?**

Answer:

Event bubbling is the process where an event starts at the target element and propagates upward through its ancestors.

### **Q5. What is event capturing?**

Answer:

Event capturing is the process where an event travels from outer ancestors toward the target element.

### **Q6. What is event delegation?**

Answer:

Event delegation means attaching one event listener to a parent element to handle events from its child elements.

It works because many events bubble upward.

### **Q7. What is the difference between&#x20;**`event.target`**&#x20;and&#x20;**`event.currentTarget`**?**

Answer:

- `target` is the element where the event originated.
- `currentTarget` is the element whose listener is currently executing.

Example: You click a button inside a div. The div has a click listener.

Inside the div's listener:

```
event.target        // button
event.currentTarget // div
```

### **Q8. What is the difference between&#x20;**`preventDefault()`**&#x20;and&#x20;**`stopPropagation()`**?**

Answer:

- `preventDefault()` stops the browser's default action.
- `stopPropagation()` stops the event from travelling through the propagation path.

Preventing a form submission does not automatically stop bubbling.

### **Q9. Why does&#x20;**`removeEventListener()`**&#x20;sometimes fail?**

Answer:

The function reference or capture setting does not match the one used when registering the listener.

Use the same named function reference and matching capture setting.

### **Q10. What is the difference between&#x20;**`DOMContentLoaded`**&#x20;and&#x20;**`load`**?**

Answer:

`DOMContentLoaded` waits for HTML parsing and deferred script execution.

`load` waits for the page's dependent resources to finish loading.

### **Q11. Why is event delegation useful for dynamically created elements?**

Answer:

A listener attached to the parent handles events from its descendants through bubbling. Newly inserted children do not need individual listeners.

### **Q12. Does every event bubble?**

Answer:

No. Some events do not bubble by default. For example, `focus` and `blur` do not bubble, while `focusin` and `focusout` do.

Some events also have special propagation behavior.

## **Revision**

Make sure you understand these distinctions:

| Concept              | What you should remember             |
| -------------------- | ------------------------------------ |
| DOM                  | Browser representation of HTML       |
| `querySelector()`    | First matching element               |
| `querySelectorAll()` | Static NodeList of matches           |
| `textContent`        | Plain text                           |
| `innerHTML`          | HTML markup                          |
| `classList`          | Add, remove, toggle classes          |
| `createElement()`    | Create an element                    |
| `append()`           | Insert content                       |
| `remove()`           | Remove an element                    |
| Event bubbling       | Target to ancestors                  |
| Event capturing      | Ancestors to target                  |
| Event delegation     | Parent listener handles child events |
| `preventDefault()`   | Stop default browser action          |
| `stopPropagation()`  | Stop event propagation               |

## **Debouncing and Throttling**

Debouncing and throttling are techniques used to control how often a function executes.

They are useful when users trigger events repeatedly in a short period.

Examples:

- Typing into a search box.
- Scrolling a page.
- Resizing a browser window.
- Moving the mouse.
- Making API requests.
- Handling repeated button clicks.

Let's understand why these techniques matter.

## **The problem: Too many function calls**

Imagine a search box.

```
const searchInput = document.querySelector("#search");

searchInput.addEventListener("input", function (event) {
  searchProducts(event.target.value);
});
```

Suppose a user types:

```
Laptop
```

The browser fires an `input` event as the user types.

Your function might execute for:

```
L
La
Lap
Lapt
Lapto
Laptop
```

That means six function calls.

If `searchProducts()` sends an API request, you might send six unnecessary requests.

For a large application, repeated calls create performance problems.

Debouncing and throttling help control this behavior.

## **Debouncing**

Debouncing delays function execution until a specified period has passed without another event.

In simple terms:

Wait until the user stops triggering the event.

### **Example: Search box**

Suppose the debounce delay is 500 milliseconds.

The user types:

```
L → La → Lap → Lapt → Laptop
```

Every new keystroke resets the timer.

The search function runs only when the user stops typing for 500 milliseconds.

## **Debouncing example**

Illustrative timeline

**L**

**La**

**Lap**

**Lapt**

**Laptop**

Each keystroke resets the 500 ms timer.

After typing stops

One search call

The function runs after the final 500 ms delay.

### **How to implement debounce**

First, understand `setTimeout()`.

```
const timer = setTimeout(function () {
  console.log("Executed");
}, 500);
```

This schedules a function to execute after at least 500 milliseconds.

Now consider `clearTimeout()`.

```
let timer;

function search() {
  clearTimeout(timer);

  timer = setTimeout(function () {
    console.log("Searching...");
  }, 500);
}
```

What happens?

1. The first event schedules a timer.
2. The next event clears the previous timer.
3. A new timer starts.
4. This repeats for every event.
5. When events stop, the last timer completes.
6. The function executes once.

This is the basic debounce technique.

### **Reusable debounce function**

Instead of writing the timer logic repeatedly, create a reusable function.

```
function debounce(callback, delay) {
  let timer;

  return function (...args) {
    clearTimeout(timer);

    timer = setTimeout(() => {
      callback.apply(this, args);
    }, delay);
  };
}
```

Let's understand each line.

`function debounce(callback, delay)`

- `callback` is the function you want to control.
- `delay` is the waiting time in milliseconds.

`let timer`

Stores the timer ID.

`return function (...args)`

Returns a new function that receives any number of arguments.

`clearTimeout(timer)`

Cancels the previous scheduled execution.

`setTimeout(...)`

Schedules the callback after the delay.

`callback.apply(this, args)`

Calls the original callback with:

- The same `this` value.
- All arguments received by the returned function.

### **Using debounce for search**

HTML:

```
<input type="text" id="search" placeholder="Search employees">
```

JavaScript:

```
function searchEmployees(value) {
  console.log("Searching for:", value);
}

const searchInput = document.querySelector("#search");

const debouncedSearch = debounce(searchEmployees, 500);

searchInput.addEventListener("input", function (event) {
  debouncedSearch(event.target.value);
});
```

Now the search runs 500 milliseconds after the user stops typing.

This reduces unnecessary calls.

## **Throttling**

Throttling limits how often a function executes during repeated events.

In simple terms:

Allow the function to execute at most once during a specified time interval.

### **Example: Scroll event**

Suppose a user scrolls continuously for five seconds.

The browser might fire many scroll events.

Without throttling:

```
window.addEventListener("scroll", function () {
  console.log("Scrolling...");
});
```

The function might execute hundreds of times.

With throttling set to 500 milliseconds, the function executes at most once per 500-millisecond interval.

## **Throttling example**

Illustrative timeline

**0 ms**

100 ms

200 ms

300 ms

400 ms

**500 ms**

600 ms

700 ms

800 ms

900 ms

**1000 ms**

Green intervals represent allowed executions. Events between them are ignored.

### **Basic throttle implementation**

```
function throttle(callback, delay) {
  let lastExecution = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastExecution >= delay) {
      lastExecution = now;

      callback.apply(this, args);
    }
  };
}
```

Let's understand it.

`lastExecution` stores the time of the previous execution.

`Date.now()` returns the current timestamp in milliseconds.

This condition checks whether enough time has passed:

```
now - lastExecution >= delay
```

If yes, the callback executes.

If not, the event is ignored.

### **Using throttle for scrolling**

```
function handleScroll() {
  console.log("Scroll position:", window.scrollY);
}

const throttledScroll = throttle(handleScroll, 500);

window.addEventListener("scroll", throttledScroll);
```

Now the scroll handler executes at most once every 500 milliseconds while scrolling.

This is a basic leading-edge throttle. It does not guarantee a final execution when scrolling stops.

## **Debouncing vs throttling**

This is one of the most common interview questions.

| Feature         | Debouncing                   | Throttling                        |
| --------------- | ---------------------------- | --------------------------------- |
| Main idea       | Wait until events stop       | Limit execution frequency         |
| Execution       | After a quiet period         | At controlled intervals           |
| Repeated events | Reset the timer              | Ignore events during the interval |
| Search input    | Very useful                  | Less common                       |
| Scroll tracking | Useful in some cases         | Very useful                       |
| Window resize   | Useful for final layout work | Useful for continuous updates     |

Remember:

- Debouncing waits for silence.
- Throttling controls frequency.

### **When should you use each?**

| Scenario                      | Recommended technique                                   |
| ----------------------------- | ------------------------------------------------------- |
| Search suggestions            | Debouncing                                              |
| API call after typing         | Debouncing                                              |
| Save after user stops editing | Debouncing                                              |
| Scroll position tracking      | Throttling                                              |
| Mouse movement tracking       | Throttling                                              |
| Repeated resize calculations  | Depends on whether you need continuous or final updates |

## **Leading and trailing execution**

There is one more important detail.

Debounce and throttle implementations have different execution options.

### **Debounce: Leading execution**

Leading debounce executes immediately on the first event, then suppresses repeated events until the quiet period ends.

### **Debounce: Trailing execution**

Trailing debounce executes after the events stop for the configured delay.

Our earlier debounce implementation uses trailing execution.

### **Throttle: Leading execution**

Leading throttle executes immediately when an eligible event arrives.

Our earlier throttle implementation uses leading execution.

### **Throttle: Trailing execution**

Trailing throttle also schedules an execution at the end of the interval when events occurred during the waiting period.

This helps avoid missing the final event's latest data.

Some libraries support leading and trailing options. The exact behavior depends on the implementation.

## **A more complete throttle implementation**

The earlier throttle implementation ignores events during the waiting interval.

Here is a version that supports leading and trailing execution.

```
function throttle(callback, delay) {
  let lastExecution = 0;
  let timer = null;
  let latestArgs;
  let latestThis;

  return function (...args) {
    const now = Date.now();
    const remaining = delay - (now - lastExecution);

    latestArgs = args;
    latestThis = this;

    if (remaining <= 0) {
      if (timer) {
        clearTimeout(timer);
        timer = null;
      }

      lastExecution = now;

      callback.apply(latestThis, latestArgs);
      latestArgs = latestThis = null;
    } else if (!timer) {
      timer = setTimeout(() => {
        lastExecution = Date.now();
        timer = null;

        callback.apply(latestThis, latestArgs);
        latestArgs = latestThis = null;
      }, remaining);
    }
  };
}
```

This version:

- Executes immediately when an interval is available.
- Keeps the latest arguments during the waiting period.
- Schedules a trailing execution.
- Prevents multiple trailing timers from being scheduled at once.

For everyday work, use a tested utility library when possible rather than writing timing utilities from scratch.

## **Handling API requests correctly**

Debouncing reduces how often a search API request starts.

However, it does not automatically cancel an API request that is already running.

Consider this situation:

1. User searches for "Laptop".
2. The API request starts.
3. User changes the search to "Mobile".
4. The second request starts.
5. The older Laptop response arrives after the Mobile response.

Your UI might display outdated results.

You need another technique to handle this.

### **Using AbortController**

```
let controller;

async function searchProducts(query) {
  if (controller) {
    controller.abort();
  }

  controller = new AbortController();

  try {
    const response = await fetch(
      `/api/products?search=${encodeURIComponent(query)}`,
      {
        signal: controller.signal
      }
    );

    if (!response.ok) {
      throw new Error("Request failed");
    }

    const products = await response.json();

    console.log(products);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Previous request cancelled");
    } else {
      console.error(error);
    }
  }
}
```

Connect it to debounce:

```
const debouncedProductSearch = debounce(searchProducts, 500);

searchInput.addEventListener("input", function (event) {
  debouncedProductSearch(event.target.value);
});
```

Now:

- Debounce reduces unnecessary requests.
- AbortController cancels an earlier request when a newer search begins.
- The UI is less likely to show stale results.

## **Common mistakes**

### **Mistake 1: Creating a new debounce function inside the event handler**

Incorrect:

```
searchInput.addEventListener("input", function (event) {
  debounce(searchProducts, 500)(event.target.value);
});
```

Why is this wrong?

Every event creates a new debounce function with a new timer variable.

The previous timer is not shared, so earlier calls are not reliably cancelled.

Correct:

```
const debouncedSearch = debounce(searchProducts, 500);

searchInput.addEventListener("input", function (event) {
  debouncedSearch(event.target.value);
});
```

Create the debounced function once and reuse it.

### **Mistake 2: Forgetting to clean up listeners**

In a component-based application, you should remove event listeners when the component is destroyed.

For example, in Vue:

```
import { onMounted, onUnmounted } from "vue";

function handleScroll() {
  console.log(window.scrollY);
}

const throttledScroll = throttle(handleScroll, 200);

onMounted(() => {
  window.addEventListener("scroll", throttledScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", throttledScroll);
});
```

This prevents listeners from remaining active after the component is removed.

If your debounce function has a pending timer, provide a cancellation method when you need to clean it up.

## **Debounce with cancellation and flushing**

A production-ready debounce utility often provides extra controls.

- `cancel()` clears the pending timer.
- `flush()` executes the pending callback immediately.

Example:

```
function debounce(callback, delay) {
  let timer;

  function debounced(...args) {
    clearTimeout(timer);

    timer = setTimeout(() => {
      timer = null;
      callback.apply(this, args);
    }, delay);
  }

  debounced.cancel = function () {
    clearTimeout(timer);
    timer = null;
  };

  debounced.flush = function (...args) {
    if (timer) {
      clearTimeout(timer);
      timer = null;
      callback.apply(this, args);
    }
  };

  return debounced;
}
```

Usage:

```
const debouncedSave = debounce(saveEmployee, 1000);

debouncedSave();

debouncedSave.cancel();
```

This is useful when a component is removed or a pending action is no longer needed.

Note: This simplified `flush()` accepts new arguments. A full utility library typically remembers and flushes the most recent arguments automatically.

## **Interview questions with answers**

### **Q1. What is debouncing?**

Answer:

Debouncing delays a function until a specified period has passed without another event.

It is useful for search inputs and API calls after typing.

### **Q2. What is throttling?**

Answer:

Throttling limits how often a function executes during repeated events.

It is useful for scroll and mouse movement handlers.

### **Q3. What is the main difference between debounce and throttle?**

Answer:

Debounce waits until events stop.

Throttle allows execution at controlled time intervals.

### **Q4. Why should you debounce a search input?**

Answer:

Without debounce, each keystroke might trigger an API request.

Debounce waits until the user pauses typing, reducing unnecessary requests.

### **Q5. Does debounce cancel an API request that has already started?**

Answer:

No.

Debounce controls when a function starts. Use AbortController to cancel an active fetch request.

### **Q6. Why should you create the debounced function outside the event listener?**

Answer:

The debounced function stores its timer in a closure.

Creating it once allows repeated events to share the same timer. Creating it repeatedly gives each call a separate timer.

### **Q7. What is leading-edge debounce?**

Answer:

It executes immediately on the first event, then suppresses repeated events during the configured waiting period.

### **Q8. What is trailing-edge debounce?**

Answer:

It executes after the event stream stops for the configured delay.

### **Q9. Does throttling guarantee execution of the final event?**

Answer:

Not necessarily.

A leading-only throttle ignores events during its waiting interval. A trailing-enabled implementation schedules another execution with the latest arguments.

### **Q10. Where would you use debounce and throttle in a Vue application?**

Answer:

- Debounce: search input, form validation, autosave after typing.
- Throttle: scroll tracking, resize calculations, mouse movement.

For Vue components, also clean up timers and event listeners when the component is unmounted.

## **Coding problems with solutions**

### **Problem 1: Implement debounce**

Requirement: Create a function that executes a callback only after the user stops triggering it for the specified delay.

Solution:

```
function debounce(callback, delay) {
  let timer;

  return function (...args) {
    clearTimeout(timer);

    timer = setTimeout(() => {
      callback.apply(this, args);
    }, delay);
  };
}
```

Explanation:

The closure preserves the timer between calls. Each new call cancels the previous timer and schedules a new one.

### **Problem 2: Implement throttle**

Requirement: Create a function that executes a callback at most once during each delay interval.

Solution:

```
function throttle(callback, delay) {
  let lastExecution = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastExecution >= delay) {
      lastExecution = now;

      callback.apply(this, args);
    }
  };
}
```

Explanation:

The function compares the current time with the last execution time. It executes only when the required interval has passed.

### **Problem 3: Debounced search**

Requirement: Search employees 400 milliseconds after the user stops typing.

Solution:

```
function searchEmployees(query) {
  console.log("Searching:", query);
}

const debouncedSearch = debounce(searchEmployees, 400);

const input = document.querySelector("#search");

input.addEventListener("input", function (event) {
  debouncedSearch(event.target.value);
});
```

Explanation:

The event listener runs on every input event. The debounced function delays the actual search until 400 milliseconds of inactivity.

### **Problem 4: Throttled scroll handler**

Requirement: Run the scroll handler at most once every 300 milliseconds.

Solution:

```
function handleScroll() {
  console.log("Scroll position:", window.scrollY);
}

const throttledHandler = throttle(handleScroll, 300);

window.addEventListener("scroll", throttledHandler);
```

Explanation:

Even if the browser fires many scroll events, the handler executes only when the 300-millisecond interval has passed.

## **Revision**

| Concept          | Remember                                           |
| ---------------- | -------------------------------------------------- |
| Debouncing       | Execute after events stop                          |
| Throttling       | Limit execution frequency                          |
| `setTimeout()`   | Schedule delayed execution                         |
| `clearTimeout()` | Cancel a scheduled timer                           |
| `Date.now()`     | Get current timestamp                              |
| Closure          | Preserve timer and execution state                 |
| AbortController  | Cancel active fetch requests                       |
| Leading          | Execute at the start                               |
| Trailing         | Execute at the end of the interval or quiet period |


## **JavaScript Security Basics**

Frontend security is important because your application runs in the user's browser.

A developer must protect:

- User information.
- Login sessions.
- API requests.
- Application data.
- Forms and user input.
- Communication between frontend and backend.

Let's cover the main security concepts you need for frontend development and interviews.

## **Cross-Site Scripting (XSS)**

XSS is a security vulnerability where an attacker injects malicious JavaScript into a web page.

The browser executes the injected script as part of the vulnerable website.

### **Example: Unsafe HTML insertion**

Suppose your application accepts a user's name.

```
const username = "<img src=x onerror=alert('Hacked!')>";

document.querySelector("#welcome").innerHTML = username;
```

If the browser processes the injected HTML and its event handler, the JavaScript executes.

This is an XSS vulnerability.

An attacker might use XSS to:

- Read accessible data from the page.
- Perform actions as the logged-in user.
- Modify page content.
- Steal data accessible to JavaScript.
- Send information to an external server.

### **Types of XSS**

There are three important types.

#### **A. Stored XSS**

Malicious content is saved on the server and displayed to other users.

Example:

1. An attacker submits a malicious comment.
2. The application saves it in the database.
3. Another user opens the comments page.
4. The application renders the malicious content unsafely.
5. The browser executes the injected script.

#### **B. Reflected XSS**

Malicious input comes from a request and is immediately included in the response.

Example:

1. An attacker creates a URL containing malicious input.
2. A user opens the URL.
3. The vulnerable application includes the input in the page.
4. The browser executes the injected script.

#### **C. DOM-based XSS**

The vulnerability exists in client-side JavaScript.

Example:

```
const params = new URLSearchParams(window.location.search);

const name = params.get("name");

document.querySelector("#welcome").innerHTML = name;
```

If an attacker supplies HTML containing executable behavior, the unsafe DOM insertion creates a risk.

### **How to prevent XSS**

#### **Rule 1: Prefer textContent**

Unsafe:

```
element.innerHTML = userInput;
```

Safer for plain text:

```
element.textContent = userInput;
```

`textContent` treats the input as text rather than parsing it as HTML.

#### **Rule 2: Sanitize HTML when HTML is required**

Sometimes your application must display formatted user-generated HTML.

For example, a rich-text editor might allow bold text and links.

In this situation, use a trusted HTML sanitization library such as DOMPurify.

```
const cleanHTML = DOMPurify.sanitize(userInput);

element.innerHTML = cleanHTML;
```

Sanitization removes unsafe markup and attributes according to the sanitizer's rules.

Do not write your own HTML sanitizer using regular expressions.

#### **Rule 3: Use Content Security Policy (CSP)**

CSP is a browser security mechanism configured through HTTP response headers.

Example:

```
Content-Security-Policy: default-src 'self'; script-src 'self'
```

This policy restricts resource loading and script execution according to the configured rules.

A strict CSP helps reduce the impact of XSS.

Avoid allowing arbitrary inline scripts or unsafe script sources.

#### **Rule 4: Avoid dangerous DOM APIs**

Be careful with:

- `innerHTML`
- `outerHTML`
- `document.write()`
- `insertAdjacentHTML()`
- `eval()`
- `new Function()`

These APIs are not automatically vulnerabilities in every use. The risk comes from passing untrusted input into dangerous execution or HTML-parsing contexts.

## **Cross-Site Request Forgery (CSRF)**

CSRF tricks a user's browser into sending an unwanted request to a website where the user is already authenticated.

Consider this situation:

1. You log in to a banking website.
2. The website stores your session in a cookie.
3. You visit an attacker's website in another tab.
4. That website tries to make your browser send an unwanted request to the bank.
5. If the browser includes your bank's authentication cookie and the server lacks proper CSRF protection, the request might succeed.

The attacker exploits the browser's existing authenticated session.

### **How to prevent CSRF**

#### **A. SameSite cookies**

Example:

```
Set-Cookie: sessionId=abc123; Secure; HttpOnly; SameSite=Lax
```

`SameSite` controls when cookies are sent with cross-site requests.

Common values:

| Value  | Behavior                                                |
| ------ | ------------------------------------------------------- |
| Strict | Restricts cookies in cross-site contexts                |
| Lax    | Allows cookies in some top-level cross-site navigations |
| None   | Allows cross-site cookie use, requires Secure           |

The right setting depends on the application's authentication and navigation requirements.

#### **B. CSRF tokens**

The server generates a unique token and requires it with protected requests.

Example:

```
async function updateEmployee(employee) {
  const response = await fetch("/api/employees/101", {
    method: "PUT",
    headers: {
      "Content-Type": "application/json",
      "X-CSRF-Token": csrfToken
    },
    body: JSON.stringify(employee)
  });

  return response.json();
}
```

The server validates the token before processing the request.

The token must be generated and validated securely. Simply placing an arbitrary value in a header does not provide CSRF protection.

#### **C. Validate request origin**

The server should validate the request's origin where appropriate.

Important distinction:

- XSS injects malicious script into a trusted website.
- CSRF tricks the browser into sending an unwanted authenticated request.

`HttpOnly` helps prevent JavaScript from reading cookies, but it does not independently prevent CSRF.

## **SQL Injection and Command Injection**

These are backend vulnerabilities, but frontend developers should understand how they happen.

### **SQL Injection**

SQL injection occurs when an application combines untrusted input with SQL commands unsafely.

Example of vulnerable backend code:

```
const query =
  "SELECT * FROM users WHERE name = '" + username + "'";
```

Suppose the user enters:

```
' OR '1'='1
```

The resulting query structure is altered.

This might expose unauthorized records.

### **Prevention**

Use parameterized queries.

Example using a database API with placeholders:

```
const result = await db.query(
  "SELECT * FROM users WHERE name = ?",
  [username]
);
```

The database treats the supplied value as data rather than SQL syntax.

### **Command Injection**

Command injection happens when untrusted input is inserted into an operating system command without safe handling.

For example, a backend server might pass a user-provided filename into a shell command.

An attacker could alter the intended command.

Prevention:

- Avoid shell execution when possible.
- Use safe APIs instead of shell commands.
- Validate input against strict rules.
- Pass arguments separately using safe process APIs.
- Apply least-privilege permissions.

Frontend validation does not replace backend protection.

## **CORS (Cross-Origin Resource Sharing)**

CORS is a browser security mechanism that controls whether frontend JavaScript from one origin is allowed to access responses from another origin.

First, understand an origin.

An origin consists of:

```
scheme + hostname + port
```

For example:

```
https://example.com:443
```

These are different origins:

```
https://example.com
http://example.com
https://api.example.com
https://example.com:8080
```

Even though some URLs look similar, differences in scheme, hostname or port create different origins.

### **Example**

Your frontend runs at:

```
http://localhost:5173
```

Your backend runs at:

```
http://localhost:3000
```

These are different origins because their ports differ.

Your frontend makes a request:

```
fetch("http://localhost:3000/api/employees")
  .then(response => response.json())
  .then(data => console.log(data));
```

The browser checks the backend's CORS response headers.

A permitted response might include:

```
Access-Control-Allow-Origin: http://localhost:5173
```

If the server does not permit the requesting origin, the browser blocks JavaScript from accessing the response.

### **Simple CORS request**

A request using standard methods and safelisted headers with an appropriate content type might qualify as a simple CORS request.

The browser sends the request and checks the server's response.

### **Preflight request**

Some cross-origin requests require a preflight request.

The browser sends an `OPTIONS` request first.

Example:

```
fetch("https://api.example.com/employees", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json",
    "Authorization": "Bearer token"
  },
  body: JSON.stringify({
    name: "John"
  })
});
```

The browser might send an `OPTIONS` request before the actual `PUT`.

The server needs to permit the relevant origin, method and headers.

Example response headers:

```
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

### **Important CORS facts**

1. CORS is enforced by browsers.
2. CORS permission is configured by the server.
3. Frontend JavaScript cannot bypass CORS by adding arbitrary request headers.
4. CORS is not authentication.
5. CORS is not a replacement for authorization.
6. A server-to-server request is not subject to browser CORS enforcement.

### **CORS with credentials**

If cookies or other credentials are included in a cross-origin request:

```
fetch("https://api.example.com/profile", {
  credentials: "include"
});
```

The server must return an explicit allowed origin and:

```
Access-Control-Allow-Credentials: true
```

It cannot use `Access-Control-Allow-Origin: *` for credentialed CORS responses.

## **AAuthentication vs Authorization**

These two terms are frequently confused.

### **Authentication**

Authentication answers:

"Who are you?"

Examples:

- Username and password.
- OTP.
- Biometric login.
- Authentication token.

### **Authorization**

Authorization answers:

"What are you allowed to do?"

For example:

| User role | Permission                     |
| --------- | ------------------------------ |
| Admin     | Add, edit and delete employees |
| Manager   | View and edit employees        |
| Employee  | View own profile               |

A user might be authenticated but not authorized to delete employee records.

### **Frontend example**

```
function canDeleteEmployee(user) {
  return user.role === "admin";
}
```

You might use this to hide the Delete button:

```
if (canDeleteEmployee(user)) {
  showDeleteButton();
}
```

But this is only a user-interface restriction.

An attacker can modify frontend code or send API requests directly.

The backend must independently verify permissions for every protected operation.

Never rely on frontend authorization as the actual security boundary.

## **Secure token and session handling**

Applications often use authentication tokens or session cookies.

### **localStorage token example**

```
localStorage.setItem("token", "abc123");
```

This is convenient, but any JavaScript executing in the same origin can read the token.

An XSS vulnerability might expose it.

### **HttpOnly cookie approach**

A server can set a cookie:

```
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```

JavaScript cannot read this cookie through `document.cookie`.

The browser sends it with eligible requests.

This reduces exposure to token theft through JavaScript.

However:

- HttpOnly does not prevent XSS itself.
- HttpOnly does not prevent CSRF by itself.
- Cookie configuration and server-side validation remain important.

### **What should you remember?**

For browser applications, a server-managed session using appropriately configured HttpOnly cookies is often a strong option.

The right design depends on the application, authentication architecture and deployment requirements.

## **HTTPS and secure communication**

HTTPS encrypts communication between the browser and server using TLS.

It provides:

- Confidentiality.
- Integrity.
- Server authentication.

Without HTTPS, network attackers might intercept or modify traffic.

Example:

```
fetch("https://api.example.com/employees");
```

Use HTTPS for production APIs and avoid transmitting sensitive information over plain HTTP.

Also remember:

- Never put passwords or secrets in URLs.
- Do not hardcode private API keys in frontend JavaScript.
- Frontend code is visible to users.
- Validate important data on the server.
- Apply authorization checks on the server.

A frontend environment variable is not a safe place for a private secret if the build exposes it to browser code.

## **Input validation and output encoding**

Suppose your Employee Management System has a form:

```
<input id="employeeName" type="text">
```

You should validate the input before using it.

```
function validateEmployeeName(name) {
  const trimmedName = name.trim();

  if (trimmedName.length === 0) {
    return false;
  }

  if (trimmedName.length > 50) {
    return false;
  }

  return true;
}
```

This helps with application correctness.

But remember the distinction:

- Validation checks whether input follows expected rules.
- Sanitization removes or transforms unsafe content for a particular context.
- Output encoding makes data safe for the context where it is displayed.

For example, HTML text, HTML attributes, URLs and JavaScript strings have different encoding requirements.

Do not assume one generic escaping function works in every context.

Also, client-side validation is not enough. The server must validate incoming data too.

## **Other important frontend security risks**

### **A. Clickjacking**

An attacker places your website inside a hidden or disguised frame and tricks users into clicking something they did not intend.

Common protections include:

- `Content-Security-Policy: frame-ancestors`.
- `X-Frame-Options` for older compatibility.

### **B. Open redirects**

An application redirects users to a URL supplied by an attacker.

Example of unsafe logic:

```
const destination = new URLSearchParams(location.search)
  .get("next");

window.location.href = destination;
```

An attacker might supply an external phishing URL.

Prevention:

- Allow only approved redirect destinations.
- Prefer known internal routes.
- Validate destination URLs before redirecting.

### **C. Sensitive information in logs**

Avoid logging:

- Passwords.
- Authentication tokens.
- Session identifiers.
- Sensitive personal data.

Example:

```
// Avoid
console.log("User token:", token);
```

### **D. Dependency vulnerabilities**

Third-party libraries can contain security flaws.

Good practices:

- Keep dependencies updated.
- Review security advisories.
- Remove unused dependencies.
- Run dependency security checks.
- Use trusted packages.

## **Practical security checklist for a Vue application**

When building your Employee Management System, follow these rules:

| Area                   | Good practice                                         |
| ---------------------- | ----------------------------------------------------- |
| User-generated content | Prefer text interpolation and `textContent`           |
| HTML rendering         | Sanitize untrusted HTML                               |
| Authentication         | Use a suitable secure session design                  |
| Cookies                | Configure HttpOnly, Secure and SameSite appropriately |
| API calls              | Use HTTPS                                             |
| CORS                   | Configure allowed origins on the backend              |
| Authorization          | Verify permissions on the backend                     |
| Forms                  | Validate on both frontend and backend                 |
| Redirects              | Validate destination URLs                             |
| Dependencies           | Check and update vulnerable packages                  |
| DOM events             | Avoid unsafe dynamic script execution                 |
| Secrets                | Never expose private credentials in frontend code     |

Vue escapes interpolated text by default:

```
<template>
  <p>{{ employeeName }}</p>
</template>
```

This is safer than inserting untrusted HTML.

Be careful with:

```
<template>
  <div v-html="employeeContent"></div>
</template>
```

`v-html` inserts HTML into the DOM. Sanitize untrusted content before using it.

## **Interview questions with answers**

### **Q1. What is XSS?**

Answer:

Cross-Site Scripting is a vulnerability where malicious scripts are injected into a website and executed in another user's browser.

Common types are stored, reflected and DOM-based XSS.

### **Q2. What is the difference between stored XSS and reflected XSS?**

Answer:

- Stored XSS saves malicious content on the server and displays it later.
- Reflected XSS includes malicious input in an immediate response, often through a crafted request.

### **Q3. How do you prevent XSS?**

Answer:

- Prefer `textContent` for plain text.
- Sanitize HTML when rendering user-generated markup.
- Use context-appropriate output encoding.
- Configure a strict CSP.
- Avoid unsafe DOM APIs with untrusted input.

### **Q4. What is CSRF?**

Answer:

CSRF tricks a user's browser into sending an unwanted authenticated request to a website where the user is already logged in.

### **Q5. What is the difference between XSS and CSRF?**

Answer:

- XSS injects malicious code into a trusted website.
- CSRF tricks the browser into sending an authenticated request.

XSS targets script execution. CSRF targets the user's authenticated session.

### **Q6. What is CORS?**

Answer:

Cross-Origin Resource Sharing is a browser security mechanism that uses server response headers to control whether frontend JavaScript can access cross-origin responses.

### **Q7. Can frontend JavaScript fix a CORS error?**

Answer:

No.

The server must configure the appropriate CORS response headers. Frontend code cannot grant itself cross-origin permission.

### **Q8. What is a preflight request?**

Answer:

It is an `OPTIONS` request sent by the browser before certain cross-origin requests.

It checks whether the server permits the requested origin, method and headers.

### **Q9. What is the difference between authentication and authorization?**

Answer:

- Authentication verifies identity.
- Authorization checks permissions.

### **Q10. Why is localStorage risky for authentication tokens?**

Answer:

JavaScript executing in the same origin can read localStorage.

An XSS vulnerability might allow an attacker to steal a stored token.

### **Q11. Does HttpOnly prevent CSRF?**

Answer:

No.

HttpOnly prevents JavaScript from reading the cookie. CSRF protection requires other measures, such as appropriate SameSite settings and CSRF tokens.

### **Q12. Is frontend validation enough?**

Answer:

No.

Users can bypass frontend validation by modifying JavaScript or sending requests directly.

The backend must validate and authorize every relevant request.

### **Q13. Is CORS a security mechanism for authentication?**

Answer:

No.

CORS controls browser access to cross-origin responses. It does not establish a user's identity or permission to access data.

### **Q14. Why should you avoid storing API secrets in frontend code?**

Answer:

Frontend code is delivered to the browser and is visible to users.

Private credentials must stay on a trusted server.

### **Q15. What is CSP?**

Answer:

Content Security Policy is a browser security mechanism configured through HTTP headers. It restricts where resources can load from and which scripts can execute.

## **Revision**

| Concept        | Main point                                         |
| -------------- | -------------------------------------------------- |
| XSS            | Injected script executes in a website              |
| Stored XSS     | Malicious content is saved                         |
| Reflected XSS  | Malicious input is reflected in a response         |
| DOM-based XSS  | Unsafe client-side DOM handling                    |
| CSRF           | Tricks browser into sending authenticated requests |
| CORS           | Controls cross-origin response access              |
| SQL Injection  | Alters database queries through unsafe input       |
| Authentication | Verifies identity                                  |
| Authorization  | Checks permissions                                 |
| HTTPS          | Encrypts browser-server communication              |
| CSP            | Restricts resource and script behavior             |
| HttpOnly       | Prevents JavaScript from reading a cookie          |

# **Final JavaScript Assessment**

## **Section 1: Core JavaScript Fundamentals**

### **Q1. What is the output?**

```
console.log(a);

var a = 10;
```

Answer:

```
undefined
```

Explanation:

JavaScript hoists the `var` declaration to the top of its scope.

The code behaves conceptually like this:

```
var a;

console.log(a);

a = 10;
```

The declaration exists before the assignment. Its initial value is `undefined`.

### **Q2. What happens here?**

```
console.log(a);

let a = 10;
```

Answer: `ReferenceError`.

Explanation:

`let` declarations are hoisted, but they remain in the Temporal Dead Zone (TDZ) until execution reaches the declaration.

You cannot access the variable before initialization.

### **Q3. What is the output?**

```
console.log(5 + "10");
console.log(5 - "10");
console.log("5" * 2);
```

Answer:

```
510
-5
10
```

Explanation:

- `+` performs string concatenation when one operand is a string.
- `-` converts operands to numbers.
- `*` also converts operands to numbers.

This behavior is called type coercion.

### **Q4. What is the difference between&#x20;**`==`**&#x20;and&#x20;**`===`**?**

Answer:

- `==` compares values after performing type coercion when needed.
- `===` compares without type coercion. Both type and value must match.

Example:

```
console.log(10 == "10");  // true
console.log(10 === "10"); // false
```

Use `===` by default to avoid unexpected conversions.

### **Q5. What is the output?**

```
console.log(Boolean(""));
console.log(Boolean("false"));
console.log(Boolean(0));
console.log(Boolean([]));
console.log(Boolean({}));
```

Answer:

```
false
true
false
true
true
```

Explanation:

Falsy values include:

- `false`
- `0`, `-0`
- `""`
- `null`
- `undefined`
- `NaN`

Empty arrays and empty objects are truthy in JavaScript.

### **Q6. What is the difference between&#x20;**`null`**&#x20;and&#x20;**`undefined`**?**

Answer:

`undefined` usually means a value has not been assigned.

`null` represents an intentional absence of a value.

Example:

```
let employeeName;

let employeeAddress = null;

console.log(employeeName);  // undefined
console.log(employeeAddress); // null
```

One important detail:

```
typeof null; // "object"
```

This is a historical JavaScript behavior.

### **Q7. What is the output?**

```
let x = 10;

{
    let x = 20;
    console.log(x);
}

console.log(x);
```

Answer:

```
20
10
```

Explanation:

The inner block creates a separate block-scoped variable named `x`.

The outer variable remains unchanged.

### **Q8. Write a function to find the largest of three numbers.**

Answer:

```
function findLargest(a, b, c) {
    if (a >= b && a >= c) {
        return a;
    } else if (b >= a && b >= c) {
        return b;
    } else {
        return c;
    }
}

console.log(findLargest(10, 25, 15));
```

Output:

```
25
```

Explanation:

1. Compare `a` with `b` and `c`.
2. If `a` is not the largest, compare `b` with both.
3. Otherwise, `c` is the largest.

Time complexity: O(1).

Auxiliary space complexity: O(1).

### **Q9. Write a function to check whether a number is a palindrome.**

A palindrome reads the same forward and backward.

Answer:

```
function isPalindrome(num) {
    let original = num;
    let reversed = 0;

    while (num > 0) {
        let digit = num % 10;

        reversed = reversed * 10 + digit;

        num = Math.floor(num / 10);
    }

    return original === reversed;
}

console.log(isPalindrome(121));  // true
console.log(isPalindrome(123));  // false
```

Explanation:

For `121`:

1. Extract `1`, reversed becomes `1`.
2. Extract `2`, reversed becomes `12`.
3. Extract `1`, reversed becomes `121`.
4. Compare the original and reversed numbers.

Time complexity: O(d), where `d` is the number of digits.

Auxiliary space complexity: O(1).

This version assumes a non-negative integer.

### **Q10. What is the difference between&#x20;**`break`**&#x20;and&#x20;**`continue`**?**

Answer:

`break` terminates the entire loop.

`continue` skips the current iteration and moves to the next iteration.

Example:

```
for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

Output:

```
1
2
4
5
```

When `i` becomes `3`, JavaScript skips the `console.log()` statement for that iteration.

## **Section 1: Key points to remember**

- `var` is function-scoped. `let` and `const` are block-scoped.
- `===` avoids type coercion during comparison.
- Empty arrays and objects are truthy.
- `null` represents intentional absence. `undefined` often represents an unassigned value.
- `return` sends a value back from a function. `console.log()` only displays it.
- `break` exits a loop. `continue` skips one iteration.

## **Section 2: Scope, Hoisting, Closures and Execution Context**

### **Q1. What is the output?**

```
var x = 10;

function test() {
    var x = 20;
    console.log(x);
}

test();
console.log(x);
```

Answer:

```
20
10
```

Explanation:

The function creates its own function scope.

- The `x` inside `test()` is a local variable.
- The `x` outside the function is a global variable.
- The local variable does not change the global variable.

This is an example of function scope.

### **Q2. What is the output?**

```
let a = 10;

function test() {
    let a = 20;

    if (true) {
        let a = 30;
        console.log(a);
    }

    console.log(a);
}

test();
console.log(a);
```

Answer:

```
30
20
10
```

Explanation:

Each block creates a separate scope.

- Inside the `if` block, `a` is `30`.
- Inside the function but outside the `if`, `a` is `20`.
- Outside the function, `a` is `10`.

### **Q3. What is the output?**

```
console.log(a);

var a = 10;

function test() {
    console.log(b);
    var b = 20;
}

test();
```

Answer:

```
undefined
undefined
```

Explanation:

Both `var` declarations are hoisted within their respective scopes.

Conceptually:

```
var a;

function test() {
    var b;
    console.log(b);
    b = 20;
}

console.log(a);
a = 10;

test();
```

The variables exist before their assignments, so their initial values are `undefined`.

### **Q4. What happens here?**

```
console.log(test());

function test() {
    return "Hello";
}
```

Answer:

```
Hello
```

Explanation:

Function declarations are hoisted with their function definitions.

You can call a function declaration before its position in the source code.

Compare this with a function expression:

```
console.log(test());

var test = function () {
    return "Hello";
};
```

This produces a `TypeError` because `test` is initially `undefined`, and JavaScript cannot call `undefined` as a function.

### **Q5. What is a closure?**

Answer:

A closure is created when a function retains access to variables from its outer lexical scope, even after the outer function has finished executing.

Example:

```
function createCounter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const counter = createCounter();

console.log(counter());
console.log(counter());
console.log(counter());
```

Output:

```
1
2
3
```

Explanation:

1. `createCounter()` creates `count`.
2. It returns an inner function.
3. The outer function finishes executing.
4. The returned function still accesses `count`.
5. Each call updates the same variable.

The closure preserves access to the variable, not a frozen copy of its value.

### **Q6. How do you create private data using closures?**

Answer:

```
function createEmployee() {
    let salary = 50000;

    return {
        getSalary: function () {
            return salary;
        },

        increaseSalary: function (amount) {
            salary += amount;
        }
    };
}

const employee = createEmployee();

console.log(employee.getSalary());

employee.increaseSalary(5000);

console.log(employee.getSalary());
console.log(employee.salary);
```

Output:

```
50000
55000
undefined
```

Explanation:

- `salary` is local to `createEmployee()`.
- The returned methods access it through closures.
- Outside code cannot directly access the local variable.
- The methods provide controlled access to the data.

This is a basic form of data privacy.

### **Q7. What is the output?**

```
for (var i = 1; i <= 3; i++) {
    setTimeout(function () {
        console.log(i);
    }, 1000);
}
```

Answer:

```
4
4
4
```

Explanation:

`var` is function-scoped, not block-scoped.

All three callbacks refer to the same `i` variable.

The loop finishes first. At that point, `i` is `4`.

After approximately one second, all three callbacks read that same value.

Fix it using `let`:

```
for (let i = 1; i <= 3; i++) {
    setTimeout(function () {
        console.log(i);
    }, 1000);
}
```

Output:

```
1
2
3
```

Each loop iteration gets its own `let` binding.

### **Q8. What is execution context?**

Answer:

An execution context is the environment JavaScript creates to execute code.

It tracks information such as:

- Variables and function declarations.
- The current scope.
- The value of `this`.
- The code being executed.

JavaScript creates a global execution context when a script starts.

When a function is called, JavaScript creates a function execution context and pushes it onto the call stack.

Example:

```
function first() {
    second();
}

function second() {
    console.log("Inside second");
}

first();
```

Execution order:

1. Global execution context is created.
2. `first()` is called and pushed onto the stack.
3. `second()` is called and pushed onto the stack.
4. `second()` finishes and is removed.
5. `first()` finishes and is removed.
6. The global context remains until script execution finishes.

### **Q9. What is the call stack?**

Answer:

The call stack tracks active function calls. It follows Last In, First Out (LIFO).

Example:

```
function one() {
    two();
}

function two() {
    three();
}

function three() {
    console.log("Hello");
}

one();
```

Stack progression:

```
one()
one() → two()
one() → two() → three()
```

Then functions return in reverse order:

```
three() finishes
two() finishes
one() finishes
```

A function that calls itself repeatedly without reaching a base case can cause a stack overflow.

### **Q10. What is the difference between lexical scope and dynamic scope?**

Answer:

Lexical scope means variable access depends on where a function is written in the source code.

Dynamic scope would mean variable access depends on the calling function.

JavaScript uses lexical scope.

Example:

```
let name = "Global";

function outer() {
    let name = "Outer";

    function inner() {
        console.log(name);
    }

    return inner;
}

const result = outer();

function caller() {
    let name = "Caller";
    result();
}

caller();
```

Output:

```
Outer
```

Explanation:

`inner()` was defined inside `outer()`.

It therefore retains access to `outer()`'s lexical environment. Calling it from `caller()` does not change where it looks for `name`.

### **Q11. What is the difference between&#x20;**`var`**,&#x20;**`let`**&#x20;and&#x20;**`const`**?**

Answer:

| Feature                     | var         | let         | const       |
| --------------------------- | ----------- | ----------- | ----------- |
| Scope                       | Function    | Block       | Block       |
| Reassignment                | Allowed     | Allowed     | Not allowed |
| Redeclaration in same scope | Allowed     | Not allowed | Not allowed |
| Hoisted                     | Yes         | Yes         | Yes         |
| Initial value               | `undefined` | TDZ         | TDZ         |

Example:

```
var a = 10;
var a = 20; // Allowed

let b = 10;
b = 20; // Allowed

const c = 10;
// c = 20; // TypeError
```

Important: `const` prevents reassignment. It does not make objects immutable.

```
const employee = {
    name: "Ravi"
};

employee.name = "Kiran"; // Allowed

console.log(employee.name);
```

Output:

```
Kiran
```

### **Q12. Coding problem: Create a counter using closures.**

Requirement:

- Start the counter at zero.
- Provide an `increment()` method.
- Provide a `decrement()` method.
- Provide a `getValue()` method.
- Do not allow outside code to modify the counter directly.

Answer:

```
function createCounter() {
    let count = 0;

    return {
        increment() {
            count++;
        },

        decrement() {
            count--;
        },

        getValue() {
            return count;
        }
    };
}

const counter = createCounter();

counter.increment();
counter.increment();
counter.decrement();

console.log(counter.getValue());
```

Output:

```
1
```

Explanation:

- `count` stays inside the function.
- The returned methods retain access to it.
- Outside code interacts with the counter only through those methods.

Time complexity per method: O(1).

Auxiliary space: O(1).

## **Section 2: Key points to remember**

- Scope determines where variables are accessible.
- Hoisting explains how declarations behave before their source-code position.
- Closures preserve access to outer lexical variables.
- JavaScript uses lexical scope.
- Execution contexts represent active code execution environments.
- The call stack follows LIFO.
- `let` creates a separate binding for each loop iteration in the earlier example.

## **Section 3: Functions, Prototypes, Inheritance and Classes**

### **Q1. What is the difference between a function declaration and a function expression?**

Answer:

Function declaration:

```
function greet() {
    return "Hello";
}

console.log(greet());
```

Function expression:

```
const greet = function () {
    return "Hello";
};

console.log(greet());
```

Both create functions, but their hoisting behavior differs.

- Function declarations are available before their position in the code.
- Function expressions follow the hoisting behavior of the variable used to store them.

### **Q2. What is the difference between regular functions and arrow functions?**

Answer:

Regular function:

```
const employee = {
    name: "Ravi",

    greet: function () {
        console.log(this.name);
    }
};

employee.greet();
```

Output:

```
Ravi
```

Arrow function:

```
const employee = {
    name: "Ravi",

    greet: () => {
        console.log(this.name);
    }
};

employee.greet();
```

The arrow function does not create its own `this`. It inherits `this` from its surrounding lexical environment.

In this example, it does not refer to the `employee` object.

Key differences:

| Feature                  | Regular function                        | Arrow function            |
| ------------------------ | --------------------------------------- | ------------------------- |
| Own `this`               | Yes                                     | No                        |
| Own `arguments`          | Yes                                     | No                        |
| Constructor with `new`   | Yes, if constructable                   | No                        |
| Own `prototype` property | Usually yes for constructable functions | No                        |
| Implicit return          | No                                      | Yes, with expression body |

### **Q3. What is the difference between parameters and arguments?**

Answer:

Parameters are variables listed in a function definition.

Arguments are actual values passed when calling the function.

```
function add(a, b) {
    return a + b;
}

add(10, 20);
```

Here:

- `a` and `b` are parameters.
- `10` and `20` are arguments.

### **Q4. What are default parameters?**

Answer:

Default parameters provide fallback values when an argument is omitted or explicitly passed as `undefined`.

```
function greet(name = "Guest") {
    return `Hello ${name}`;
}

console.log(greet("Ravi"));
console.log(greet());
console.log(greet(undefined));
console.log(greet(null));
```

Output:

```
Hello Ravi
Hello Guest
Hello Guest
Hello null
```

`null` does not trigger the default value.

### **Q5. What are rest parameters?**

Answer:

Rest parameters collect multiple arguments into a single array.

```
function calculateTotal(...prices) {
    let total = 0;

    for (let price of prices) {
        total += price;
    }

    return total;
}

console.log(calculateTotal(100, 200, 300));
```

Output:

```
600
```

`...prices` collects all remaining arguments into an array.

Rest parameters must be the last parameter in a function definition.

### **Q6. What is the difference between rest and spread?**

Answer:

Both use `...`, but their purposes differ.

Rest collects values.

Spread expands values.

Rest example:

```
function add(...numbers) {
    return numbers.reduce((sum, num) => sum + num, 0);
}

console.log(add(10, 20, 30));
```

Spread example:

```
const numbers = [10, 20, 30];

console.log(Math.max(...numbers));
```

Output:

```
60
```

### **Q7. What is a higher-order function?**

Answer:

A higher-order function either:

- Accepts another function as an argument.
- Returns another function.

Example:

```
function calculate(a, b, operation) {
    return operation(a, b);
}

function add(x, y) {
    return x + y;
}

console.log(calculate(10, 20, add));
```

Output:

```
30
```

`calculate()` is a higher-order function because it accepts another function.

### **Q8. What is a callback function?**

Answer:

A callback is a function passed to another function to be called later or during its execution.

```
function processEmployee(name, callback) {
    console.log("Processing:", name);

    callback();
}

function completed() {
    console.log("Processing completed");
}

processEmployee("Ravi", completed);
```

Output:

```
Processing: Ravi
Processing completed
```

Callbacks are common in:

- Event handling.
- Array methods.
- Timers.
- Asynchronous operations.

### **Q9. What is&#x20;**`this`**&#x20;in JavaScript?**

Answer:

`this` refers to a value determined by how a regular function is called.

Example:

```
const employee = {
    name: "Ravi",

    display() {
        console.log(this.name);
    }
};

employee.display();
```

Output:

```
Ravi
```

Here, the method is called through `employee`, so `this` refers to `employee`.

Now consider:

```
const display = employee.display;

display();
```

In strict mode, `this` is `undefined` because the function is called without an object receiver.

The value of `this` depends on the call site, not simply where the function was defined.

### **Q10. Explain&#x20;**`call()`**,&#x20;**`apply()`**&#x20;and&#x20;**`bind()`**.**

Answer:

These methods let you explicitly set `this` for a regular function.

```
function introduce(city, country) {
    console.log(
        `${this.name} lives in ${city}, ${country}`
    );
}

const employee = {
    name: "Ravi"
};
```

Using `call()`:

```
introduce.call(employee, "Hyderabad", "India");
```

Using `apply()`:

```
introduce.apply(employee, ["Hyderabad", "India"]);
```

Using `bind()`:

```
const employeeIntro = introduce.bind(
    employee,
    "Hyderabad",
    "India"
);

employeeIntro();
```

All produce:

```
Ravi lives in Hyderabad, India
```

Difference:

- `call()` invokes the function immediately with individual arguments.
- `apply()` invokes the function immediately with arguments in an array-like collection.
- `bind()` returns a new function with `this` and optionally some arguments fixed.

Arrow functions do not have their own `this`, so these methods cannot change their `this` value.

### **Q11. What is a constructor function?**

Answer:

A constructor function creates objects using the `new` keyword.

```
function Employee(name, salary) {
    this.name = name;
    this.salary = salary;
}

const employee1 = new Employee("Ravi", 50000);
const employee2 = new Employee("Priya", 60000);

console.log(employee1.name);
console.log(employee2.salary);
```

Output:

```
Ravi
60000
```

When you call a constructor with `new`, JavaScript:

1. Creates a new object.
2. Links it to the constructor's prototype.
3. Calls the constructor with `this` referring to the new object.
4. Returns the new object, unless the constructor explicitly returns another object.

### **Q12. What is a prototype?**

Answer:

A prototype is an object from which another object can inherit properties and methods.

Example:

```
function Employee(name) {
    this.name = name;
}

Employee.prototype.greet = function () {
    return `Hello, ${this.name}`;
};

const employee1 = new Employee("Ravi");
const employee2 = new Employee("Priya");

console.log(employee1.greet());
console.log(employee2.greet());

console.log(
    employee1.greet === employee2.greet
);
```

Output:

```
Hello, Ravi
Hello, Priya
true
```

Explanation:

Both employee objects inherit the same `greet` method.

JavaScript looks for a property:

1. On the object itself.
2. On its prototype.
3. On the prototype's prototype.
4. Until it reaches `null`.

This is called the prototype chain.

### **Q13. What is prototypal inheritance?**

Answer:

Prototypal inheritance allows one object to access properties and methods from another object through its prototype chain.

```
const person = {
    greet() {
        return "Hello";
    }
};

const employee = Object.create(person);

employee.name = "Ravi";

console.log(employee.name);
console.log(employee.greet());
```

Output:

```
Ravi
Hello
```

`employee` does not own the `greet()` method. It inherits the method from `person`.

### **Q14. What are JavaScript classes?**

Answer:

Classes provide cleaner syntax for creating objects and managing inheritance.

```
class Employee {
    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    display() {
        return `${this.name}: ${this.salary}`;
    }
}

const employee = new Employee("Ravi", 50000);

console.log(employee.display());
```

Output:

```
Ravi: 50000
```

Important:

JavaScript classes use the prototype system internally. They are not a completely separate inheritance system.

### **Q15. Explain&#x20;**`extends`**&#x20;and&#x20;**`super()`**.**

Answer:

`extends` creates a child class that inherits from a parent class.

`super()` calls the parent constructor.

```
class Employee {
    constructor(name) {
        this.name = name;
    }

    display() {
        console.log(this.name);
    }
}

class Manager extends Employee {
    constructor(name, department) {
        super(name);

        this.department = department;
    }

    showDepartment() {
        console.log(this.department);
    }
}

const manager = new Manager("Ravi", "Engineering");

manager.display();
manager.showDepartment();
```

Output:

```
Ravi
Engineering
```

In a derived class constructor, you must call `super()` before accessing `this`.

### **Q16. What is method overriding?**

Answer:

Method overriding happens when a child class provides its own implementation of a method inherited from its parent.

```
class Employee {
    work() {
        console.log("Employee is working");
    }
}

class Manager extends Employee {
    work() {
        console.log("Manager is managing the team");
    }
}

const manager = new Manager();

manager.work();
```

Output:

```
Manager is managing the team
```

The child implementation takes precedence when the method is called on the child object.

### **Q17. What are static methods?**

Answer:

Static methods belong to the class itself, not to individual instances.

```
class Employee {
    static companyName() {
        return "Capgemini";
    }
}

console.log(Employee.companyName());
```

Output:

```
Capgemini
```

This does not work:

```
const employee = new Employee();

// employee.companyName();
```

You call the static method through the class.

### **Q18. Coding problem: Create an Employee and Manager class.**

Requirements:

- Employee stores name and salary.
- Employee has a method to display details.
- Manager inherits from Employee.
- Manager also stores a department.
- Manager overrides the display method.

Answer:

```
class Employee {
    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }

    display() {
        console.log(`Name: ${this.name}`);
        console.log(`Salary: ${this.salary}`);
    }
}

class Manager extends Employee {
    constructor(name, salary, department) {
        super(name, salary);

        this.department = department;
    }

    display() {
        super.display();

        console.log(`Department: ${this.department}`);
    }
}

const manager = new Manager(
    "Ravi",
    80000,
    "Engineering"
);

manager.display();
```

Output:

```
Name: Ravi
Salary: 80000
Department: Engineering
```

Explanation:

- `Employee` defines the common properties.
- `Manager` inherits those properties.
- `super(name, salary)` initializes the parent class.
- `super.display()` reuses the parent method.
- The child class adds department information.

## **Section 3: Key points to remember**

- Regular functions have their own `this`. Arrow functions inherit it lexically.
- Rest collects arguments. Spread expands values.
- Higher-order functions accept or return functions.
- Closures preserve access to outer variables.
- `call()` and `apply()` invoke immediately. `bind()` returns a new function.
- Constructor functions create objects with `new`.
- Prototypes enable shared methods and inheritance.
- Classes provide syntax over JavaScript's prototype system.
- `extends` and `super()` support class inheritance.
- Static methods belong to the class, not its instances.

## **Section 4: Arrays, Objects and Higher-Order Methods**

### **Q1. What is the difference between an array and an object?**

Answer:

An array stores an ordered collection of values. An object stores data as key-value pairs.

Array:

```
const employees = ["Ravi", "Priya", "Arun"];

console.log(employees[0]);
```

Output:

```
Ravi
```

Object:

```
const employee = {
    name: "Ravi",
    salary: 50000
};

console.log(employee.name);
```

Output:

```
Ravi
```

Use arrays when order and indexed access matter. Use objects when you need named properties.

### **Q2. What is the difference between&#x20;**`map()`**,&#x20;**`filter()`**&#x20;and&#x20;**`reduce()`**?**

Answer:

`map()` transforms every element and returns a new array.

```
const numbers = [1, 2, 3];

const result = numbers.map(num => num * 2);

console.log(result);
```

Output:

```
[2, 4, 6]
```

`filter()` selects elements that satisfy a condition.

```
const numbers = [1, 2, 3, 4, 5];

const result = numbers.filter(num => num % 2 === 0);

console.log(result);
```

Output:

```
[2, 4]
```

`reduce()` combines elements into one accumulated result.

```
const numbers = [1, 2, 3, 4];

const total = numbers.reduce(
    (sum, num) => sum + num,
    0
);

console.log(total);
```

Output:

```
10
```

Comparison:

| Method     | Purpose            | Returns            |
| ---------- | ------------------ | ------------------ |
| `map()`    | Transform elements | New array          |
| `filter()` | Select elements    | New array          |
| `reduce()` | Accumulate values  | Accumulator result |

All three leave the original array unchanged if their callbacks do not modify it.

### **Q3. What is the output?**

```
const numbers = [10, 20, 30];

numbers.forEach(num => {
    console.log(num * 2);
});
```

Answer:

```
20
40
60
```

Explanation:

`forEach()` executes a callback for each array element.

It returns `undefined`, not a new array.

```
const result = numbers.forEach(num => num * 2);

console.log(result);
```

Output:

```
undefined
```

Use `map()` when you need a transformed array.

### **Q4. What is the difference between&#x20;**`find()`**&#x20;and&#x20;**`filter()`**?**

Answer:

`find()` returns the first matching element.

`filter()` returns all matching elements in a new array.

```
const employees = [
    { name: "Ravi", salary: 30000 },
    { name: "Priya", salary: 50000 },
    { name: "Arun", salary: 50000 }
];

const first = employees.find(emp => emp.salary === 50000);

const all = employees.filter(emp => emp.salary === 50000);

console.log(first);
console.log(all);
```

Output:

```
{ name: "Priya", salary: 50000 }

[
    { name: "Priya", salary: 50000 },
    { name: "Arun", salary: 50000 }
]
```

### **Q5. What is the difference between&#x20;**`some()`**&#x20;and&#x20;**`every()`**?**

Answer:

`some()` checks whether at least one element satisfies a condition.

`every()` checks whether all elements satisfy a condition.

```
const numbers = [2, 4, 6, 7];

console.log(numbers.some(num => num % 2 !== 0));
console.log(numbers.every(num => num % 2 === 0));
```

Output:

```
true
false
```

Both methods return Boolean values.

### **Q6. What is the difference between&#x20;**`slice()`**&#x20;and&#x20;**`splice()`**?**

Answer:

`slice()` extracts a portion of an array without modifying the original.

```
const numbers = [10, 20, 30, 40];

const result = numbers.slice(1, 3);

console.log(result);
console.log(numbers);
```

Output:

```
[20, 30]
[10, 20, 30, 40]
```

`splice()` adds, removes or replaces elements in the original array.

```
const numbers = [10, 20, 30, 40];

const removed = numbers.splice(1, 2);

console.log(removed);
console.log(numbers);
```

Output:

```
[20, 30]
[10, 40]
```

Remember:

- `slice(start, end)` excludes the ending index.
- `splice(start, deleteCount, ...items)` modifies the original array.

### **Q7. What is destructuring?**

Answer:

Destructuring extracts values from arrays or properties from objects into variables.

Array destructuring:

```
const employees = ["Ravi", "Priya", "Arun"];

const [first, second] = employees;

console.log(first);
console.log(second);
```

Output:

```
Ravi
Priya
```

Object destructuring:

```
const employee = {
    name: "Ravi",
    salary: 50000
};

const { name, salary } = employee;

console.log(name);
console.log(salary);
```

Output:

```
Ravi
50000
```

You can also rename variables:

```
const { name: employeeName } = employee;

console.log(employeeName);
```

You can assign default values:

```
const { department = "General" } = employee;

console.log(department);
```

Output:

```
General
```

### **Q8. What is the difference between shallow copy and deep copy?**

Answer:

A shallow copy copies the top-level properties. Nested objects remain shared references.

```
const employee = {
    name: "Ravi",
    address: {
        city: "Hyderabad"
    }
};

const copy = { ...employee };

copy.name = "Priya";
copy.address.city = "Chennai";

console.log(employee.name);
console.log(employee.address.city);
```

Output:

```
Ravi
Chennai
```

Explanation:

- `name` is a primitive value, so changing the copied property does not affect the original.
- `address` is an object. Both objects refer to the same nested object.

A deep copy creates independent copies of nested data.

```
const employee = {
    name: "Ravi",
    address: {
        city: "Hyderabad"
    }
};

const copy = structuredClone(employee);

copy.address.city = "Chennai";

console.log(employee.address.city);
console.log(copy.address.city);
```

Output:

```
Hyderabad
Chennai
```

`structuredClone()` supports many built-in data types, but it does not clone functions or every possible JavaScript value.

### **Q9. What is the difference between spread and&#x20;**`Object.assign()`**?**

Answer:

Both perform shallow copying of enumerable own properties.

Using spread:

```
const employee = {
    name: "Ravi",
    salary: 50000
};

const copy = { ...employee };
```

Using `Object.assign()`:

```
const copy = Object.assign({}, employee);
```

Both create a new top-level object.

Important: Both are shallow copies. Nested objects remain shared references.

`Object.assign()` also modifies its first argument, called the target.

### **Q10. What are optional chaining and nullish coalescing?**

Answer:

Optional chaining (`?.`) safely accesses nested properties.

```
const employee = {
    name: "Ravi"
};

console.log(employee.address?.city);
```

Output:

```
undefined
```

Without optional chaining, accessing `employee.address.city` would throw a `TypeError` because `address` is undefined.

Nullish coalescing (`??`) provides a fallback only when the left side is `null` or `undefined`.

```
const salary = null;

console.log(salary ?? 30000);
```

Output:

```
30000
```

Compare it with `||`:

```
console.log(0 || 100);
console.log(0 ?? 100);
```

Output:

```
100
0
```

`||` uses the fallback for any falsy value. `??` uses it only for `null` or `undefined`.

### **Q11. What are template literals?**

Answer:

Template literals use backticks and support string interpolation and multiline strings.

```
const name = "Ravi";
const salary = 50000;

const message = `Employee ${name} earns ₹${salary}`;

console.log(message);
```

Output:

```
Employee Ravi earns ₹50000
```

They are useful when building dynamic messages and HTML strings.

However, do not insert untrusted user input into HTML without proper sanitization.

### **Q12. What is the difference between&#x20;**`Object.keys()`**,&#x20;**`Object.values()`**&#x20;and&#x20;**`Object.entries()`**?**

Answer:

```
const employee = {
    name: "Ravi",
    salary: 50000,
    department: "Engineering"
};

console.log(Object.keys(employee));
console.log(Object.values(employee));
console.log(Object.entries(employee));
```

Output:

```
["name", "salary", "department"]

["Ravi", 50000, "Engineering"]

[
    ["name", "Ravi"],
    ["salary", 50000],
    ["department", "Engineering"]
]
```

Explanation:

- `Object.keys()` returns property names.
- `Object.values()` returns property values.
- `Object.entries()` returns key-value pairs.

These methods return arrays of enumerable own string-keyed properties. They do not include symbol-keyed properties.

### **Q13. What is the difference between&#x20;**`Object.freeze()`**&#x20;and&#x20;**`Object.seal()`**?**

Answer:

`Object.freeze()` prevents adding, removing or changing existing data properties.

`Object.seal()` prevents adding or removing properties, but existing writable properties can still change.

```
const employee = {
    name: "Ravi",
    salary: 50000
};

Object.seal(employee);

employee.salary = 60000;
employee.department = "IT";

console.log(employee.salary);
console.log(employee.department);
```

Output:

```
60000
undefined
```

Explanation:

- Changing `salary` works because it is still writable.
- Adding `department` fails because the object is sealed.

Both operations are shallow. Nested objects are not automatically frozen or sealed.

### **Q14. Coding problem: Find the total salary of employees earning more than ₹30,000.**

Answer:

```
const employees = [
    { name: "Ravi", salary: 25000 },
    { name: "Priya", salary: 50000 },
    { name: "Arun", salary: 40000 },
    { name: "Sneha", salary: 20000 }
];

const totalSalary = employees
    .filter(emp => emp.salary > 30000)
    .reduce((total, emp) => total + emp.salary, 0);

console.log(totalSalary);
```

Output:

```
90000
```

Explanation:

Step 1: `filter()` selects Priya and Arun.

Step 2: `reduce()` adds their salaries.

50000 + 40000 = 90000

Time complexity: O(n).

Auxiliary/output space: O(n) for the filtered array.

### **Q15. Coding problem: Find the employee with the highest salary.**

Answer:

```
const employees = [
    { name: "Ravi", salary: 25000 },
    { name: "Priya", salary: 50000 },
    { name: "Arun", salary: 40000 }
];

const highestPaid = employees.reduce((highest, current) => {
    return current.salary > highest.salary
        ? current
        : highest;
});

console.log(highestPaid);
```

Output:

```
{ name: "Priya", salary: 50000 }
```

Explanation:

- Start with the first employee.
- Compare each employee's salary with the current highest.
- Keep the employee with the higher salary.
- Return the final highest-paid employee.

Time complexity: O(n).

Auxiliary space: O(1).

This version assumes the array is non-empty.

## **Section 4: Key points to remember**

- `map()` transforms. `filter()` selects. `reduce()` accumulates.
- `find()` returns the first match. `filter()` returns all matches.
- `some()` checks at least one. `every()` checks all.
- `slice()` does not modify the original array. `splice()` does.
- Destructuring extracts values.
- Spread expands. Rest collects.
- Shallow copies share nested references.
- `structuredClone()` supports deep cloning of many data types.
- `?.` prevents errors when accessing through nullish values.
- `??` provides a fallback only for `null` or `undefined`.
- `Object.freeze()` and `Object.seal()` are shallow.

## **Section 5: Asynchronous JavaScript, Event Loop and Promises**

You need to understand how JavaScript handles operations that take time without blocking the main thread.

### **Q1. What is synchronous JavaScript?**

Answer:

Synchronous JavaScript executes statements one after another.

Each statement waits for the previous statement to finish.

```
console.log("First");

console.log("Second");

console.log("Third");
```

Output:

```
First
Second
Third
```

JavaScript follows the execution order.

### **Q2. What is asynchronous JavaScript?**

Answer:

Asynchronous JavaScript allows certain operations to start and finish later without blocking the remaining JavaScript execution.

Example:

```
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 2000);

console.log("Third");
```

Output:

```
First
Third
Second
```

Explanation:

1. Print `First`.
2. Schedule the timer callback.
3. Continue executing JavaScript.
4. Print `Third`.
5. After the timer becomes eligible and the event loop allows it to run, execute the callback.

The timer does not guarantee execution at exactly two seconds. It guarantees a minimum delay before the callback becomes eligible.

### **Q3. Explain the JavaScript event loop.**

Answer:

The event loop coordinates execution between the call stack and queued callbacks.

Important parts:

1. Call Stack: Executes JavaScript functions.
2. Browser or runtime APIs: Handle timers, network operations and other asynchronous work.
3. Microtask Queue: Holds Promise reaction callbacks and other microtasks.
4. Task Queue: Holds tasks such as timer callbacks and many event callbacks.
5. Event Loop: Coordinates when queued work runs.

Example:

```
console.log("Start");

setTimeout(() => {
    console.log("Timer");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

Output:

```
Start
End
Promise
Timer
```

Explanation:

- Synchronous code executes first.
- Promise callbacks run as microtasks.
- Timer callbacks run as tasks.
- After the current JavaScript execution finishes, the runtime processes microtasks before moving to the next task.

A zero-delay timer does not execute immediately.

### **Q4. What is a Promise?**

Answer:

A Promise represents the eventual result of an asynchronous operation.

It has three states:

- Pending: Operation is still in progress.
- Fulfilled: Operation completed successfully.
- Rejected: Operation failed.

Example:

```
const promise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Employee loaded");
    } else {
        reject("Failed to load employee");
    }
});

promise
    .then(result => console.log(result))
    .catch(error => console.log(error));
```

Output:

```
Employee loaded
```

Explanation:

- `resolve()` fulfills the Promise.
- `reject()` rejects the Promise.
- `.then()` handles fulfillment.
- `.catch()` handles rejection.

A settled Promise cannot change its state again.

### **Q5. What is Promise chaining?**

Answer:

Promise chaining connects multiple asynchronous operations.

```
Promise.resolve(10)
    .then(value => {
        console.log(value);

        return value * 2;
    })
    .then(value => {
        console.log(value);

        return value + 5;
    })
    .then(value => {
        console.log(value);
    });
```

Output:

```
10
20
25
```

Explanation:

Each `.then()` returns a new Promise.

The value returned from one callback becomes the fulfillment value for the next `.then()`.

If a callback returns another Promise, the chain waits for it to settle.

### **Q6. What happens when an error occurs in a Promise chain?**

Answer:

A thrown error rejects the Promise returned by that `.then()`.

```
Promise.resolve(10)
    .then(value => {
        console.log(value);

        throw new Error("Something went wrong");
    })
    .then(value => {
        console.log("This will not execute");
    })
    .catch(error => {
        console.log(error.message);
    });
```

Output:

```
10
Something went wrong
```

Explanation:

- The first callback executes.
- It throws an error.
- The chain becomes rejected.
- The next fulfillment callback is skipped.
- `.catch()` handles the rejection.

### **Q7. What is the difference between&#x20;**`async`**&#x20;and&#x20;**`await`**?**

Answer:

`async` declares an asynchronous function.

An async function always returns a Promise.

`await` pauses the execution of that async function until the awaited Promise settles. It does not block the entire JavaScript thread.

```
async function getEmployee() {
    return "Ravi";
}

getEmployee().then(result => {
    console.log(result);
});
```

Output:

```
Ravi
```

Even though the function returns a string, JavaScript wraps the result in a fulfilled Promise.

Using `await`:

```
function fetchEmployee() {
    return new Promise(resolve => {
        setTimeout(() => {
            resolve("Ravi");
        }, 1000);
    });
}

async function displayEmployee() {
    console.log("Loading");

    const employee = await fetchEmployee();

    console.log(employee);
}

displayEmployee();

console.log("Outside function");
```

Output:

```
Loading
Outside function
Ravi
```

Explanation:

1. `displayEmployee()` starts.
2. It prints `Loading`.
3. It reaches `await` and suspends its own execution.
4. The outer synchronous code prints `Outside function`.
5. The Promise fulfills.
6. The async function resumes and prints `Ravi`.

### **Q8. What is the difference between&#x20;**`Promise.all()`**,&#x20;**`Promise.race()`**&#x20;and&#x20;**`Promise.allSettled()`**?**

Answer:

`Promise.all()` waits for all Promises to fulfill.

If any Promise rejects, the returned Promise rejects as soon as that rejection is observed.

```
const p1 = Promise.resolve("Employee");
const p2 = Promise.resolve("Salary");
const p3 = Promise.resolve("Department");

Promise.all([p1, p2, p3]).then(result => {
    console.log(result);
});
```

Output:

```
["Employee", "Salary", "Department"]
```

`Promise.race()` settles with the result of the first Promise to settle, whether fulfilled or rejected.

```
const p1 = new Promise(resolve => {
    setTimeout(() => resolve("First"), 1000);
});

const p2 = new Promise(resolve => {
    setTimeout(() => resolve("Second"), 500);
});

Promise.race([p1, p2]).then(console.log);
```

Output:

```
Second
```

`Promise.allSettled()` waits until every Promise settles, regardless of success or failure.

```
const p1 = Promise.resolve("Success");

const p2 = Promise.reject("Failure");

Promise.allSettled([p1, p2]).then(console.log);
```

Result:

```
[
    { status: "fulfilled", value: "Success" },
    { status: "rejected", reason: "Failure" }
]
```

Comparison:

| Method                 | Behavior                        |
| ---------------------- | ------------------------------- |
| `Promise.all()`        | Rejects if any input rejects    |
| `Promise.race()`       | First settled input wins        |
| `Promise.allSettled()` | Waits for every input to settle |
| `Promise.any()`        | First fulfilled input wins      |

### **Q9. What is&#x20;**`Promise.any()`**?**

Answer:

`Promise.any()` fulfills when the first input Promise fulfills.

It ignores earlier rejections if another Promise fulfills.

```
const p1 = Promise.reject("Server 1 failed");

const p2 = new Promise(resolve => {
    setTimeout(() => resolve("Server 2 success"), 500);
});

const p3 = new Promise(resolve => {
    setTimeout(() => resolve("Server 3 success"), 1000);
});

Promise.any([p1, p2, p3])
    .then(console.log);
```

Output:

```
Server 2 success
```

If every input rejects, `Promise.any()` rejects with an `AggregateError` containing the rejection reasons.

### **Q10. What is the output?**

```
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```

Answer:

```
A
D
C
B
```

Explanation:

- `A` and `D` execute synchronously.
- `C` is a Promise microtask.
- `B` is a timer task.
- Microtasks are processed before the next task.

### **Q11. What is the output?**

```
async function test() {
    console.log("One");

    await Promise.resolve();

    console.log("Two");
}

console.log("Start");

test();

console.log("End");
```

Answer:

```
Start
One
End
Two
```

Explanation:

The async function executes synchronously until it reaches `await`.

After the awaited Promise fulfills, the remaining function execution resumes through a microtask.

### **Q12. How do you handle errors using&#x20;**`async`**/**`await`**?**

Answer:

Use `try...catch`.

```
function fetchEmployee() {
    return Promise.reject(
        new Error("Employee not found")
    );
}

async function displayEmployee() {
    try {
        const employee = await fetchEmployee();

        console.log(employee);
    } catch (error) {
        console.log("Error:", error.message);
    } finally {
        console.log("Request completed");
    }
}

displayEmployee();
```

Output:

```
Error: Employee not found
Request completed
```

Explanation:

- `try` contains the awaited operation.
- `catch` handles rejection.
- `finally` executes whether the operation succeeds or fails.

### **Q13. What is the difference between sequential and parallel API calls?**

Answer:

Sequential execution waits for each operation before starting the next.

```
async function loadData() {
    const employee = await fetchEmployee();
    const department = await fetchDepartment();

    return { employee, department };
}
```

If each operation takes one second, the total is roughly two seconds, excluding overhead.

Parallel execution starts both operations before waiting.

```
async function loadData() {
    const [employee, department] = await Promise.all([
        fetchEmployee(),
        fetchDepartment()
    ]);

    return { employee, department };
}
```

If both take one second, the total is roughly one second.

Use parallel execution when the operations are independent.

Do not use it when the second operation depends on the first result.

### **Q14. What is&#x20;**`fetch()`**?**

Answer:

`fetch()` is a browser API for making network requests. It returns a Promise.

Example:

```
async function getUsers() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error(`HTTP error: ${response.status}`);
        }

        const users = await response.json();

        console.log(users);
    } catch (error) {
        console.log(error.message);
    }
}

getUsers();
```

Important interview point:

`fetch()` normally does not reject just because the server returns HTTP 404 or 500.

You need to check `response.ok`.

Also, `response.json()` is asynchronous and returns a Promise.

### **Q15. How do you cancel a Fetch request?**

Answer:

Use `AbortController`.

```
const controller = new AbortController();

async function getUsers() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users",
            {
                signal: controller.signal
            }
        );

        const users = await response.json();

        console.log(users);
    } catch (error) {
        if (error.name === "AbortError") {
            console.log("Request cancelled");
        } else {
            console.log("Request failed:", error.message);
        }
    }
}

getUsers();

controller.abort();
```

Explanation:

- Create an `AbortController`.
- Pass its signal to `fetch()`.
- Call `abort()` to cancel the request.
- The Fetch Promise rejects with an `AbortError`.

This is useful when a user changes a search query before an earlier request finishes.

### **Q16. Coding problem: Execute three independent API calls in parallel.**

Requirement:

Fetch employee details, department details and salary details. Display all results only after all three succeed.

Answer:

```
async function loadEmployeeDashboard() {
    try {
        const [
            employee,
            department,
            salary
        ] = await Promise.all([
            fetchEmployee(),
            fetchDepartment(),
            fetchSalary()
        ]);

        console.log({
            employee,
            department,
            salary
        });

    } catch (error) {
        console.log("Dashboard loading failed:", error);
    }
}
```

Explanation:

- All three requests start independently.
- `Promise.all()` waits for all three to fulfill.
- Results preserve the input order.
- If one rejects, the returned Promise rejects.
- The other operations are not automatically cancelled.

Time complexity is best understood as the duration of the slowest independent operation, rather than the sum of all three durations.

## **Section 5: Key points to remember**

- Synchronous code runs in execution order.
- Asynchronous operations allow other work to continue.
- Promise callbacks run as microtasks.
- Timer callbacks run as tasks.
- `async` functions always return Promises.
- `await` suspends the current async function, not the entire JavaScript thread.
- `Promise.all()` fails fast on rejection but does not cancel other operations.
- `Promise.race()` returns the first settled result.
- `Promise.any()` returns the first fulfilled result.
- `Promise.allSettled()` waits for every result.
- `fetch()` requires an explicit `response.ok` check.
- `AbortController` supports request cancellation.

## **Section 6: Complexity Analysis**

Complexity analysis measures how an algorithm's resource requirements grow as its input grows.

### **Q1. What is time complexity?**

Answer:

Time complexity describes how the number of operations grows with input size.

It does not measure the exact execution time in seconds.

Example:

```
function printNumbers(arr) {
    for (let i = 0; i < arr.length; i++) {
        console.log(arr[i]);
    }
}
```

If the array contains:

- 5 elements, the loop runs 5 times.
- 100 elements, the loop runs 100 times.
- 1,000 elements, the loop runs 1,000 times.

Time complexity: O(n).

Here, `n` represents the number of elements.

### **Q2. Explain common time complexities.**

Answer:

| Complexity | Meaning      | Example                          |
| ---------- | ------------ | -------------------------------- |
| O(1)       | Constant     | Array index access               |
| O(log n)   | Logarithmic  | Binary search                    |
| O(√n)      | Square root  | Trial division up to square root |
| O(n)       | Linear       | Single loop                      |
| O(n log n) | Linearithmic | Merge Sort                       |
| O(n²)      | Quadratic    | Two nested loops                 |
| O(n³)      | Cubic        | Three nested loops               |
| O(2ⁿ)      | Exponential  | Generating all subsets           |
| O(n!)      | Factorial    | Generating all permutations      |

The growth rate matters more than the exact number of operations for large inputs.

### **Q3. Find the time complexity.**

```
function example(n) {
    for (let i = 0; i < n; i++) {
        console.log(i);
    }

    for (let j = 0; j < n; j++) {
        console.log(j);
    }
}
```

Answer: O(n).

Explanation:

The first loop runs `n` times.

The second loop also runs `n` times.

Total operations:

n+n = 2n 

We ignore constant factors in Big O.

Therefore:

O(2n)=O(n)

### **Q4. Find the time complexity.**

```
function example(n) {
    for (let i = 0; i < n; i++) {
        for (let j = 0; j < n; j++) {
            console.log(i, j);
        }
    }
}
```

Answer: O(n²).

Explanation:

- Outer loop runs `n` times.
- Inner loop runs `n` times for every outer iteration.

Total operations:

n * n = n^2

### **Q5. Find the time complexity.**

```
function example(n) {
    for (let i = 1; i < n; i *= 2) {
        console.log(i);
    }
}
```

Answer: O(log n).

Explanation:

The values of `i` are:

```
1, 2, 4, 8, 16, 32, ...
```

The loop doubles `i` each time.

After `k` iterations:

2^k ~= n

Therefore:

k  ~= log_2 n

Time complexity: O(log n).

### **Q6. Find the time complexity.**

```
function example(n) {
    for (let i = 0; i < n; i++) {
        for (let j = 1; j < n; j *= 2) {
            console.log(i, j);
        }
    }
}
```

Answer: O(n log n).

Explanation:

- Outer loop: O(n).
- Inner loop: O(log n).

Multiply:

O(n) * O(log n)

Result:

O(n log n)

### **Q7. What is space complexity?**

Answer:

Space complexity describes how memory requirements grow with input size.

It is useful to distinguish:

- Input space: Memory occupied by the input.
- Auxiliary space: Extra memory used by the algorithm.
- Total space: Input memory plus extra memory.

Example:

```
function sum(arr) {
    let total = 0;

    for (let num of arr) {
        total += num;
    }

    return total;
}
```

If the array contains `n` elements:

- Input space: O(n).
- Auxiliary space: O(1).
- Total space, including input: O(n).

In many coding interviews, when someone asks for the space complexity of an algorithm, they expect auxiliary space unless stated otherwise.

### **Q8. Find the space complexity.**

```
function createArray(n) {
    const result = [];

    for (let i = 0; i < n; i++) {
        result.push(i);
    }

    return result;
}
```

Answer: O(n) auxiliary/output space.

Explanation:

The function creates a new array containing `n` elements.

The memory requirement grows linearly with `n`.

### **Q9. What is the difference between O, Ω and Θ?**

Answer:

These are mathematical asymptotic bounds.

Big O, written O, gives an asymptotic upper bound.

Omega, written Ω, gives an asymptotic lower bound.

Theta, written Θ, gives a tight asymptotic bound.

For example:

f(n)=5n^2+3n+10

Its tight bound is:

Theta(n^2)

It is also true that:

O(n^3)

is an upper bound, but it is not tight.

Similarly, Ω(n) is a valid lower bound, but it is not tight.

Important: O, Ω and Θ do not automatically mean worst case, best case and average case. They describe mathematical bounds on a function.

### **Q10. What are best-case, average-case and worst-case complexities?**

Answer:

These describe how an algorithm behaves for different input cases.

Consider linear search:

```
function search(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            return i;
        }
    }

    return -1;
}
```

Best case:

Target is at the first position.

Theta(1)

Worst case:

Target is at the last position or absent.

Theta(n)

Average case:

Assuming the target is equally likely to appear at any position and is present:

Theta(n)

You can describe each case using O, Ω or Θ bounds.

### **Q11. What is amortized analysis?**

Answer:

Amortized analysis calculates the average cost per operation across a sequence of operations, even when individual operations have different costs.

Example:

```
const arr = [];

for (let i = 0; i < n; i++) {
    arr.push(i);
}
```

A dynamic array sometimes needs to allocate a larger backing store and copy existing elements.

- Most `push()` operations take O(1).
- An occasional resize takes O(n).
- Across many pushes, the amortized cost per push is O(1).

Therefore, inserting `n` elements using repeated `push()` operations takes O(n) total time under the usual dynamic-array model.

### **Q12. What is the time complexity of common JavaScript array methods?**

Answer:

| Operation    | Typical complexity   |
| ------------ | -------------------- |
| `arr[i]`     | O(1)                 |
| `push()`     | O(1) amortized       |
| `pop()`      | O(1)                 |
| `shift()`    | O(n)                 |
| `unshift()`  | O(n)                 |
| `includes()` | O(n)                 |
| `indexOf()`  | O(n)                 |
| `slice()`    | O(k)                 |
| `map()`      | O(n)                 |
| `filter()`   | O(n)                 |
| `reduce()`   | O(n)                 |
| `sort()`     | Typically O(n log n) |

Here:

- `n` is the array length.
- `k` is the number of elements copied by `slice()`.

These are typical complexity expectations, not guarantees about every engine implementation.

### **Q13. What is the time complexity of common JavaScript object and Map operations?**

Answer:

| Operation              | Typical expected complexity |
| ---------------------- | --------------------------- |
| Object property access | O(1)                        |
| Object property update | O(1)                        |
| `Object.keys()`        | O(n)                        |
| `Object.values()`      | O(n)                        |
| `Object.entries()`     | O(n)                        |
| `Map.get()`            | Average sublinear           |
| `Map.set()`            | Average sublinear           |
| `Map.has()`            | Average sublinear           |
| `Set.has()`            | Average sublinear           |

The JavaScript specification requires Map and Set access to have average sublinear performance. It does not guarantee strict O(1) for every implementation.

### **Q14. What is the time complexity of binary search?**

Answer:

Binary search repeatedly halves the search space.

It requires a sorted array.

```
function binarySearch(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left <= right) {
        const mid = Math.floor((left + right) / 2);

        if (arr[mid] === target) {
            return mid;
        }

        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;
}
```

Complexities:

- Best case: Θ(1).
- Average case: Θ(log n).
- Worst case: Θ(log n).
- Auxiliary space: O(1).

### **Q15. What is the difference between recursive and iterative space complexity?**

Answer:

Consider recursive factorial:

```
function factorial(n) {
    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

For `factorial(5)`, the call stack contains nested function calls until the base case is reached.

The maximum number of active calls grows with `n`.

- Time complexity: O(n).
- Auxiliary stack space: O(n).

Iterative factorial:

```
function factorial(n) {
    let result = 1;

    for (let i = 2; i <= n; i++) {
        result *= i;
    }

    return result;
}
```

- Time complexity: O(n).
- Auxiliary space: O(1).

Both calculate the same result, but the iterative implementation avoids the growing recursive call stack.

### **Q16. Coding problem: Find duplicates in an array.**

Answer 1: Nested loops.

```
function hasDuplicates(arr) {
    for (let i = 0; i < arr.length; i++) {
        for (let j = i + 1; j < arr.length; j++) {
            if (arr[i] === arr[j]) {
                return true;
            }
        }
    }

    return false;
}
```

Complexity:

- Worst-case time: O(n²).
- Auxiliary space: O(1).

Answer 2: Using Set.

```
function hasDuplicates(arr) {
    const seen = new Set();

    for (let num of arr) {
        if (seen.has(num)) {
            return true;
        }

        seen.add(num);
    }

    return false;
}
```

Complexity:

- Expected time: O(n).
- Auxiliary space: O(n).

The Set solution uses extra memory to reduce the expected running time.

### **Q17. Coding problem: Find the second-largest distinct number.**

Answer:

```
function secondLargest(arr) {
    let largest = -Infinity;
    let second = -Infinity;

    for (let num of arr) {
        if (num > largest) {
            second = largest;
            largest = num;
        } else if (num > second && num < largest) {
            second = num;
        }
    }

    return second === -Infinity ? null : second;
}

console.log(secondLargest([10, 30, 20, 30, 15]));
```

Output:

```
20
```

Explanation:

- `largest` stores the highest number.
- `second` stores the highest distinct number below it.
- When a new largest appears, the previous largest becomes second.
- Duplicate largest values do not become the second-largest distinct number.

Complexity:

- Time: O(n).
- Auxiliary space: O(1).

## **Section 6: Key points to remember**

- Time complexity measures growth in operations.
- Space complexity measures growth in memory.
- Auxiliary space excludes the input.
- Sequential loops add. Nested loops multiply.
- Doubling or halving often produces logarithmic complexity.
- O is an upper bound, Ω is a lower bound, and Θ is a tight bound.
- Best, average and worst describe input cases.
- Amortized O(1) does not mean every individual operation takes O(1).
- Binary search requires sorted data.
- Recursive calls use call-stack memory.

## **Section 7: Modules, Error Handling, Iterators and Generators**

### **Q1. What are JavaScript modules?**

Answer:

Modules allow you to organize JavaScript code into separate files.

Each module can export functionality and import functionality from another module.

Example:

`math.js`

```
export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}
```

`app.js`

```
import { add, subtract } from "./math.js";

console.log(add(10, 5));
console.log(subtract(10, 5));
```

Output:

```
15
5
```

Benefits:

- Organizes large applications.
- Makes code reusable.
- Reduces global variable pollution.
- Separates application responsibilities.

### **Q2. What is the difference between named exports and default exports?**

Answer:

Named exports:

```
// employee.js

export const name = "Ravi";

export function getSalary() {
    return 50000;
}
```

Import:

```
import { name, getSalary } from "./employee.js";
```

You use the exported names when importing.

Default export:

```
// employee.js

export default function getEmployee() {
    return "Ravi";
}
```

Import:

```
import getEmployee from "./employee.js";
```

A default export can be imported using a different local name.

Important differences:

| Named export                             | Default export                |
| ---------------------------------------- | ----------------------------- |
| Multiple per module                      | One default export per module |
| Imported using braces                    | Imported without braces       |
| Import name normally matches export name | Local import name is flexible |

### **Q3. What is dynamic import?**

Answer:

Dynamic import loads a module when needed.

```
async function loadModule() {
    const module = await import("./employee.js");

    console.log(module.getEmployee());
}
```

Unlike static imports, dynamic imports return a Promise.

Use cases:

- Lazy loading.
- Loading features only when required.
- Reducing initial application loading work.

### **Q4. What are JavaScript errors?**

Answer:

An error is an unexpected condition that interrupts normal program execution.

Common error types:

| Error          | Meaning                                   |
| -------------- | ----------------------------------------- |
| SyntaxError    | Invalid syntax                            |
| ReferenceError | Invalid or unavailable variable reference |
| TypeError      | Invalid operation for a value's type      |
| RangeError     | Value outside an allowed range            |
| URIError       | Incorrect URI handling                    |

Examples:

```
console.log(userName);
```

If `userName` has not been declared, this causes a `ReferenceError`.

```
const employee = null;

console.log(employee.name);
```

This causes a `TypeError`.

### **Q5. How does&#x20;**`try...catch...finally`**&#x20;work?**

Answer:

`try` contains code that might throw an error.

`catch` handles the error.

`finally` executes whether an error occurs or not.

```
try {
    let result = 10 / 0;

    console.log(result);

    throw new Error("Invalid calculation");

} catch (error) {
    console.log(error.message);

} finally {
    console.log("Execution completed");
}
```

Output:

```
Infinity
Invalid calculation
Execution completed
```

Important:

JavaScript does not throw an error for ordinary division by zero. It produces `Infinity`.

### **Q6. How do you create a custom error?**

Answer:

Create a class that extends the built-in `Error` class.

```
class InvalidSalaryError extends Error {
    constructor(message) {
        super(message);
        this.name = "InvalidSalaryError";
    }
}

function updateSalary(salary) {
    if (salary <= 0) {
        throw new InvalidSalaryError(
            "Salary must be greater than zero"
        );
    }

    return salary;
}

try {
    updateSalary(-5000);
} catch (error) {
    console.log(error.name);
    console.log(error.message);
}
```

Output:

```
InvalidSalaryError
Salary must be greater than zero
```

Custom errors help distinguish different application failures.

### **Q7. Does&#x20;**`try...catch`**&#x20;handle errors inside asynchronous callbacks?**

Answer:

Not when the callback executes later.

Example:

```
try {
    setTimeout(() => {
        throw new Error("Timer error");
    }, 1000);
} catch (error) {
    console.log("Caught:", error.message);
}
```

The outer `catch` does not catch this error.

Explanation:

The timer callback executes after the synchronous `try...catch` has finished.

Handle it inside the callback:

```
setTimeout(() => {
    try {
        throw new Error("Timer error");
    } catch (error) {
        console.log("Caught:", error.message);
    }
}, 1000);
```

For Promise-based operations, use `.catch()` or `try...catch` with `await`.

### **Q8. What is an iterable?**

Answer:

An iterable is an object that provides an iterator through `Symbol.iterator`.

Common built-in iterables include:

- Arrays.
- Strings.
- Maps.
- Sets.

Example:

```
const numbers = [10, 20, 30];

for (const num of numbers) {
    console.log(num);
}
```

Output:

```
10
20
30
```

A plain object is not iterable by default.

```
const employee = {
    name: "Ravi",
    salary: 50000
};

// for (const value of employee) {}
```

This throws a `TypeError`.

You can use `Object.entries(employee)` to iterate over its properties.

### **Q9. What is an iterator?**

Answer:

An iterator is an object that follows the iterator protocol.

It has a `next()` method.

Each call returns an object containing:

- `value`: The current value.
- `done`: Whether iteration has finished.

Example:

```
const numbers = [10, 20, 30];

const iterator = numbers[Symbol.iterator]();

console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
```

Output:

```
{ value: 10, done: false }
{ value: 20, done: false }
{ value: 30, done: false }
{ value: undefined, done: true }
```

### **Q10. What is a generator function?**

Answer:

A generator is a special function that can pause and resume execution.

It uses `function*` and `yield`.

```
function* generateNumbers() {
    yield 10;
    yield 20;
    yield 30;
}

const generator = generateNumbers();

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
```

Output:

```
{ value: 10, done: false }
{ value: 20, done: false }
{ value: 30, done: false }
{ value: undefined, done: true }
```

Important:

Calling a generator function does not execute its body immediately.

Execution starts when you call `next()`.

### **Q11. What is the difference between an iterator and a generator?**

Answer:

An iterator is any object that follows the iterator protocol.

A generator is a convenient way to create an iterator.

Manual iterator:

```
const iterator = {
    current: 1,

    next() {
        if (this.current <= 3) {
            return {
                value: this.current++,
                done: false
            };
        }

        return {
            value: undefined,
            done: true
        };
    }
};
```

Generator:

```
function* generate() {
    yield 1;
    yield 2;
    yield 3;
}
```

Generators reduce the amount of code needed to build iterators.

### **Q12. What is lazy evaluation?**

Answer:

Lazy evaluation means calculating values only when they are requested.

Generators support lazy evaluation.

```
function* generateNumbers() {
    console.log("Generating 1");
    yield 1;

    console.log("Generating 2");
    yield 2;

    console.log("Generating 3");
    yield 3;
}

const generator = generateNumbers();

console.log(generator.next());
console.log(generator.next());
```

Output:

```
Generating 1
{ value: 1, done: false }
Generating 2
{ value: 2, done: false }
```

The third value is not generated because the third `next()` call never happens.

This is useful when working with large or potentially infinite sequences.

### **Q13. Coding problem: Create an employee ID generator.**

Requirement:

Generate IDs sequentially, starting from 1001.

Answer:

```
function* employeeIdGenerator() {
    let id = 1001;

    while (true) {
        yield id++;
    }
}

const generateId = employeeIdGenerator();

console.log(generateId.next().value);
console.log(generateId.next().value);
console.log(generateId.next().value);
```

Output:

```
1001
1002
1003
```

Explanation:

- The generator starts at 1001.
- `yield` returns the current ID.
- The next call resumes execution.
- `id++` increments the ID.

### **Q14. Coding problem: Create a generator for even numbers.**

Answer:

```
function* evenNumbers(limit) {
    for (let i = 2; i <= limit; i += 2) {
        yield i;
    }
}

for (const num of evenNumbers(10)) {
    console.log(num);
}
```

Output:

```
2
4
6
8
10
```

Explanation:

The generator produces one even number at a time.

It does not need to create an entire array first.

## **Section 7: Key points to remember**

- Modules organize code into reusable files.
- Named exports use braces when imported.
- Default exports do not require braces.
- Dynamic imports return Promises.
- `try...catch` handles synchronous errors.
- Handle asynchronous errors inside callbacks or Promise chains.
- Custom errors extend `Error`.
- Iterables provide `Symbol.iterator`.
- Iterators provide `next()`.
- Generators use `function*` and `yield`.
- Generators execute lazily and pause between values.

### **Section 8: Map, Set, Symbols and Property Descriptors**

### **1. What is the difference between a Map and an Object?**

Answer:

Both store key-value pairs, but they differ in how they handle keys and iteration.

```
const employee = {
  name: "Ravi",
  age: 28
};

const employeeMap = new Map();

employeeMap.set("name", "Ravi");
employeeMap.set("age", 28);
employeeMap.set(101, "Employee ID");
```

Key differences:

- Object keys are strings or Symbols.
- Map keys can be any value, including objects, arrays, and functions.
- Map preserves insertion order.
- Map provides a `size` property.
- Map is designed for frequent additions and deletions.
- Objects support prototypes and property-based access.

Use an Object for structured records. Use a Map when you need flexible keys and frequent key-value operations.

### **2. What is the output?**

```
const map = new Map();

map.set("name", "Ravi");
map.set(10, "Ten");
map.set(true, "Active");

console.log(map.size);
console.log(map.get(10));
console.log(map.has("age"));
```

Answer:

```
3
Ten
false
```

Explanation:

- Three distinct keys were inserted.
- `get(10)` retrieves the value associated with numeric key `10`.
- `has("age")` checks whether the key exists. It does not.

Remember that `10` and `"10"` are different Map keys.

### **3. How does Map compare object keys?**

Answer:

Map compares object keys by reference, not by their contents.

```
const map = new Map();

const first = { id: 1 };
const second = { id: 1 };

map.set(first, "Employee A");

console.log(map.get(first));
console.log(map.get(second));
```

Output:

```
Employee A
undefined
```

Although both objects contain the same property, they are different objects in memory.

```
console.log(first === second); // false
```

If you use the exact same object reference as the key, Map finds it.

### **4. What is SameValueZero?**

Answer:

SameValueZero is the equality algorithm used by Map and Set for comparing keys and values.

Important results:

```
const map = new Map();

map.set(NaN, "First");
map.set(NaN, "Second");

console.log(map.size); // 1
console.log(map.get(NaN)); // Second

console.log(+0 === -0); // true
```

- `NaN` is treated as equal to another `NaN`.
- `+0` and `-0` are treated as equal.
- Objects are compared by reference.

The second `set(NaN, ...)` updates the existing entry.

### **5. What is the difference between Set and Array?**

Answer:

A Set stores unique values. An Array allows duplicates.

```
const numbers = [10, 20, 10, 30, 20];

const uniqueNumbers = new Set(numbers);

console.log([...uniqueNumbers]);
```

Output:

```
[10, 20, 30]
```

Set preserves insertion order and provides methods such as:

- `add()`
- `delete()`
- `has()`
- `clear()`
- `size`

Use Set when uniqueness and membership checks matter.

### **6. What is the difference between WeakMap and Map?**

Answer:

A WeakMap stores key-value pairs where keys must be objects or non-registered Symbols.

```
const employee = { id: 101 };

const metadata = new WeakMap();

metadata.set(employee, {
  department: "Engineering"
});

console.log(metadata.get(employee));
```

Key differences:

| Map                             | WeakMap                                           |
| ------------------------------- | ------------------------------------------------- |
| Accepts any value as a key      | Accepts objects or non-registered Symbols as keys |
| Iterable                        | Not iterable                                      |
| Has `size`                      | No `size`                                         |
| Holds strong references to keys | Holds weak references to keys                     |

A weak key reference does not keep an otherwise unreachable key alive.

If the employee object becomes unreachable elsewhere, its WeakMap entry becomes eligible for garbage collection.

### **7. Can you loop through a WeakMap?**

Answer:

No.

```
const weakMap = new WeakMap();

const employee = { id: 101 };

weakMap.set(employee, "Ravi");

console.log(weakMap.size);
```

Output:

```
undefined
```

WeakMap does not support:

- `size`
- `keys()`
- `values()`
- `entries()`
- `forEach()`
- `for...of`

Why?

Because garbage collection can remove entries when their keys become unreachable. Making the collection enumerable would expose unpredictable changes in its contents.

WeakSet has similar restrictions.

### **8. What is a Symbol? Are two Symbols with the same description equal?**

Answer:

A Symbol is a primitive value used to create unique identifiers.

```
const first = Symbol("employee");
const second = Symbol("employee");

console.log(first === second);
```

Output:

```
false
```

The description is only a label. It does not determine equality.

A common use is avoiding property-name collisions.

```
const employeeId = Symbol("id");

const employee = {
  name: "Ravi",
  [employeeId]: 101
};

console.log(employee[employeeId]); // 101
```

### **9. What is the difference between Symbol() and Symbol.for()?**

Answer:

`Symbol()` creates a new unique Symbol every time.

`Symbol.for()` checks a global Symbol registry. It returns an existing registered Symbol when the same key is used.

```
const first = Symbol("id");
const second = Symbol("id");

console.log(first === second); // false

const third = Symbol.for("id");
const fourth = Symbol.for("id");

console.log(third === fourth); // true
```

You can retrieve the registry key using:

```
console.log(Symbol.keyFor(third)); // id
console.log(Symbol.keyFor(first)); // undefined
```

`Symbol.keyFor()` works for registered Symbols, not ordinary Symbols.

### **10. Do Symbol properties appear in Object.keys()?**

Answer:

No. Ordinary Symbol-keyed properties are skipped by `Object.keys()`, `Object.values()`, `Object.entries()` and `for...in`.

```
const id = Symbol("id");

const employee = {
  name: "Ravi",
  [id]: 101
};

console.log(Object.keys(employee));
console.log(Object.getOwnPropertySymbols(employee));
console.log(Reflect.ownKeys(employee));
```

Output:

```
["name"]
[Symbol(id)]
["name", Symbol(id)]
```

Important:

Symbol properties are not automatically private. Code with access to the Symbol reference can read them.

### **11. What are property descriptors?**

Answer:

Property descriptors control how an object's properties behave.

The four main data-property attributes are:

- `value`: The property's stored value.
- `writable`: Whether its value can be changed.
- `enumerable`: Whether it appears in ordinary enumeration.
- `configurable`: Whether it can be deleted or reconfigured.

Example:

```
const employee = {};

Object.defineProperty(employee, "name", {
  value: "Ravi",
  writable: false,
  enumerable: true,
  configurable: false
});

employee.name = "Arun";

console.log(employee.name);
console.log(Object.keys(employee));
```

Output in non-strict code:

```
Ravi
["name"]
```

The value remains unchanged because `writable` is false.

In strict mode, attempting this assignment throws a TypeError.

### **12. What is the difference between object literal properties and Object.defineProperty() defaults?**

Answer:

Object literal properties normally have all three flags set to `true`.

```
const employee = {
  name: "Ravi"
};
```

But when you use `Object.defineProperty()` and omit the flags, they default to `false`.

```
const employee = {};

Object.defineProperty(employee, "name", {
  value: "Ravi"
});

console.log(Object.keys(employee));
```

Output:

```
[]
```

The property exists, but it is non-enumerable.

You can still access it:

```
console.log(employee.name); // Ravi
```

### **13. What are getters and setters?**

Answer:

Getters read a computed property. Setters control how a property is updated.

```
const employee = {
  firstName: "Ravi",
  lastName: "Kumar",

  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },

  set fullName(value) {
    const parts = value.split(" ");
    this.firstName = parts[0];
    this.lastName = parts[1];
  }
};

console.log(employee.fullName);

employee.fullName = "Arun Sharma";

console.log(employee.firstName);
```

Output:

```
Ravi Kumar
Arun
```

Notice:

- Access `fullName` like a property, without parentheses.
- Assigning to `fullName` invokes the setter.
- A getter and setter can validate or transform data.

### **14. Explain preventExtensions(), seal() and freeze().**

Answer:

These methods restrict changes to an object.

```
const employee = {
  name: "Ravi",
  age: 28
};

Object.freeze(employee);

employee.age = 30;
employee.department = "IT";

console.log(employee);
```

Output:

```
{
  name: "Ravi",
  age: 28
}
```

Comparison:

| Method                | Add properties | Delete properties    | Change existing values |
| --------------------- | -------------- | -------------------- | ---------------------- |
| `preventExtensions()` | No             | Yes, if configurable | Yes, if writable       |
| `seal()`              | No             | No                   | Yes, if writable       |
| `freeze()`            | No             | No                   | No                     |

These methods apply to the object itself, not automatically to nested objects.

### **15. Is Object.freeze() deep or shallow?**

Answer:

`Object.freeze()` is shallow. It freezes the outer object, not nested objects.

```
const employee = {
  name: "Ravi",
  address: {
    city: "Hyderabad"
  }
};

Object.freeze(employee);

employee.name = "Arun";
employee.address.city = "Chennai";

console.log(employee.name);
console.log(employee.address.city);
```

Output:

```
Ravi
Chennai
```

Explanation:

- Changing `name` fails because it belongs to the frozen outer object.
- Changing `address.city` succeeds because the nested address object was not frozen.

To freeze nested objects, you need a recursive deep-freeze approach, with care for circular references.

### **Section 9: Memory Management and Browser Storage**

### **1. Where are JavaScript variables and objects stored?**

Answer:

JavaScript engines manage memory using areas commonly described as the stack and heap.

- Stack: Often stores execution contexts, function call information and local primitive values.
- Heap: Stores dynamically allocated objects, arrays and functions.

Example:

```
function createEmployee() {
  const age = 28;
  const employee = {
    name: "Ravi"
  };

  return employee;
}

const result = createEmployee();
```

When the function finishes:

- Its execution context is removed from the call stack.
- The returned object remains accessible through `result`.
- The object stays alive because a reachable reference points to it.

This is a conceptual model. Actual memory placement depends on the JavaScript engine and its optimizations.

### **2. What happens when two variables reference the same object?**

Answer:

Both variables refer to the same object.

```
const first = {
  name: "Ravi"
};

const second = first;

second.name = "Arun";

console.log(first.name);
```

Output:

```
Arun
```

Explanation:

`second = first` does not create a new object. It copies the reference.

Both variables point to the same object. A change through either reference is visible through the other.

### **3. Does assigning null immediately delete an object from memory?**

Answer:

No.

```
let employee = {
  name: "Ravi"
};

employee = null;
```

The variable no longer references the object.

If no other reachable references point to it, the object becomes eligible for garbage collection.

Garbage collection does not necessarily happen immediately. The JavaScript engine decides when to reclaim the memory.

### **4. How does garbage collection work?**

Answer:

JavaScript engines automatically reclaim memory occupied by objects that are no longer reachable.

A common approach is Mark-and-Sweep.

The process:

1. Start from roots such as global references and active execution contexts.
2. Mark objects reachable from those roots.
3. Identify objects that were not marked.
4. Reclaim their memory.

Example:

```
let employee = {
  name: "Ravi"
};

let manager = employee;

employee = null;

console.log(manager.name);
```

Output:

```
Ravi
```

The object remains reachable through `manager`.

Setting `employee` to null does not make the object eligible for collection while `manager` still references it.

### **5. Do circular references cause memory leaks?**

Answer:

Not by themselves in modern reachability-based garbage collectors.

```
let first = {};
let second = {};

first.other = second;
second.other = first;

first = null;
second = null;
```

The two objects reference each other.

But if neither object is reachable from any root, the garbage collector can reclaim both.

A circular reference is not automatically a memory leak.

### **6. Identify the memory leak in this example.**

```
const employees = [];

function addEmployee(name) {
  employees.push({
    name: name
  });
}

addEmployee("Ravi");
addEmployee("Arun");
addEmployee("Priya");
```

Answer:

The global `employees` array keeps growing.

Each object remains reachable through the array. The garbage collector cannot reclaim those objects while the references remain.

A practical fix is to remove records when they are no longer needed.

```
employees.length = 0;
```

This clears the array's contents.

Other common causes of memory leaks:

- Unremoved event listeners.
- Uncleaned intervals and timeouts.
- Growing global collections.
- Closures retaining large objects unnecessarily.
- Detached DOM elements still referenced by JavaScript.

### **7. How do you prevent event listener and timer memory leaks?**

Answer:

Remove event listeners and clear timers when they are no longer needed.

```
function handleClick() {
  console.log("Button clicked");
}

button.addEventListener("click", handleClick);

// Later, when the listener is no longer needed
button.removeEventListener("click", handleClick);
```

The same function reference is required for removal.

For intervals:

```
const timer = setInterval(() => {
  console.log("Running");
}, 1000);

// Stop the interval
clearInterval(timer);
```

In Vue, this cleanup often belongs in the component's unmount lifecycle.

### **8. What is a closure's relationship with memory?**

Answer:

A closure allows a function to access variables from its outer lexical scope, even after the outer function has finished.

```
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter());
console.log(counter());
```

Output:

```
1
2
```

The inner function retains access to `count`.

This is useful for private state, but closures that remain reachable can also keep referenced data alive longer than expected.

JavaScript engines optimize memory usage. Do not assume every variable from an outer function must remain in memory.

### **9. What are WeakRef and FinalizationRegistry?**

Answer:

WeakRef provides a weak reference to an object.

A weak reference does not prevent the object from being garbage-collected.

```
let employee = {
  name: "Ravi"
};

const weakReference = new WeakRef(employee);

console.log(weakReference.deref());
```

`deref()` returns the object if it is still available. Otherwise, it returns `undefined`.

FinalizationRegistry lets you register a callback associated with an object after it becomes eligible for garbage collection.

Important limitations:

- Garbage collection timing is unpredictable.
- Finalization callbacks are not guaranteed to run before the program exits.
- Never depend on them for essential cleanup.

For normal application code, prefer explicit cleanup.

### **10. What is the difference between localStorage and sessionStorage?**

Answer:

Both store string key-value pairs in the browser and are scoped by origin.

| Feature      | localStorage                   | sessionStorage                     |
| ------------ | ------------------------------ | ---------------------------------- |
| Lifetime     | Persists until cleared         | Usually lasts for the page session |
| Reload       | Data remains                   | Data remains                       |
| Tab behavior | Shared across same-origin tabs | Separate per tab session           |
| API          | Synchronous                    | Synchronous                        |

Example:

```
localStorage.setItem("username", "Ravi");

const username = localStorage.getItem("username");

console.log(username);
```

Output:

```
Ravi
```

For objects, convert them to JSON:

```
const employee = {
  name: "Ravi",
  age: 28
};

localStorage.setItem(
  "employee",
  JSON.stringify(employee)
);

const storedEmployee = JSON.parse(
  localStorage.getItem("employee")
);
```

Important: A newly opened tab with an opener can initially receive a copy of the opener's sessionStorage. After that, the two storage areas are separate.

### **11. What is the difference between cookies and localStorage?**

Answer:

Cookies and localStorage both store browser-side data, but their behavior differs.

| Feature                          | Cookies                      | localStorage           |
| -------------------------------- | ---------------------------- | ---------------------- |
| Typical storage                  | Small amounts of data        | Larger amounts         |
| Sent with matching HTTP requests | Yes, subject to cookie rules | No                     |
| Expiry                           | Configurable                 | Persists until cleared |
| JavaScript access                | Depends on HttpOnly          | JavaScript accessible  |
| API                              | Cookie APIs                  | Web Storage API        |

Example:

```
document.cookie = "theme=dark; path=/";
```

A cookie can use attributes such as:

- `Secure`: Send over secure connections.
- `HttpOnly`: Prevent JavaScript access.
- `SameSite`: Control cross-site cookie sending.
- `Expires` or `Max-Age`: Set its lifetime.

Use HttpOnly cookies for session credentials when appropriate. JavaScript cannot read them.

### **12. What is IndexedDB? When would you use it?**

Answer:

IndexedDB is an asynchronous browser database.

It stores structured data, including objects and larger datasets.

Use it when your application needs:

- Large amounts of client-side data.
- Offline support.
- Structured records.
- Index-based searching.
- Transactions.

Unlike localStorage, IndexedDB does not block the main JavaScript thread with synchronous storage operations.

Example of opening a database:

```
const request = indexedDB.open("EmployeeDB", 1);

request.onupgradeneeded = function (event) {
  const database = event.target.result;

  database.createObjectStore("employees", {
    keyPath: "id"
  });
};

request.onsuccess = function (event) {
  const database = event.target.result;

  console.log("Database opened");
};

request.onerror = function () {
  console.log("Database error");
};
```

The `onupgradeneeded` event is where you create or update database structure.

### **13. What is the Cache API?**

Answer:

The Cache API stores Request and Response objects.

It is commonly used with service workers to support offline experiences and faster resource loading.

```
async function cacheEmployeeData() {
  const cache = await caches.open("employee-cache-v1");

  await cache.add("/api/employees");

  const response = await cache.match("/api/employees");

  return response;
}
```

Important:

- Cache API is different from localStorage.
- It stores HTTP request and response pairs.
- You manage cache entries explicitly.
- A service worker often uses it to serve cached resources.

### **14. Is localStorage safe for storing authentication tokens?**

Answer:

Storing sensitive authentication tokens in localStorage carries an XSS risk.

JavaScript running in the page can read localStorage. If an attacker injects malicious JavaScript, the script might steal those tokens.

A common alternative is a cookie configured with:

```
HttpOnly
Secure
SameSite
```

But remember:

- HttpOnly prevents JavaScript from reading the cookie.
- Secure restricts transmission to secure connections.
- SameSite helps reduce certain CSRF attacks.
- Cookie-based authentication still needs an appropriate CSRF strategy.
- Neither storage choice eliminates XSS risks.

Your backend must always validate authentication and authorization.

### **15. How would you inspect a memory leak in Chrome?**

Answer:

Use Chrome DevTools.

1. Open DevTools.
2. Go to the Memory panel.
3. Take a Heap Snapshot.
4. Perform the action suspected of causing the leak.
5. Take another snapshot.
6. Compare retained objects and memory usage.
7. Inspect objects that remain reachable unexpectedly.

Useful terms:

- Shallow size: Memory occupied directly by an object.
- Retained size: Memory that would become reclaimable if the object were removed.
- Detached DOM node: A DOM node removed from the document but still referenced by JavaScript.

For performance investigations, the Performance panel and Memory panel provide different information.

### **Section 10: DOM, Events, Debouncing and Throttling**

### **1. What is the DOM?**

Answer:

DOM stands for Document Object Model.

The browser converts an HTML document into a tree of objects. JavaScript uses the DOM API to read and modify those objects.

Example HTML:

```
<div id="employee">
  <h2>Ravi</h2>
  <p>Frontend Developer</p>
</div>
```

Conceptual DOM tree:

```
document
  └── html
      └── body
          └── div#employee
              ├── h2
              │   └── "Ravi"
              └── p
                  └── "Frontend Developer"
```

JavaScript can select elements, change their content, modify attributes, create elements and remove elements.

### **2. What is the difference between querySelector() and querySelectorAll()?**

Answer:

`querySelector()` returns the first matching element.

`querySelectorAll()` returns a static NodeList containing all matching elements.

```
<p class="role">Developer</p>
<p class="role">Tester</p>
<p class="role">Designer</p>
```

```
const first = document.querySelector(".role");
const all = document.querySelectorAll(".role");

console.log(first.textContent);
console.log(all.length);
```

Output:

```
Developer
3
```

Important:

- `querySelector()` returns an element or `null`.
- `querySelectorAll()` returns a static NodeList.
- A NodeList returned by `querySelectorAll()` does not automatically update when the DOM changes.

### **3. What is the difference between HTMLCollection and NodeList?**

Answer:

Both represent collections of DOM nodes, but they differ in behavior.

| Feature        | HTMLCollection             | NodeList                                           |
| -------------- | -------------------------- | -------------------------------------------------- |
| Common source  | `getElementsByClassName()` | `querySelectorAll()`                               |
| Live or static | Usually live               | Depends on API                                     |
| `forEach()`    | Not directly supported     | Supported by modern browsers for NodeList          |
| Contains       | Elements only              | Can contain different node types, depending on API |

Example:

```
const liveCollection =
  document.getElementsByClassName("employee");

const staticList =
  document.querySelectorAll(".employee");
```

If you add another employee element:

- `liveCollection` reflects the change.
- `staticList` remains unchanged.

### **4. What is the difference between textContent, innerText and innerHTML?**

Answer:

These properties read or modify element content.

```
<div id="message">
  Hello <strong>Ravi</strong>
</div>
```

```
const element = document.querySelector("#message");

console.log(element.textContent);
console.log(element.innerText);
console.log(element.innerHTML);
```

Explanation:

- `textContent` returns text from the element and its descendants.
- `innerText` returns rendered text and considers layout and CSS visibility.
- `innerHTML` returns HTML markup inside the element.

Security warning:

Never insert untrusted user input directly through `innerHTML`. It creates an XSS risk.

For plain text, prefer:

```
element.textContent = userInput;
```

### **5. What is event bubbling?**

Answer:

Event bubbling means an event starts at the target element and travels upward through its ancestors.

Example:

```
<div id="parent">
  <button id="child">Click</button>
</div>
```

```
document
  .querySelector("#parent")
  .addEventListener("click", () => {
    console.log("Parent");
  });

document
  .querySelector("#child")
  .addEventListener("click", () => {
    console.log("Child");
  });
```

Clicking the button prints:

```
Child
Parent
```

The button receives the event first. Then the event bubbles to its parent.

### **6. What are event capturing and event bubbling?**

Answer:

An event generally passes through three phases:

1. Capturing phase: Travels from the document toward the target.
2. Target phase: Reaches the target element.
3. Bubbling phase: Travels back through ancestors.

Example:

```
parent.addEventListener(
  "click",
  () => console.log("Parent capturing"),
  true
);

child.addEventListener(
  "click",
  () => console.log("Child"),
  false
);

parent.addEventListener(
  "click",
  () => console.log("Parent bubbling"),
  false
);
```

Clicking the child prints:

```
Parent capturing
Child
Parent bubbling
```

The third argument `true` enables capture mode. You can also use `{ capture: true }`.

### **7. What is the difference between event.target and event.currentTarget?**

Answer:

- `event.target` is the element where the event originated.
- `event.currentTarget` is the element whose event listener is currently executing.

Example:

```
parent.addEventListener("click", function (event) {
  console.log(event.target.id);
  console.log(event.currentTarget.id);
});
```

If you click the child button:

```
child
parent
```

The event originated on the child. The listener is attached to the parent.

### **8. What is the difference between preventDefault() and stopPropagation()?**

Answer:

`preventDefault()` prevents the browser's default action.

`stopPropagation()` stops the event from travelling further through the event propagation path.

Example:

```
link.addEventListener("click", function (event) {
  event.preventDefault();

  console.log("Navigation prevented");
});
```

The browser does not follow the link.

Another example:

```
child.addEventListener("click", function (event) {
  event.stopPropagation();
});
```

The event does not continue propagating to ancestor listeners.

Important:

`stopImmediatePropagation()` also prevents other listeners on the same element from running.

### **9. What is event delegation? Why is it useful?**

Answer:

Event delegation means attaching one event listener to a parent instead of adding separate listeners to every child.

Example:

```
<ul id="employeeList">
  <li data-id="101">Ravi</li>
  <li data-id="102">Arun</li>
  <li data-id="103">Priya</li>
</ul>
```

```
const list = document.querySelector("#employeeList");

list.addEventListener("click", function (event) {
  const employee = event.target.closest("li");

  if (!employee || !list.contains(employee)) {
    return;
  }

  console.log(employee.dataset.id);
});
```

Benefits:

- Fewer event listeners.
- Works with dynamically added children.
- Simplifies event management.

The `closest()` check also handles clicks on nested elements inside each list item.

### **10. What is the difference between input and change events?**

Answer:

The `input` event fires whenever the value changes through user input.

The `change` event fires when a value is committed. Its exact timing depends on the control.

Example:

```
searchInput.addEventListener("input", function (event) {
  console.log("Current value:", event.target.value);
});

searchInput.addEventListener("change", function (event) {
  console.log("Committed value:", event.target.value);
});
```

For a text input:

- `input` usually fires on every edit.
- `change` usually fires after the value changes and the field loses focus.

For a checkbox, `change` fires when it is checked or unchecked.

### **11. What is debouncing?**

Answer:

Debouncing delays a function until a specified period passes without another triggering event.

Example:

```
function debounce(callback, delay) {
  let timer;

  return function (...args) {
    clearTimeout(timer);

    timer = setTimeout(() => {
      callback.apply(this, args);
    }, delay);
  };
}
```

Usage:

```
const search = debounce(function (event) {
  console.log("Searching:", event.target.value);
}, 500);

searchInput.addEventListener("input", search);
```

Suppose you type `Ravi`:

```
R → a → v → i
```

If each keystroke occurs within 500 milliseconds of the previous one, the search runs only after you stop typing for 500 milliseconds.

Common uses:

- Search suggestions.
- Form validation.
- Auto-save.
- Window resizing.

### **12. What is throttling?**

Answer:

Throttling limits how frequently a function executes.

```
function throttle(callback, delay) {
  let lastExecution = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastExecution >= delay) {
      lastExecution = now;
      callback.apply(this, args);
    }
  };
}
```

Usage:

```
const handleScroll = throttle(function () {
  console.log("Scroll position:", window.scrollY);
}, 500);

window.addEventListener("scroll", handleScroll);
```

The function executes at most once per 500-millisecond interval in this implementation.

This is a leading-edge throttle. It does not guarantee a final execution after events stop.

Common uses:

- Scroll handling.
- Mouse movement.
- Window resizing.
- Frequent UI updates.

### **13. What is the difference between debouncing and throttling?**

Answer:

| Debouncing                      | Throttling                                          |
| ------------------------------- | --------------------------------------------------- |
| Waits until events stop         | Limits execution frequency                          |
| Executes after a quiet period   | Executes at controlled intervals                    |
| Useful for search input         | Useful for scroll events                            |
| Repeated events reset the timer | Repeated events do not reset the execution interval |

Example:

You type into a search field. Debouncing waits until you stop typing.

You scroll a page. Throttling limits how often the scroll handler runs.

### **14. Does debouncing cancel an API request that has already started?**

Answer:

No.

Debouncing prevents a function from starting too frequently. It does not cancel an API request that has already started.

Use `AbortController` to cancel an earlier fetch request.

```
let controller;

async function searchEmployees(query) {
  if (controller) {
    controller.abort();
  }

  controller = new AbortController();

  try {
    const response = await fetch(
      `/api/employees?search=${encodeURIComponent(query)}`,
      {
        signal: controller.signal
      }
    );

    if (!response.ok) {
      throw new Error("Request failed");
    }

    const employees = await response.json();

    console.log(employees);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Previous request cancelled");
    } else {
      console.error(error);
    }
  }
}
```

A production search often combines debouncing and request cancellation.

### **15. How would you build an employee list with dynamically added delete buttons?**

Answer:

Use event delegation.

```
<ul id="employees">
  <li>
    Ravi
    <button class="delete">Delete</button>
  </li>
</ul>
```

```
const employeeList = document.querySelector("#employees");

employeeList.addEventListener("click", function (event) {
  if (event.target.matches(".delete")) {
    const employee = event.target.closest("li");

    if (employee) {
      employee.remove();
    }
  }
});
```

Explanation:

1. Attach one listener to the parent list.
2. Detect whether the clicked element is a delete button.
3. Find its nearest employee list item.
4. Remove that item.

You do not need to attach a new event listener every time you add an employee.

### **Section 11: JavaScript Security Fundamentals**

### **1. What is Cross-Site Scripting (XSS)?**

Answer:

XSS is a security vulnerability where an attacker injects malicious JavaScript into a web page. The browser executes it in the context of the affected website.

Example of unsafe code:

```
const userInput = "<img src=x onerror=alert('Hacked')>";

document.querySelector("#profile").innerHTML = userInput;
```

The browser interprets the input as HTML. The event handler executes when the image fails to load.

Three common types:

- Stored XSS: Malicious input is saved on a server and shown to other users.
- Reflected XSS: Malicious input is included in a server response, often through a URL.
- DOM-based XSS: Client-side JavaScript uses untrusted data in an unsafe DOM operation.

### **2. How do you prevent XSS?**

Answer:

Use safe DOM APIs and treat external input as untrusted.

```
const userInput = "<script>alert('Hacked')</script>";

document.querySelector("#profile").textContent = userInput;
```

This displays the input as text instead of interpreting it as HTML.

Other protections:

- Sanitize HTML if you must allow user-provided HTML. A library such as DOMPurify helps.
- Use Content Security Policy (CSP).
- Avoid unsafe DOM APIs with untrusted input.
- Validate and encode data appropriately for its output context.
- Keep dependencies updated.

Important: Input validation alone does not prevent XSS. Output handling matters.

### **3. What is Cross-Site Request Forgery (CSRF)?**

Answer:

CSRF tricks a user's browser into sending an unwanted request to a website where the user is already authenticated.

Example:

1. You log in to a banking website.
2. Your browser stores an authentication cookie.
3. You visit a malicious website.
4. That website causes your browser to send a request to the bank.
5. The browser might attach the bank's cookie to the request.
6. If the bank lacks proper CSRF protection, it might process the unwanted action.

Common protections:

- SameSite cookie settings.
- CSRF tokens.
- Origin or Referer validation.
- Appropriate request methods and content-type checks.

### **4. Does HttpOnly prevent CSRF?**

Answer:

No.

`HttpOnly` prevents JavaScript from reading a cookie. It does not prevent the browser from sending the cookie with matching requests.

Example:

```
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
```

- HttpOnly helps reduce cookie theft through JavaScript.
- Secure restricts cookie transmission to secure connections.
- SameSite controls certain cross-site cookie scenarios.

You still need an appropriate CSRF defense for your application.

### **5. What is CORS?**

Answer:

CORS stands for Cross-Origin Resource Sharing.

It is a browser security mechanism that controls whether JavaScript from one origin is allowed to access responses from another origin.

An origin consists of:

```
Scheme + Hostname + Port
```

For example:

```
https://example.com:443
```

And:

```
http://example.com:80
```

are different origins.

A server can allow a frontend origin using a response header:

```
Access-Control-Allow-Origin: https://myfrontend.com
```

CORS is enforced by browsers. It is not a replacement for authentication or authorization.

### **6. What is a CORS preflight request?**

Answer:

A preflight is an OPTIONS request sent by the browser before certain cross-origin requests.

It checks whether the server permits the intended method and headers.

Example:

```
fetch("https://api.example.com/employees", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json",
    "Authorization": "Bearer token"
  },
  body: JSON.stringify({
    name: "Ravi"
  })
});
```

Depending on the request, the browser might first send an OPTIONS request.

The server can respond with headers such as:

```
Access-Control-Allow-Origin: https://myfrontend.com
Access-Control-Allow-Methods: GET, PUT
Access-Control-Allow-Headers: Content-Type, Authorization
```

The browser checks the response before proceeding with the actual request.

Not every cross-origin request requires preflight.

### **7. Does CORS protect your backend API from unauthorized users?**

Answer:

No.

CORS controls browser access to cross-origin responses. It does not stop requests from tools such as curl, Postman or other servers.

Your backend must independently verify:

- Authentication: Who is making the request?
- Authorization: Is this user allowed to perform this action?
- Input validity: Is the supplied data acceptable?

Never rely on frontend checks alone to secure an API.

### **8. What is the difference between authentication and authorization?**

Answer:

Authentication verifies identity.

Authorization verifies permissions.

Example:

An employee logs in with valid credentials.

- Authentication confirms the employee's identity.
- Authorization checks whether the employee can access payroll records.

Frontend example:

```
if (user.role === "admin") {
  showDeleteButton();
}
```

This controls the interface only.

The backend must also verify the user's permissions before deleting an employee. Otherwise, an unauthorized user might call the API directly.

### **9. Why is storing authentication tokens in localStorage risky?**

Answer:

JavaScript running on the page can read localStorage.

If an attacker exploits an XSS vulnerability, malicious JavaScript might steal the token.

```
const token = localStorage.getItem("authToken");
```

A common alternative is an appropriately configured HttpOnly, Secure cookie.

However:

- HttpOnly reduces JavaScript access to the cookie.
- It does not prevent all XSS attacks.
- Cookie-based authentication still requires CSRF protection.
- The backend must validate every authenticated request.

Choose token storage based on the application's threat model and architecture.

### **10. What is Content Security Policy (CSP)?**

Answer:

CSP is a browser security mechanism that restricts which resources a page is allowed to load or execute.

Example response header:

```
Content-Security-Policy: default-src 'self'; script-src 'self'
```

This policy sets the default resource source to the same origin and permits scripts from the same origin.

CSP helps reduce the impact of certain XSS attacks.

A production policy needs to account for the application's scripts, styles, images, APIs and other resources. Nonces or hashes are preferable to broadly allowing inline scripts.

### **11. What is SQL injection? Is it a frontend vulnerability?**

Answer:

SQL injection occurs when untrusted input is inserted into a database query as executable SQL.

Unsafe backend example:

```
const query =
  "SELECT * FROM employees WHERE name = '" +
  userInput +
  "'";
```

An attacker might supply SQL syntax that changes the query's meaning.

Use parameterized queries instead:

```
const query =
  "SELECT * FROM employees WHERE name = ?";

database.execute(query, [userInput]);
```

SQL injection is primarily a backend database vulnerability. Frontend validation does not replace parameterized queries.

### **12. What is command injection?**

Answer:

Command injection occurs when untrusted input changes the operating system command executed by an application.

Unsafe backend example:

```
exec("some-command " + userInput);
```

An attacker might supply input that adds unintended shell commands.

Prevention:

- Avoid shell execution when possible.
- Use safe APIs instead of building shell commands.
- Pass arguments separately where supported.
- Validate input against strict allowlists.
- Apply least-privilege permissions.

This is a backend security issue, not something frontend validation alone can solve.

### **13. What is clickjacking?**

Answer:

Clickjacking tricks users into clicking something different from what they think they are clicking.

An attacker might embed a legitimate website inside a hidden or disguised iframe and position it under misleading content.

Common protections include:

```
Content-Security-Policy: frame-ancestors 'self'
```

Or:

```
X-Frame-Options: DENY
```

These headers restrict which sites are allowed to embed your pages in frames.

### **14. Why should you avoid exposing API secrets in frontend code?**

Answer:

Frontend code runs on the user's device. Users can inspect JavaScript files, network requests and bundled configuration.

Example:

```
const API_SECRET = "my-private-secret";
```

Even if you put this value in an environment variable during the build, a value included in the browser bundle is not secret.

Correct approach:

- Keep private API keys on the backend.
- Let the frontend call your backend.
- Let the backend communicate with the external service.
- Restrict public keys to appropriate origins and permissions when the provider supports it.

### **15. What security mistakes should a Vue developer avoid?**

Answer:

Watch for these common mistakes:

| Mistake                                | Safer approach                             |
| -------------------------------------- | ------------------------------------------ |
| Rendering untrusted HTML with `v-html` | Use normal interpolation or sanitize HTML  |
| Trusting frontend role checks          | Verify permissions on the backend          |
| Storing sensitive tokens carelessly    | Use an appropriate secure session strategy |
| Exposing private API keys              | Keep secrets on the backend                |
| Assuming CORS provides authentication  | Implement backend authentication           |
| Ignoring user input validation         | Validate on both frontend and backend      |
| Logging passwords or tokens            | Remove sensitive data from logs            |

Example of safe Vue interpolation:

```
<template>
  <p>{{ userInput }}</p>
</template>
```

Vue escapes interpolated text by default.

Avoid this with untrusted input:

```
<template>
  <div v-html="userInput"></div>
</template>
```

Only render HTML after applying an appropriate sanitization strategy.


### **Lesson 1: JavaScript Built-in APIs**

### **1. JSON and serialization**

JSON stands for JavaScript Object Notation.

It is a text format used to exchange data between applications, especially frontend and backend systems.

Example JSON:

```
{
  "id": 101,
  "name": "Ravi",
  "department": "Engineering",
  "active": true
}
```

JSON supports:

- Strings.
- Numbers.
- Booleans.
- Null.
- Arrays.
- Objects.

JSON does not directly support functions, `undefined`, Symbols, BigInt or circular references.

#### **JSON.stringify()**

Converts a JavaScript value into a JSON string.

```
const employee = {
  id: 101,
  name: "Ravi",
  department: "Engineering"
};

const jsonData = JSON.stringify(employee);

console.log(jsonData);
console.log(typeof jsonData);
```

Output:

```
{"id":101,"name":"Ravi","department":"Engineering"}
string
```

#### **JSON.parse()**

Converts a JSON string into a JavaScript value.

```
const jsonData = '{"id":101,"name":"Ravi"}';

const employee = JSON.parse(jsonData);

console.log(employee.name);
console.log(typeof employee);
```

Output:

```
Ravi
object
```

#### **Important JSON behavior**

Question: What happens to undefined properties?

```
const employee = {
  name: "Ravi",
  age: undefined,
  salary: null
};

console.log(JSON.stringify(employee));
```

Answer:

```
{"name":"Ravi","salary":null}
```

Explanation:

- An object property with `undefined` is omitted.
- A property with `null` is preserved.

For arrays:

```
const values = [10, undefined, 30];

console.log(JSON.stringify(values));
```

Output:

```
[10,null,30]
```

An undefined array element becomes `null`.

#### **Circular reference problem**

```
const employee = {
  name: "Ravi"
};

employee.manager = employee;

JSON.stringify(employee);
```

This throws a TypeError because JSON.stringify cannot serialize circular references by default.

#### **Replacer and reviver**

`JSON.stringify()` supports a replacer to control what gets serialized.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const result = JSON.stringify(
  employee,
  ["name"]
);

console.log(result);
```

Output:

```
{"name":"Ravi"}
```

`JSON.parse()` supports a reviver to transform parsed values.

```
const json = '{"name":"Ravi","age":28}';

const employee = JSON.parse(json, (key, value) => {
  if (key === "age") {
    return value + 1;
  }

  return value;
});

console.log(employee.age);
```

Output:

```
29
```

Use JSON for data exchange and storage. Do not use it as a universal deep-copy mechanism because it loses or transforms certain JavaScript values.

### **2. Date**

JavaScript provides the built-in `Date` object for working with dates and times.

```
const now = new Date();

console.log(now);
```

This creates a Date representing the current instant.

#### **Creating dates**

```
const date1 = new Date();

const date2 = new Date("2026-12-03T10:30:00Z");

const date3 = new Date(2026, 11, 3);
```

Important:

Months in the multi-argument constructor start at zero.

| Month number | Month    |
| ------------ | -------- |
| 0            | January  |
| 1            | February |
| 10           | November |
| 11           | December |

Therefore:

```
new Date(2026, 11, 3);
```

represents December 3, 2026, in the local timezone.

#### **Getting date information**

```
const date = new Date(2026, 11, 3);

console.log(date.getFullYear());
console.log(date.getMonth());
console.log(date.getDate());
console.log(date.getDay());
```

Output:

```
2026
11
4
```

The day is 4 because December 3, 2026 is Thursday, and `getDay()` returns:

- Sunday = 0
- Monday = 1
- Tuesday = 2
- Wednesday = 3
- Thursday = 4
- Friday = 5
- Saturday = 6

#### **Comparing dates**

Date objects represent timestamps. Compare their numeric values.

```
const first = new Date("2026-12-01");
const second = new Date("2026-12-03");

console.log(first < second);
```

Output:

```
true
```

You can also use:

```
console.log(first.getTime());
```

`getTime()` returns milliseconds since January 1, 1970 UTC.

#### **Adding days**

```
const date = new Date(2026, 11, 3);

date.setDate(date.getDate() + 5);

console.log(date);
```

This advances the date by five calendar days. The Date API handles month and year boundaries.

#### **UTC vs local time**

- `getHours()` returns local hours.
- `getUTCHours()` returns UTC hours.
- `toISOString()` produces a UTC timestamp.

```
const date = new Date();

console.log(date.toISOString());
console.log(date.getHours());
console.log(date.getUTCHours());
```

Use ISO timestamps for exchanging dates between systems. Be careful when parsing date-only strings, because `"2026-12-03"` is interpreted as UTC, while the multi-argument constructor uses local time.

### **3. Math**

JavaScript's `Math` object provides mathematical functions and constants.

It is not a constructor. You use its methods directly.

#### **Common methods**

```
console.log(Math.round(4.6));  // 5
console.log(Math.floor(4.9));  // 4
console.log(Math.ceil(4.1));   // 5
console.log(Math.trunc(4.9));  // 4
console.log(Math.abs(-20));    // 20
console.log(Math.max(10, 20, 5)); // 20
console.log(Math.min(10, 20, 5)); // 5
```

Difference between floor, ceil and trunc:

| Method    | Result for 4.9 | Result for -4.9 |
| --------- | -------------- | --------------- |
| `floor()` | 4              | -5              |
| `ceil()`  | 5              | -4              |
| `trunc()` | 4              | -4              |

`floor()` rounds toward negative infinity. `trunc()` removes the decimal portion.

#### **Powers and square roots**

```
console.log(Math.pow(2, 3)); // 8
console.log(2 ** 3);         // 8
console.log(Math.sqrt(64)); // 8
```

#### **Random numbers**

```
console.log(Math.random());
```

`Math.random()` returns a pseudo-random number greater than or equal to 0 and less than 1.

Generate an integer from 1 to 10:

```
const number = Math.floor(Math.random() * 10) + 1;

console.log(number);
```

This is useful for simple simulations and non-security-sensitive random selection.

For security-sensitive values such as tokens, use `crypto.getRandomValues()` instead.

#### **Common interview example: Find the maximum**

```
function findMaximum(numbers) {
  return Math.max(...numbers);
}

console.log(findMaximum([10, 40, 20, 70, 30]));
```

Output:

```
70
```

For extremely large arrays, avoid spreading all elements into a function call. An iterative loop is safer.

### **4. Regular Expressions**

Regular Expressions, or RegEx, describe text patterns.

They help you search, validate, extract and replace text.

Create a regular expression using:

```
const pattern = /hello/i;
```

Here:

- `hello` is the pattern.
- `i` means case-insensitive matching.

#### **test()**

Returns true or false.

```
const pattern = /hello/i;

console.log(pattern.test("Hello Ravi"));
console.log(pattern.test("Good morning"));
```

Output:

```
true
false
```

#### **match()**

Extracts matching text.

```
const text = "My numbers are 123 and 456";

console.log(text.match(/\d+/g));
```

Output:

```
["123", "456"]
```

#### **replace()**

Replaces matching text.

```
const text = "JavaScript is difficult";

const result = text.replace("difficult", "interesting");

console.log(result);
```

Output:

```
JavaScript is interesting
```

#### **Common RegEx patterns**

| Pattern  | Meaning                                          |
| -------- | ------------------------------------------------ |
| `\d`     | Digit                                            |
| `\D`     | Non-digit                                        |
| `\w`     | Word character                                   |
| `\W`     | Non-word character                               |
| `\s`     | Whitespace                                       |
| `\S`     | Non-whitespace                                   |
| `.`      | Any character except line terminators by default |
| `^`      | Start of input or line, depending on flags       |
| `$`      | End of input or line, depending on flags         |
| `+`      | One or more                                      |
| `*`      | Zero or more                                     |
| `?`      | Zero or one                                      |
| `{3}`    | Exactly three                                    |
| `{2,5}`  | Between two and five                             |
| `[abc]`  | One of a, b or c                                 |
| `[^abc]` | Any character except a, b or c                   |

#### **Example: Validate a simple employee ID**

Suppose employee IDs must start with `EMP-` followed by exactly four digits.

```
const pattern = /^EMP-\d{4}$/;

console.log(pattern.test("EMP-1024"));
console.log(pattern.test("EMP-123"));
console.log(pattern.test("ABC-1024"));
```

Output:

```
true
false
false
```

Explanation:

- `^` anchors the beginning.
- `EMP-` matches the exact prefix.
- `\d{4}` requires four digits.
- `$` anchors the end.

#### **Important: Global RegEx and test()**

A global RegEx with `g` maintains a `lastIndex`.

```
const pattern = /hello/g;

console.log(pattern.test("hello"));
console.log(pattern.test("hello"));
```

Output:

```
true
false
```

The second test starts searching from the previous `lastIndex`.

For repeated independent validations, avoid using a stateful global RegEx with `test()` unless you reset `lastIndex`.

### **5. BigInt**

JavaScript's Number type safely represents integers only within this range:

-(2^(53)-1) to 2^(53)-1)

For larger integers, JavaScript provides BigInt.

```
const largeNumber = 9007199254740993n;

console.log(largeNumber);
console.log(typeof largeNumber);
```

Output:

```
9007199254740993n
bigint
```

Create BigInt using:

```
const first = 123n;
const second = BigInt("9007199254740993");
```

#### **BigInt arithmetic**

```
const a = 10000000000000000n;
const b = 20000000000000000n;

console.log(a + b);
console.log(a * b);
```

Output:

```
30000000000000000n
200000000000000000000000n
```

Important rules:

```
console.log(10n + 5n); // 15n
```

You cannot mix BigInt and Number in ordinary arithmetic:

```
console.log(10n + 5);
```

This throws a TypeError.

Convert explicitly:

```
console.log(10n + BigInt(5)); // 15n
```

Division truncates the fractional portion:

```
console.log(7n / 2n); // 3n
```

BigInt does not support `Math` methods directly.

```
Math.sqrt(25n); // TypeError
```

JSON.stringify also does not serialize BigInt by default. Convert it to a string when exchanging it through JSON.

### **6. Typed Arrays, ArrayBuffer and DataView**

These APIs are useful when working with binary data, files, network protocols, audio, graphics and other low-level operations.

#### **ArrayBuffer**

An ArrayBuffer represents a fixed-length block of binary memory.

```
const buffer = new ArrayBuffer(8);

console.log(buffer.byteLength);
```

Output:

```
8
```

It allocates eight bytes.

You do not directly read and write individual values through an ArrayBuffer. You create a view over it.

#### **Typed Arrays**

Typed arrays provide a way to read and write binary data using a specific numeric type.

Example:

```
const numbers = new Int8Array(4);

numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;
numbers[3] = 40;

console.log(numbers);
console.log(numbers[1]);
```

Output:

```
Int8Array(4) [10, 20, 30, 40]
20
```

Common typed arrays:

| Typed Array      | Element type            |
| ---------------- | ----------------------- |
| `Int8Array`      | 8-bit signed integer    |
| `Uint8Array`     | 8-bit unsigned integer  |
| `Int16Array`     | 16-bit signed integer   |
| `Uint16Array`    | 16-bit unsigned integer |
| `Int32Array`     | 32-bit signed integer   |
| `Uint32Array`    | 32-bit unsigned integer |
| `Float32Array`   | 32-bit floating point   |
| `Float64Array`   | 64-bit floating point   |
| `BigInt64Array`  | 64-bit signed BigInt    |
| `BigUint64Array` | 64-bit unsigned BigInt  |

For example, an Int8Array stores values from -128 to 127. Values outside the range wrap according to the typed array's integer conversion rules.

#### **DataView**

DataView provides flexible access to different numeric types within the same buffer.

```
const buffer = new ArrayBuffer(4);

const view = new DataView(buffer);

view.setInt16(0, 1000);
view.setInt16(2, 2000);

console.log(view.getInt16(0));
console.log(view.getInt16(2));
```

Output:

```
1000
2000
```

DataView also lets you choose byte order when reading and writing multi-byte values.

```
view.setInt16(0, 1000, false);
```

Here, `false` means big-endian. The default is big-endian.

#### **Typed Array vs normal Array**

| Normal Array                   | Typed Array                               |
| ------------------------------ | ----------------------------------------- |
| Can hold mixed types           | Stores a specific numeric type            |
| Dynamic length                 | Fixed length                              |
| General-purpose collection     | Binary data processing                    |
| Supports regular array methods | Supports many, but not all, array methods |

## **Interview questions and answers**

### **Q1. What is the difference between JSON.stringify() and JSON.parse()?**

Answer:

- `JSON.stringify()` converts a JavaScript value into a JSON string.
- `JSON.parse()` converts a JSON string into a JavaScript value.

### **Q2. Why should you use BigInt?**

Answer:

Use BigInt when you need exact integer calculations beyond Number's safe integer range.

### **Q3. What is the difference between Math.floor() and Math.trunc()?**

Answer:

`Math.floor()` rounds toward negative infinity. `Math.trunc()` removes the fractional part.

For `-4.8`, floor returns `-5`, while trunc returns `-4`.

### **Q4. What is the purpose of a regular expression?**

Answer:

It describes a text pattern used for searching, matching, extraction and validation.

### **Q5. What is the difference between ArrayBuffer and TypedArray?**

Answer:

- ArrayBuffer represents raw binary memory.
- TypedArray provides a typed view over binary memory.

### **Q6. Why does JSON.stringify() fail with circular references?**

Answer:

JSON has no built-in representation for object references or cycles. The serializer cannot determine how to represent a circular structure using ordinary JSON.

### **Q7. Why is Math.random() unsuitable for generating authentication tokens?**

Answer:

It is not designed to provide cryptographically secure randomness. Use the Web Crypto API for security-sensitive random values.

## **Coding problems with solutions**

### **Problem 1. Count digits in a string using RegEx.**

```
function countDigits(value) {
  const matches = value.match(/\d/g);

  return matches ? matches.length : 0;
}

console.log(countDigits("EMP12345"));
```

Output:

```
5
```

Explanation:

- `\d` matches one digit.
- `g` finds all matching digits.
- `match()` returns an array or `null`.
- We return zero when there are no matches.

### **Problem 2. Find the largest number in an array without Math.max().**

```
function findLargest(numbers) {
  if (numbers.length === 0) {
    return null;
  }

  let largest = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > largest) {
      largest = numbers[i];
    }
  }

  return largest;
}

console.log(findLargest([12, 45, 8, 90, 23]));
```

Output:

```
90
```

Time complexity: O(n).

Auxiliary space: O(1).

### **Problem 3. Convert a BigInt to a JSON-compatible value.**

```
const employee = {
  id: 9007199254740993n,
  name: "Ravi"
};

const json = JSON.stringify(employee, (key, value) => {
  return typeof value === "bigint"
    ? value.toString()
    : value;
});

console.log(json);
```

Output:

```
{"id":"9007199254740993","name":"Ravi"}
```

The BigInt becomes a string so its exact integer value is preserved.

### **Lesson 2: Browser Internals and Rendering**

This lesson matters for frontend interviews and real Vue/React development.

You will learn how a browser turns HTML, CSS and JavaScript into pixels on your screen.

Topics:

1. Browser architecture.
2. Critical rendering path.
3. DOM and CSSOM.
4. Render tree.
5. Layout, paint and compositing.
6. Reflow and repaint.
7. requestAnimationFrame().
8. MutationObserver.
9. Web Workers.
10. Browser performance optimization.

### **How does a browser work?**

A browser does more than display HTML.

It performs several tasks:

- Downloads HTML, CSS, JavaScript and other resources.
- Parses HTML and creates the DOM.
- Parses CSS and creates the CSSOM.
- Executes JavaScript.
- Calculates element positions and sizes.
- Paints visual content.
- Composites layers to display the final page.

A simplified browser architecture:

```
Browser
  |
  |-- User Interface
  |
  |-- Browser Process
  |
  |-- Renderer Process
  |      |
  |      |-- Main Thread
  |      |     |-- HTML Parser
  |      |     |-- CSS Parser
  |      |     |-- JavaScript Engine
  |      |     |-- DOM
  |      |     |-- Style Calculation
  |      |
  |      |-- Compositor Thread
  |      |
  |      |-- Raster Workers
  |
  |-- Network Service
  |
  |-- GPU Process
```

This is a simplified Chromium-style model. Other browsers have different internal architectures.

The important concept is that the renderer process handles much of the work required to display a webpage.

### **What happens when you enter a URL?**

Suppose you enter:

```
https://example.com
```

A simplified sequence:

1. The browser parses the URL.
2. It resolves the domain using DNS if needed.
3. It establishes a network connection.
4. For HTTPS, it performs a TLS handshake.
5. It sends an HTTP request.
6. The server returns an HTTP response.
7. The browser processes the HTML.
8. It downloads required CSS, JavaScript, images and other resources.
9. It builds the page structures.
10. It renders the page.

Real browsers overlap many of these operations. They do not always wait for one stage to finish completely before starting another.

### **What are DOM and CSSOM?**

DOM stands for Document Object Model.

It represents the HTML document as a tree of nodes.

Example:

```
<body>
  <div class="employee">
    <h2>Ravi</h2>
    <p>Frontend Developer</p>
  </div>
</body>
```

Conceptual DOM:

```
Document
  |
  body
    |
    div.employee
      |
      |-- h2
      |    |
      |    Ravi
      |
      |-- p
           |
           Frontend Developer
```

CSSOM stands for CSS Object Model.

It represents the browser's parsed CSS rules and their relationships.

Example:

```
.employee {
  background: white;
  padding: 20px;
}

.employee h2 {
  color: blue;
}
```

The browser parses these rules into a structure it uses to calculate styles.

DOM represents document structure.

CSSOM represents styling rules.

### **What is the Critical Rendering Path?**

The Critical Rendering Path is the sequence of work the browser performs to convert HTML, CSS and JavaScript into rendered content.

A simplified flow:

**HTML**

Parse HTML

**DOM**

**CSS**

Parse CSS

**CSSOM**

**Render Tree**

**Layout**

Calculate size and position

**Paint**

Draw visual elements

**Composite**

Combine layers

Pixels displayed

Important details:

- The render tree contains elements needed for rendering.
- Elements such as `display: none` do not appear in the render tree.
- `visibility: hidden` elements generally still occupy layout space.
- JavaScript can change the DOM and CSS, causing rendering work to happen again.

### **What are Layout, Paint and Compositing?**

These are three important rendering stages.

#### **Layout**

The browser calculates the dimensions and positions of elements.

Example:

```
const box = document.querySelector(".box");

box.style.width = "400px";
```

Changing width generally requires layout because the element's dimensions changed.

Other properties that often trigger layout:

- `width`
- `height`
- `margin`
- `padding`
- `top`
- `left`
- `font-size`

#### **Paint**

The browser determines how visual properties should be drawn.

Example:

```
box.style.backgroundColor = "red";
```

Changing background color generally requires paint, but not layout.

Other common paint-triggering properties include:

- `color`
- `background-color`
- `box-shadow`
- `border-color`

#### **Compositing**

The browser combines independently rendered layers into the final image.

Some changes, such as transforms and opacity, are often handled through compositing without requiring layout or repaint.

Example:

```
box.style.transform = "translateX(100px)";
```

This is often more efficient than changing `left`, though the browser's actual work depends on the page and layer structure.

### **What are Reflow and Repaint?**

Reflow is another name commonly used for layout recalculation.

Repaint means redrawing visual elements after visual changes.

Example:

```
const box = document.querySelector(".box");

box.style.width = "300px";
box.style.backgroundColor = "blue";
```

Likely effects:

- Changing width triggers layout.
- Changing background color triggers paint.
- The browser may combine work rather than perform separate full passes for each statement.

Why should you care?

Frequent layout calculations can make scrolling and animations slow.

#### **Forced synchronous layout**

Consider:

```
const box = document.querySelector(".box");

box.style.width = "300px";

console.log(box.offsetWidth);

box.style.height = "200px";

console.log(box.offsetHeight);
```

Reading `offsetWidth` or `offsetHeight` after a style change might force the browser to calculate pending layout immediately.

Repeated write-read-write-read patterns can cause layout thrashing.

A better approach is to group writes and then perform reads where possible.

```
const box = document.querySelector(".box");

// Group writes
box.style.width = "300px";
box.style.height = "200px";

// Read after writes
const width = box.offsetWidth;
const height = box.offsetHeight;

console.log(width, height);
```

This reduces unnecessary forced layout calculations.

### **What is requestAnimationFrame()?**

`requestAnimationFrame()` asks the browser to run a callback before a future repaint.

It is useful for animations and visual updates.

Example:

```
const box = document.querySelector(".box");

let position = 0;

function animate() {
  position += 2;

  box.style.transform = `translateX(${position}px)`;

  if (position < 300) {
    requestAnimationFrame(animate);
  }
}

requestAnimationFrame(animate);
```

How it works:

1. The browser schedules the callback.
2. The callback updates the element.
3. The browser performs the rendering work.
4. Another callback is scheduled until the animation ends.

Why use it instead of setInterval?

- It coordinates visual updates with the browser's rendering cycle.
- It avoids unnecessary animation work when the page is not being displayed.
- It works with different display refresh rates.

Important:

`requestAnimationFrame()` is not guaranteed to run at exactly 60 times per second. It generally follows the display's refresh rate and browser scheduling.

#### **Cancel an animation**

```
let animationId;

function animate() {
  // Update animation

  animationId = requestAnimationFrame(animate);
}

animationId = requestAnimationFrame(animate);

// Stop it
cancelAnimationFrame(animationId);
```

### **What is MutationObserver?**

MutationObserver watches changes to the DOM.

It can observe:

- Child elements being added or removed.
- Attributes changing.
- Text content changing.

Example:

```
const target = document.querySelector("#employees");

const observer = new MutationObserver((mutations) => {
  mutations.forEach((mutation) => {
    console.log(mutation.type);
  });
});

observer.observe(target, {
  childList: true,
  attributes: true,
  subtree: true
});
```

Now modify the DOM:

```
const item = document.createElement("li");

item.textContent = "Ravi";

target.appendChild(item);
```

The observer receives a notification about the DOM mutation.

#### **Stop observing**

```
observer.disconnect();
```

Why is MutationObserver useful?

- Detect dynamically added content.
- Integrate third-party widgets.
- Monitor DOM changes in applications.
- Build browser extensions.

Important:

MutationObserver callbacks are delivered asynchronously through a microtask mechanism. They do not run synchronously inside the DOM mutation operation.

### **What are Web Workers?**

Web Workers allow JavaScript to execute in a separate worker thread rather than the page's main thread.

Why does this matter?

The main thread handles important browser work such as:

- User interactions.
- DOM manipulation.
- JavaScript execution.
- Rendering-related tasks.

A long-running calculation on the main thread can block the interface.

A Web Worker moves suitable calculations away from the main thread.

#### **Main JavaScript file**

```
const worker = new Worker("worker.js");

worker.postMessage(100000000);

worker.onmessage = function (event) {
  console.log("Result:", event.data);
};
```

#### **worker.js**

```
self.onmessage = function (event) {
  const limit = event.data;

  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  self.postMessage(total);
};
```

The worker receives the number, performs the calculation and sends the result back.

#### **Important Web Worker limitations**

A normal dedicated Web Worker:

- Does not directly access the DOM.
- Does not have access to `window`.
- Has its own JavaScript execution context.
- Communicates through messages.
- Supports many APIs, including `fetch()`.

Create a worker from a separate file or a supported worker URL. Browser security policies and same-origin rules apply.

### **What is the difference between Web Workers and the main thread?**

| Main Thread                            | Web Worker                          |
| -------------------------------------- | ----------------------------------- |
| Handles DOM and UI                     | Runs suitable background JavaScript |
| Can access `window`                    | No `window`                         |
| Can manipulate DOM                     | Cannot directly manipulate DOM      |
| Can block UI during heavy calculations | Helps keep UI responsive            |
| Communicates with workers              | Communicates through messages       |

A worker does not automatically make your entire application faster. It adds communication and data-transfer costs.

Use workers for CPU-intensive operations, not every small calculation.

### **What is the difference between postMessage() and shared memory?**

Answer:

`postMessage()` sends data between the main thread and a worker.

```
worker.postMessage({
  employeeId: 101,
  action: "calculateSalary"
});
```

The browser uses structured cloning for ordinary message data.

Some data types support transfer, which moves ownership instead of copying the underlying resource.

Example:

```
const buffer = new ArrayBuffer(1024);

worker.postMessage(buffer, [buffer]);
```

After transfer, the original buffer in the sending context is detached.

For shared memory, JavaScript provides `SharedArrayBuffer`.

Multiple execution contexts can access shared memory, with `Atomics` providing synchronization operations.

Shared memory requires careful coordination and browser security requirements, including cross-origin isolation in typical browser environments.

### **How do you improve frontend rendering performance?**

Answer:

Use these practical techniques:

1. Avoid unnecessary DOM updates.
2. Batch DOM changes.
3. Avoid repeated forced layout calculations.
4. Prefer `transform` and `opacity` for suitable animations.
5. Use `requestAnimationFrame()` for visual updates.
6. Use debounce and throttle for frequent events.
7. Use Web Workers for heavy calculations.
8. Lazy-load offscreen images and components.
9. Reduce large DOM trees.
10. Avoid unnecessarily expensive CSS effects.
11. Measure performance using browser DevTools before optimizing.

For Vue applications, also avoid unnecessary component re-renders and expensive computed work.

### **What is the difference between setTimeout() and requestAnimationFrame()?**

Answer:

`setTimeout()` schedules a callback after a minimum delay, subject to browser scheduling.

`requestAnimationFrame()` schedules a callback for a future rendering opportunity.

| setTimeout()                  | requestAnimationFrame()         |
| ----------------------------- | ------------------------------- |
| General-purpose scheduling    | Visual update scheduling        |
| Uses a specified delay        | Follows rendering opportunities |
| Not synchronized with repaint | Runs before a repaint           |
| Useful for delayed tasks      | Useful for animations           |

Use the right API for the job. Do not build smooth visual animations around repeated `setTimeout()` calls when requestAnimationFrame is more appropriate.

### **What is the difference between MutationObserver and ResizeObserver?**

Answer:

MutationObserver watches DOM structure and attribute changes.

ResizeObserver watches changes to an element's content box or border box dimensions.

Example:

```
const box = document.querySelector(".box");

const resizeObserver = new ResizeObserver((entries) => {
  for (const entry of entries) {
    console.log(entry.contentRect.width);
    console.log(entry.contentRect.height);
  }
});

resizeObserver.observe(box);
```

Stop observing:

```
resizeObserver.disconnect();
```

Use MutationObserver when the DOM changes.

Use ResizeObserver when an element's size changes.

### **How would you identify a slow rendering problem?**

Answer:

Use Chrome DevTools.

1. Open the Performance panel.
2. Start recording.
3. Perform the slow interaction.
4. Stop recording.
5. Inspect the Main thread activity.
6. Look for long JavaScript tasks, repeated layout calculations and expensive rendering work.
7. Identify the responsible function or component.
8. Optimize and record again.

Also use:

- Lighthouse for broader performance audits.
- Performance Monitor for live metrics.
- Memory panel for memory problems.
- Rendering tools for paint flashing and layout diagnostics.

A task taking more than 50 milliseconds is commonly considered a long task because it can delay the browser's ability to respond smoothly.

## **Interview questions and answers**

Q1. Does `display: none` create a render-tree box?

Answer: No. The element is excluded from the render tree and does not occupy layout space.

Q2. Does `visibility: hidden` remove an element from layout?

Answer: No. It remains in layout but is not visibly painted.

Q3. Which is generally better for animations, changing `left` or using `transform`?

Answer: `transform` is generally preferable because it often avoids layout recalculation.

Q4. Can a Web Worker manipulate the DOM?

Answer: No. It must communicate with the main thread to request DOM updates.

Q5. When should you use MutationObserver?

Answer: When you need to respond to changes in DOM nodes, attributes or text.

Q6. Why is layout thrashing harmful?

Answer: Repeatedly forcing synchronous layout calculations increases rendering work and can make the page unresponsive.

Q7. Does requestAnimationFrame guarantee 60 FPS?

Answer: No. It follows browser scheduling and the display's refresh rate.

## **Coding problem: Animate an employee card**

Goal: Move an employee card horizontally using requestAnimationFrame.

HTML:

```
<div id="employeeCard">
  Ravi, Frontend Developer
</div>
```

CSS:

```
#employeeCard {
  width: 250px;
  padding: 20px;
  background: lightblue;
  position: relative;
}
```

JavaScript:

```
const card = document.querySelector("#employeeCard");

let position = 0;

function moveCard() {
  position += 2;

  card.style.transform = `translateX(${position}px)`;

  if (position < 300) {
    requestAnimationFrame(moveCard);
  }
}

requestAnimationFrame(moveCard);
```

Explanation:

- `position` stores the current horizontal position.
- Each animation callback increases it by 2.
- `transform` moves the card.
- The browser schedules the next frame.
- Animation stops when position reaches 300 pixels.

Time complexity: O(n), where n is the number of animation frames.

Auxiliary space: O(1).

## **Lesson 3: Networking and HTTP**

Networking explains how your frontend application communicates with a backend server.

When you open an employee management application and click “Load Employees”, JavaScript sends an HTTP request. The server processes it and sends a response. Your frontend reads the response and updates the page.

Let's understand the complete process.

### **What happens when you make an API request?**

Suppose your application sends this request:

```
fetch("https://api.example.com/employees");
```

The browser and server follow this general process:

1. The browser identifies the server from the URL.
2. DNS resolves the domain name to an IP address.
3. The browser establishes a network connection.
4. HTTPS connections perform a TLS handshake to establish encryption.
5. The browser sends an HTTP request.
6. The server processes the request.
7. The server sends an HTTP response.
8. JavaScript reads the response and updates the UI.

This is a simplified sequence. Connection reuse, DNS caching, proxies and browser optimizations can change the exact steps.

### **Understand the URL**

Consider this URL:

```
https://api.example.com:443/employees?id=25
```

| Part              | Meaning            |
| ----------------- | ------------------ |
| `https`           | Protocol           |
| `api.example.com` | Domain or hostname |
| `443`             | Port               |
| `/employees`      | Path               |
| `?id=25`          | Query parameter    |

A URL identifies the resource your application wants to access.

### **What is an origin?**

An origin consists of three parts:

- Scheme, such as `http` or `https`.
- Hostname, such as `example.com`.
- Port, such as `443` or `8080`.

For example:

```
https://example.com:443
```

These URLs have different origins:

```
http://example.com
https://example.com
https://api.example.com
https://example.com:8080
```

Why does this matter?

Browsers enforce the Same-Origin Policy. It restricts how a page from one origin accesses resources from another origin.

CORS provides a controlled way for servers to allow cross-origin requests. We will cover it in detail below.

### **DNS, TCP and TLS**

DNS stands for Domain Name System.

It translates a domain name into an IP address.

For example:

```
api.example.com → 203.0.113.10
```

TCP stands for Transmission Control Protocol.

It provides a reliable, ordered connection between two endpoints. Traditional HTTP/1.1 and HTTP/2 commonly run over TCP.

TLS stands for Transport Layer Security.

It encrypts communication and helps authenticate the server. HTTPS is HTTP carried over TLS.

HTTP/3 uses QUIC, which runs over UDP and includes TLS 1.3 security.

### **HTTP versions**

HTTP stands for Hypertext Transfer Protocol. It defines how clients and servers exchange requests and responses.

| Version  | Key idea                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------- |
| HTTP/1.1 | Commonly uses persistent TCP connections. Multiple requests can still face head-of-line blocking at the connection level. |
| HTTP/2   | Supports multiplexing multiple streams over one TCP connection.                                                           |
| HTTP/3   | Uses QUIC over UDP, reducing transport-level head-of-line blocking between streams.                                       |

Interview point:

HTTP/2 allows multiple request and response streams to share one connection. HTTP/3 uses QUIC instead of TCP.

### **HTTP request methods**

HTTP methods tell the server what action you want to perform.

Imagine your Employee Management System has these operations:

| Method | Purpose               | Example                  |
| ------ | --------------------- | ------------------------ |
| GET    | Read data             | Get all employees        |
| POST   | Create data           | Add an employee          |
| PUT    | Replace a resource    | Replace employee details |
| PATCH  | Partially update data | Change employee salary   |
| DELETE | Delete data           | Remove an employee       |

Example requests:

```
// Read employees
fetch("/api/employees");

// Create an employee
fetch("/api/employees", {
  method: "POST"
});

// Replace an employee
fetch("/api/employees/25", {
  method: "PUT"
});

// Partially update an employee
fetch("/api/employees/25", {
  method: "PATCH"
});

// Delete an employee
fetch("/api/employees/25", {
  method: "DELETE"
});
```

These examples show the method selection. A real POST, PUT or PATCH request usually also sends a request body.

#### **Safe methods**

A safe method is intended to read data without changing server state.

- GET is safe.
- HEAD is safe.
- OPTIONS is safe.

#### **Idempotent methods**

An operation is idempotent if repeating the same request has the same intended effect on server state as performing it once.

- GET: idempotent.
- PUT: idempotent.
- DELETE: idempotent by HTTP semantics.
- POST: not guaranteed to be idempotent.
- PATCH: not guaranteed to be idempotent. It depends on the operation.

Example:

```
PUT /employees/25
{ "name": "Ravi" }
```

Sending this request once or five times leaves the employee's name as Ravi.

But sending the same POST request five times might create five employee records.

Important: Idempotency does not mean the response must be identical every time. A repeated DELETE might return `404` after the first request succeeds.

### **HTTP status codes**

The server uses status codes to describe the result of a request.

There are five broad categories.

| Category | Meaning                                 |
| -------- | --------------------------------------- |
| 1xx      | Informational                           |
| 2xx      | Success                                 |
| 3xx      | Redirection or caching-related response |
| 4xx      | Client-side request problem             |
| 5xx      | Server-side problem                     |

Important status codes:

| Code | Meaning               | Typical situation                                    |
| ---- | --------------------- | ---------------------------------------------------- |
| 200  | OK                    | Data retrieved successfully                          |
| 201  | Created               | Employee created                                     |
| 202  | Accepted              | Request accepted for later processing                |
| 204  | No Content            | Request succeeded, no response body                  |
| 301  | Moved Permanently     | Resource has a permanent new URL                     |
| 302  | Found                 | Temporary redirection                                |
| 304  | Not Modified          | Cached response can be reused                        |
| 400  | Bad Request           | Invalid request                                      |
| 401  | Unauthorized          | Authentication is missing or invalid                 |
| 403  | Forbidden             | Server refuses access                                |
| 404  | Not Found             | Resource does not exist                              |
| 405  | Method Not Allowed    | HTTP method is not supported for the resource        |
| 409  | Conflict              | Request conflicts with current resource state        |
| 422  | Unprocessable Content | Request content fails validation or processing rules |
| 429  | Too Many Requests     | Rate limit exceeded                                  |
| 500  | Internal Server Error | Server encountered an unexpected problem             |
| 502  | Bad Gateway           | Gateway received an invalid upstream response        |
| 503  | Service Unavailable   | Server is temporarily unable to handle the request   |
| 504  | Gateway Timeout       | Gateway did not receive an upstream response in time |

#### **401 vs 403**

This is a common interview question.

- 401: The server cannot authenticate your request. You may need to log in or provide a valid token.
- 403: The server understands who you are but refuses permission to perform the operation.

Example:

An employee tries to access the admin dashboard.

- No valid login token: 401.
- Valid login, but no admin permission: 403.

### **Request headers and response headers**

Headers carry additional information about an HTTP request or response.

Example request:

```
GET /api/employees HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer your-access-token
```

Important request headers:

| Header          | Purpose                           |
| --------------- | --------------------------------- |
| `Accept`        | Formats the client can receive    |
| `Content-Type`  | Format of the request body        |
| `Authorization` | Authentication credentials        |
| `Cache-Control` | Caching instructions              |
| `Origin`        | Origin that initiated the request |
| `Cookie`        | Cookies sent to the server        |

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=60
```

Important response headers:

- `Content-Type`: Format of the response body.
- `Cache-Control`: Caching instructions.
- `ETag`: Identifier for a particular representation of a resource.
- `Set-Cookie`: Asks the browser to store a cookie, subject to cookie rules.
- `Access-Control-Allow-Origin`: Indicates which origin is allowed to access a cross-origin response.

### **Path parameters, query parameters and request body**

These three are used to send information to the backend.

#### **Path parameter**

Identifies a specific resource.

```
GET /api/employees/25
```

Here, `25` identifies the employee.

#### **Query parameter**

Usually filters, sorts or searches data.

```
GET /api/employees?department=IT&sort=name
```

Here:

- `department=IT` filters employees.
- `sort=name` requests sorting by name.

#### **Request body**

Sends data to the server, commonly when creating or updating a resource.

```
{
  "name": "Ravi",
  "department": "IT",
  "salary": 50000
}
```

Example:

```
fetch("/api/employees", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "Ravi",
    department: "IT",
    salary: 50000
  })
});
```

`JSON.stringify()` converts the JavaScript object into a JSON string.

The `Content-Type` header tells the server how to interpret the body.

### **What is REST API?**

REST stands for Representational State Transfer.

It is an architectural style for designing networked APIs.

A REST-style API typically:

- Organizes data around resources.
- Uses resource URLs.
- Uses HTTP methods to perform operations.
- Keeps each request independent of server-side client session state.
- Uses standard HTTP status codes and representations.

Example employee API:

| Operation                 | Method | Endpoint            |
| ------------------------- | ------ | ------------------- |
| Get all employees         | GET    | `/api/employees`    |
| Get one employee          | GET    | `/api/employees/25` |
| Create employee           | POST   | `/api/employees`    |
| Update employee           | PUT    | `/api/employees/25` |
| Partially update employee | PATCH  | `/api/employees/25` |
| Delete employee           | DELETE | `/api/employees/25` |

REST does not require every API to use JSON, although JSON is common.

### **Using Fetch correctly**

Now let's connect these concepts to JavaScript.

`fetch()` sends an HTTP request and returns a Promise.

Example:

```
async function getEmployees() {
  try {
    const response = await fetch(
      "https://api.example.com/employees"
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const employees = await response.json();

    console.log(employees);
  } catch (error) {
    console.error("Request failed:", error.message);
  }
}

getEmployees();
```

Understand each step:

1. `fetch()` sends the request.
2. `await` waits for the response headers and response object.
3. `response.ok` checks whether the status is in the 200–299 range.
4. `response.json()` reads the response body and parses JSON.
5. `catch` handles network failures, parsing failures and errors thrown in the `try` block.

Important interview point:

`fetch()` does not reject its Promise merely because the server returns `404` or `500`.

You must check `response.ok` or `response.status`.

Also, `response.json()` is asynchronous. It returns a Promise.

#### **Handle a response with no body**

A `204 No Content` response has no response body. Do not call `response.json()` on it.

```
async function deleteEmployee(id) {
  const response = await fetch(`/api/employees/${id}`, {
    method: "DELETE"
  });

  if (!response.ok) {
    throw new Error(`Delete failed: ${response.status}`);
  }

  if (response.status === 204) {
    return;
  }

  return response.json();
}
```

#### **Send JSON using POST**

```
async function addEmployee(employee) {
  const response = await fetch("/api/employees", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Accept": "application/json"
    },
    body: JSON.stringify(employee)
  });

  if (!response.ok) {
    throw new Error(`Create failed: ${response.status}`);
  }

  return response.json();
}

addEmployee({
  name: "Ravi",
  department: "IT",
  salary: 50000
});
```

### **What is CORS?**

CORS stands for Cross-Origin Resource Sharing.

It is a browser security mechanism that allows a server to specify which other origins are allowed to read its responses.

Suppose your frontend runs at:

```
http://localhost:5173
```

Your backend runs at:

```
http://localhost:8080
```

These are different origins because their ports differ.

When your frontend requests the backend, the browser checks whether the backend permits the frontend origin.

The backend might respond with:

```
Access-Control-Allow-Origin: http://localhost:5173
```

This tells the browser that this frontend origin is allowed to access the response.

#### **What is a preflight request?**

For certain cross-origin requests, the browser sends an OPTIONS request before sending the actual request.

This is called a preflight request.

For example, a request using:

- `PUT`, `PATCH` or `DELETE`.
- A custom header such as `Authorization`.
- `Content-Type: application/json` on a POST request.

These commonly trigger preflight checks.

Example preflight request:

```
OPTIONS /api/employees
Origin: http://localhost:5173
Access-Control-Request-Method: PATCH
Access-Control-Request-Headers: content-type, authorization
```

The server might respond:

```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

The browser then sends the actual request if the preflight succeeds.

#### **CORS with credentials**

Suppose your application uses cookies for authentication.

You send:

```
fetch("https://api.example.com/employees", {
  credentials: "include"
});
```

The server must allow credentials:

```
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

Important rules:

- The allowed origin must be explicit when credentials are included.
- `Access-Control-Allow-Origin: *` cannot be used with credentialed CORS requests.
- The server must also configure cookies correctly, including appropriate `SameSite` and `Secure` attributes.

Remember:

CORS is enforced by browsers. It is not a replacement for backend authentication or authorization. Tools such as Postman do not enforce browser CORS restrictions.

### **HTTP caching**

Caching stores a response so the browser does not need to download the same resource repeatedly.

This improves performance and reduces network traffic.

A server can send:

```
Cache-Control: max-age=60
```

This tells the browser that the response is fresh for 60 seconds.

#### **no-cache vs no-store**

These are different.

`no-cache`:

- The browser may store the response.
- It must validate the stored response with the server before reusing it.

`no-store`:

- The browser should not store the response in its HTTP cache.

#### **What is an ETag?**

An ETag is a server-provided identifier for a particular version of a resource.

Example response:

```
HTTP/1.1 200 OK
ETag: "employee-v1"
Cache-Control: no-cache
```

When the browser needs to validate its cached response, it sends:

```
If-None-Match: "employee-v1"
```

If the resource has not changed, the server can respond:

```
HTTP/1.1 304 Not Modified
```

The browser reuses its cached response body.

If the resource has changed, the server sends a new response, often with status `200` and a new ETag.

Interview distinction:

- `Cache-Control` defines caching rules.
- `ETag` identifies a resource version.
- `If-None-Match` asks the server whether the cached version is still current.
- `304` tells the browser that the cached representation remains valid.

### **Network errors vs HTTP errors**

These are not the same.

HTTP error:

The browser successfully communicates with the server, but the server returns an error status.

Examples:

- 404 Not Found.
- 401 Unauthorized.
- 500 Internal Server Error.

Network error:

The browser fails to complete the request.

Examples:

- No internet connection.
- DNS resolution failure.
- Connection refused.
- Browser blocks access because of a CORS failure.

With `fetch()`:

- HTTP 404 usually resolves to a Response object.
- HTTP 500 usually resolves to a Response object.
- A network failure rejects the Promise.
- An aborted request rejects the Promise.

This is why you need both `response.ok` and `try...catch`.

### **Cancelling API requests with AbortController**

Imagine the user types into an employee search box.

They type:

```
R
Ra
Rav
Ravi
```

Your application sends four API requests.

Suppose the first request takes longer than the last request. Its old response might arrive after the latest response and overwrite the correct search results.

This is a race condition.

You can cancel the previous request with `AbortController`.

```
let controller;

async function searchEmployees(searchText) {
  if (controller) {
    controller.abort();
  }

  controller = new AbortController();

  try {
    const response = await fetch(
      `/api/employees?search=${encodeURIComponent(searchText)}`,
      {
        signal: controller.signal
      }
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const employees = await response.json();

    console.log(employees);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Previous request cancelled");
    } else {
      console.error(error);
    }
  }
}
```

Understand the important parts:

- `new AbortController()` creates a controller.
- `controller.signal` is passed to `fetch()`.
- `controller.abort()` cancels the associated request.
- The rejected Promise usually has an error named `AbortError`.

Cancellation does not guarantee that the server stops processing a request it has already received. It cancels the client's interest in the operation.

### **Retry and exponential backoff**

Sometimes a request fails temporarily because a server is overloaded or a network connection is unstable.

Your application might retry the request.

A common strategy is exponential backoff.

The waiting time increases after each failed attempt.

Example:

| Attempt | Waiting time |
| ------- | ------------ |
| 1       | 1 second     |
| 2       | 2 seconds    |
| 3       | 4 seconds    |
| 4       | 8 seconds    |

Add random jitter to avoid many clients retrying simultaneously.

For HTTP `429 Too Many Requests`, check the `Retry-After` response header when provided.

Important: Do not blindly retry every request.

- Retrying GET is generally safe.
- Retrying an idempotent PUT is generally safe when the operation follows HTTP semantics.
- Retrying POST might create duplicate records.
- A POST API can support safe retries if the backend implements idempotency keys.

A simplified retry example:

```
async function fetchWithRetry(url, attempts = 3) {
  for (let attempt = 0; attempt < attempts; attempt++) {
    try {
      const response = await fetch(url);

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      if (attempt === attempts - 1) {
        throw error;
      }

      const delay = 1000 * (2 ** attempt);

      await new Promise(resolve => {
        setTimeout(resolve, delay);
      });
    }
  }
}
```

This is a basic teaching example. Production retry logic should distinguish transient failures from permanent errors, respect `Retry-After`, include jitter, and avoid retrying aborted requests.

### **Authentication and secure API communication**

A frontend application often needs to prove the user's identity.

One common approach uses a bearer token.

Example:

```
fetch("/api/employees", {
  headers: {
    Authorization: "Bearer access-token"
  }
});
```

The server validates the token and decides whether the user can access the resource.

Another approach uses session cookies.

```
fetch("/api/employees", {
  credentials: "include"
});
```

The browser sends eligible cookies with the request.

Security points:

- Use HTTPS to protect data in transit.
- Never place private API secrets in frontend source code.
- Do not rely on frontend role checks for authorization.
- The backend must verify permissions.
- Protect cookie-authenticated state-changing requests against CSRF.
- Avoid storing sensitive access tokens in `localStorage`, because JavaScript running through an XSS vulnerability can read them.
- HttpOnly cookies prevent JavaScript from reading the cookie, but they do not eliminate XSS or CSRF risks.

### **Practical frontend API pattern**

Let's combine these concepts into one employee-loading function.

```
async function loadEmployees() {
  const loadingElement = document.querySelector("#loading");
  const errorElement = document.querySelector("#error");
  const listElement = document.querySelector("#employee-list");

  loadingElement.textContent = "Loading...";
  errorElement.textContent = "";
  listElement.innerHTML = "";

  try {
    const response = await fetch("/api/employees");

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    const employees = await response.json();

    employees.forEach(employee => {
      const li = document.createElement("li");
      li.textContent = employee.name;
      listElement.appendChild(li);
    });
  } catch (error) {
    errorElement.textContent = error.message;
  } finally {
    loadingElement.textContent = "";
  }
}
```

This demonstrates:

- Loading state.
- API request.
- HTTP status checking.
- JSON parsing.
- DOM updates.
- Error handling.
- Cleanup of the loading indicator.

Notice that we use `textContent` instead of inserting employee names through `innerHTML`. This avoids interpreting untrusted names as HTML.

In a Vue application, you would normally store employees, loading and error in reactive state, then render them through the template rather than manually manipulating the DOM.

## **Interview questions and answers**

### **Q1. What happens when you call&#x20;**`fetch()`**?**

Answer:

1. The browser sends an HTTP request.
2. `fetch()` returns a Promise.
3. The Promise resolves with a Response object when response headers arrive.
4. You check `response.ok` or `response.status`.
5. You read the body using methods such as `json()` or `text()`.
6. You update the UI with the result.

### **Q2. Does&#x20;**`fetch()`**&#x20;throw an error for a 404 response?**

Answer:

No. A 404 is a valid HTTP response.

You must check:

```
if (!response.ok) {
  throw new Error(`HTTP ${response.status}`);
}
```

### **Q3. What is the difference between PUT and PATCH?**

Answer:

- PUT replaces the resource representation.
- PATCH applies a partial modification.

Example:

```
// PUT
{
  "name": "Ravi",
  "department": "IT",
  "salary": 50000
}

// PATCH
{
  "salary": 60000
}
```

### **Q4. What is the difference between 401 and 403?**

Answer:

- 401 means authentication is missing or invalid.
- 403 means the server refuses access, even though the request might be authenticated.

### **Q5. What is CORS?**

Answer:

CORS is a browser security mechanism. It lets a server specify which external origins are allowed to access its responses.

The server configures the relevant CORS response headers.

### **Q6. What is a preflight request?**

Answer:

It is an automatic OPTIONS request sent by the browser before certain cross-origin requests.

It checks whether the server permits the intended method and headers.

### **Q7. What is the difference between&#x20;**`no-cache`**&#x20;and&#x20;**`no-store`**?**

Answer:

- `no-cache` allows storage but requires validation before reuse.
- `no-store` tells the browser not to store the response in its HTTP cache.

### **Q8. Why would you use AbortController?**

Answer:

To cancel requests that are no longer needed.

For example, when a user enters a new search term, you can cancel the previous search request to reduce unnecessary work and prevent stale results from replacing newer ones.

### **Q9. What is an idempotent HTTP method?**

Answer:

A method is idempotent when repeating the same request has the same intended effect on server state as performing it once.

GET, PUT and DELETE are idempotent according to HTTP semantics.

### **Q10. What is the difference between HTTP and HTTPS?**

Answer:

- HTTP transfers data without TLS encryption.
- HTTPS uses TLS to encrypt communication and authenticate the server.

### **Q11. What is an ETag?**

Answer:

An ETag identifies a particular version of a resource.

The browser sends `If-None-Match` to check whether its cached version is still current. The server can return `304 Not Modified` if it has not changed.

### **Q12. Why should you avoid blindly retrying POST requests?**

Answer:

A POST request might create a new resource each time.

If the first request succeeds but its response gets lost, retrying might create a duplicate.

A backend-supported idempotency key helps prevent duplicate processing.

## **Lesson 4: Testing and Debugging**

Testing and debugging are essential software engineering skills.

When you build an Employee Management System, your code must do more than work for one example. It must handle different inputs, invalid data, API failures and unexpected situations.

Testing checks whether your code behaves correctly.

Debugging helps you find and fix problems.

Let's learn both from the beginning.

## **What is software testing?**

Software testing is the process of checking whether an application behaves as expected.

Suppose you write this function:

```
function calculateSalary(basicSalary, bonus) {
  return basicSalary + bonus;
}
```

You expect:

```
calculateSalary(30000, 5000); // 35000
```

But what happens here?

```
calculateSalary("30000", 5000);
```

The result is:

```
300005000
```

JavaScript concatenates the strings.

Testing helps you identify such problems before users encounter them.

## **Types of software testing**

There are three important testing levels.

### **A. Unit testing**

Unit testing checks a small, isolated piece of code.

Examples:

- A function.
- A calculation.
- A validation method.
- A utility function.

Consider:

```
function calculateSalary(basic, bonus) {
  return basic + bonus;
}
```

A unit test checks whether the function returns the expected result for different inputs.

```
calculateSalary(30000, 5000); // Expected: 35000
calculateSalary(20000, 2000); // Expected: 22000
```

The focus is on one unit of code.

### **B. Integration testing**

Integration testing checks whether multiple parts work together.

Example:

Your employee application has:

1. An employee form.
2. A validation function.
3. An API service.
4. A backend API.

An integration test checks whether these components communicate correctly.

For example:

- Enter employee details.
- Submit the form.
- Validate the input.
- Send the API request.
- Process the response.

The focus is on interaction between components.

### **C. End-to-End testing**

End-to-end testing checks the application from the user's perspective.

Example:

1. Open the employee application.
2. Log in.
3. Navigate to the employee page.
4. Click Add Employee.
5. Enter employee details.
6. Submit the form.
7. Verify the employee appears in the list.

This tests a complete user workflow.

### **Compare the three**

| Type        | What it checks              | Example                       |
| ----------- | --------------------------- | ----------------------------- |
| Unit        | Individual function or unit | Salary calculation            |
| Integration | Multiple connected parts    | Form and API interaction      |
| End-to-End  | Complete user workflow      | Add employee from the browser |

## **What is the testing pyramid?**

The testing pyramid describes how teams often distribute their automated tests.

**E2E**

Few tests. Slower and broader.

**Integration**

Test interactions between components.

**Unit tests**

Many tests. Fast and focused.

Why are there usually more unit tests?

- They run quickly.
- They are easier to isolate.
- Failures are easier to locate.
- They cover many input combinations.

E2E tests are valuable, but they take longer and often need more setup.

This pyramid is a guideline, not a strict rule for every project.

## **What are Jest and Vitest?**

Jest and Vitest are JavaScript testing frameworks.

They help you:

- Write test cases.
- Execute tests.
- Compare actual and expected results.
- Mock functions and modules.
- Test asynchronous code.
- Generate test coverage reports.

Vitest works particularly well with Vite projects.

Since your Employee Management System uses Vite, Vitest is a relevant tool to learn.

Install it in your project:

```
npm install -D vitest
```

Add this script to `package.json`:

```
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest"
  }
}
```

Run tests:

```
npm run test
```

This is a basic setup. Vue component testing will also need Vue Test Utils and a suitable DOM environment.

## **Understand the basic testing syntax**

A test usually contains three parts:

1. Arrange: Prepare the data.
2. Act: Execute the function.
3. Assert: Check the result.

This is called the Arrange-Act-Assert pattern.

Example function:

```
export function calculateSalary(basic, bonus) {
  return basic + bonus;
}
```

Create a file named:

```
salary.test.js
```

Test:

```
import { describe, it, expect } from "vitest";
import { calculateSalary } from "./salary.js";

describe("calculateSalary", () => {
  it("should calculate total salary", () => {
    const basic = 30000;
    const bonus = 5000;

    const result = calculateSalary(basic, bonus);

    expect(result).toBe(35000);
  });
});
```

Understand each method.

| Method       | Meaning                                     |
| ------------ | ------------------------------------------- |
| `describe()` | Groups related tests                        |
| `it()`       | Defines one test                            |
| `test()`     | Alternative to `it()`                       |
| `expect()`   | Specifies the actual result                 |
| `toBe()`     | Checks strict equality for primitive values |

`describe()` does not perform the calculation. It organizes your tests.

`it()` runs the test function.

`expect()` checks whether the result matches your expectation.

## **Common assertion methods**

Consider:

```
const salary = 50000;
const employee = {
  name: "Ravi",
  salary: 50000
};
```

Common Vitest matchers:

| Matcher                | Purpose                                      |
| ---------------------- | -------------------------------------------- |
| `toBe(50000)`          | Strict equality                              |
| `toEqual({ ... })`     | Deep equality                                |
| `toBeTruthy()`         | Checks truthy value                          |
| `toBeFalsy()`          | Checks falsy value                           |
| `toBeNull()`           | Checks null                                  |
| `toBeUndefined()`      | Checks undefined                             |
| `toContain("IT")`      | Checks whether a collection contains a value |
| `toHaveLength(3)`      | Checks length                                |
| `toThrow()`            | Checks whether a function throws             |
| `toBeGreaterThan(100)` | Checks numeric comparison                    |

Example:

```
it("checks employee details", () => {
  expect(employee.name).toBe("Ravi");

  expect(employee).toEqual({
    name: "Ravi",
    salary: 50000
  });

  expect(employee.salary).toBeGreaterThan(10000);
});
```

Important difference:

```
const first = { name: "Ravi" };
const second = { name: "Ravi" };
```

This fails:

```
expect(first).toBe(second);
```

The objects have different references.

This passes:

```
expect(first).toEqual(second);
```

Their contents match.

## **Testing a function with multiple cases**

A good test checks different inputs.

Let's write an employee salary validation function.

```
export function isValidSalary(salary) {
  return typeof salary === "number" &&
    Number.isFinite(salary) &&
    salary > 0;
}
```

Test:

```
import { describe, it, expect } from "vitest";
import { isValidSalary } from "./salary.js";

describe("isValidSalary", () => {
  it("accepts a positive salary", () => {
    expect(isValidSalary(50000)).toBe(true);
  });

  it("rejects zero", () => {
    expect(isValidSalary(0)).toBe(false);
  });

  it("rejects negative salary", () => {
    expect(isValidSalary(-500)).toBe(false);
  });

  it("rejects string input", () => {
    expect(isValidSalary("50000")).toBe(false);
  });

  it("rejects NaN", () => {
    expect(isValidSalary(NaN)).toBe(false);
  });

  it("rejects Infinity", () => {
    expect(isValidSalary(Infinity)).toBe(false);
  });
});
```

Why test all these cases?

Because a function might work for normal input but fail for invalid input.

These additional cases are called edge cases.

## **What are setup and teardown methods?**

Sometimes every test needs the same initial data.

Vitest provides lifecycle methods.

| Method         | When it runs                       |
| -------------- | ---------------------------------- |
| `beforeEach()` | Before every test                  |
| `afterEach()`  | After every test                   |
| `beforeAll()`  | Once before all tests in the group |
| `afterAll()`   | Once after all tests in the group  |

Example:

```
import {
  describe,
  it,
  expect,
  beforeEach
} from "vitest";

describe("Employee list", () => {
  let employees;

  beforeEach(() => {
    employees = [
      { id: 1, name: "Ravi" },
      { id: 2, name: "Priya" }
    ];
  });

  it("should contain two employees", () => {
    expect(employees).toHaveLength(2);
  });

  it("should find Ravi", () => {
    expect(employees[0].name).toBe("Ravi");
  });
});
```

Why use `beforeEach()`?

It creates fresh data before each test.

One test cannot accidentally modify the data used by another test.

## **What are mocks, spies and stubs?**

These concepts are important in workplace testing.

### **Mock**

A mock replaces a real dependency with a controlled fake implementation.

Suppose your function calls an API:

```
async function getEmployees() {
  const response = await fetch("/api/employees");
  return response.json();
}
```

You do not want every unit test to contact a real backend.

You can mock `fetch()`.

```
import { vi, it, expect } from "vitest";

it("returns employee data", async () => {
  const mockEmployees = [
    { id: 1, name: "Ravi" }
  ];

  const fetchMock = vi.fn().mockResolvedValue({
    ok: true,
    json: vi.fn().mockResolvedValue(mockEmployees)
  });

  const response = await fetchMock("/api/employees");
  const employees = await response.json();

  expect(fetchMock).toHaveBeenCalledWith("/api/employees");
  expect(employees).toEqual(mockEmployees);
});
```

This example tests the mocked function directly. A stronger test would inject or mock the dependency used by `getEmployees()` itself, then test that function.

### **Spy**

A spy observes whether a function was called and how it was called.

Example:

```
import { vi, it, expect } from "vitest";

it("checks whether a function was called", () => {
  const saveEmployee = vi.fn();

  saveEmployee("Ravi");

  expect(saveEmployee).toHaveBeenCalled();

  expect(saveEmployee).toHaveBeenCalledWith("Ravi");

  expect(saveEmployee).toHaveBeenCalledTimes(1);
});
```

### **Stub**

A stub supplies a predefined response.

For example, instead of calling a real API, a stub returns fixed employee data.

The terms mock, spy and stub sometimes overlap across testing tools. The key distinction is their purpose:

- Mock: controls a dependency.
- Spy: observes calls.
- Stub: supplies a controlled response.

## **Testing asynchronous functions**

Your frontend often uses Promises and async/await.

Example:

```
export async function getEmployeeName() {
  return "Ravi";
}
```

Test:

```
import { it, expect } from "vitest";
import { getEmployeeName } from "./employee.js";

it("returns employee name", async () => {
  const result = await getEmployeeName();

  expect(result).toBe("Ravi");
});
```

Always wait for the asynchronous operation.

Otherwise, the test might finish before the assertion runs.

You can also test rejected Promises:

```
export async function getEmployee(id) {
  if (!id) {
    throw new Error("Employee ID required");
  }

  return { id, name: "Ravi" };
}
```

Test:

```
it("rejects when employee ID is missing", async () => {
  await expect(getEmployee()).rejects.toThrow(
    "Employee ID required"
  );
});
```

The `rejects` modifier waits for the Promise rejection.

## **Testing with fake timers**

Suppose you have a debounce function.

```
function debounce(callback, delay) {
  let timer;

  return function (...args) {
    clearTimeout(timer);

    timer = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}
```

You do not want your test to wait for real time.

Vitest provides fake timers.

```
import {
  it,
  expect,
  vi
} from "vitest";

it("runs after the debounce delay", () => {
  vi.useFakeTimers();

  const callback = vi.fn();
  const debounced = debounce(callback, 500);

  debounced("Ravi");

  expect(callback).not.toHaveBeenCalled();

  vi.advanceTimersByTime(500);

  expect(callback).toHaveBeenCalledWith("Ravi");

  vi.useRealTimers();
});
```

Understand:

- `vi.useFakeTimers()` replaces real timer behavior with controlled timers.
- `vi.advanceTimersByTime(500)` advances the simulated clock.
- `vi.useRealTimers()` restores normal timers.

In production test suites, use `afterEach()` to restore real timers even if an assertion fails.

## **How to debug JavaScript in Chrome DevTools**

Debugging is more than adding `console.log()` everywhere.

### **Step 1: Open DevTools**

In Chrome:

- Press `F12`.
- Or press `Ctrl + Shift + I`.
- Open the Sources tab.

### **Step 2: Set a breakpoint**

A breakpoint pauses JavaScript execution at a selected line.

Example:

```
function calculateSalary(basic, bonus) {
  const total = basic + bonus;

  return total;
}

calculateSalary(30000, 5000);
```

Click the line:

```
const total = basic + bonus;
```

When execution reaches this line, the browser pauses.

### **Step 3: Inspect variables**

While paused, inspect:

- `basic`
- `bonus`
- `total`

You can see their current values.

### **Step 4: Step through execution**

| Debugger control | Purpose                                                  |
| ---------------- | -------------------------------------------------------- |
| Resume           | Continue execution                                       |
| Step over        | Execute the current line without entering function calls |
| Step into        | Enter a function call                                    |
| Step out         | Finish the current function and return to its caller     |

### **Step 5: Inspect the Call Stack**

The Call Stack shows the sequence of active function calls.

For example:

```
function first() {
  second();
}

function second() {
  third();
}

function third() {
  debugger;
}

first();
```

When execution pauses in `third()`, the call stack shows:

```
third()
second()
first()
```

This helps you identify how execution reached the problematic code.

### **Step 6: Inspect Scope**

The Scope panel displays accessible variables.

It helps you understand:

- Local variables.
- Closure variables.
- Global variables.

You can also use the Watch panel to monitor expressions.

## **Console debugging techniques**

The Console provides more than `console.log()`.

```
console.log("Employee loaded");
console.error("API failed");
console.warn("Salary is missing");
console.table(employees);
console.count("Button clicked");
console.time("Employee loading");

// Code being measured

console.timeEnd("Employee loading");
```

Useful methods:

- `console.table()` displays arrays and objects in a table.
- `console.count()` counts how often a statement runs.
- `console.time()` and `console.timeEnd()` measure elapsed time.
- `console.error()` highlights errors.

Use these tools to investigate problems. Remove unnecessary debugging statements before production.

## **Network debugging**

The Network tab helps you investigate API requests.

When an API request fails, inspect:

1. Request URL.
2. HTTP method.
3. Status code.
4. Request headers.
5. Request payload.
6. Response headers.
7. Response body.
8. Timing.

Example:

Your employee page shows no data.

The Network tab reveals:

```
GET /api/employees
Status: 401 Unauthorized
```

This tells you the problem is likely authentication-related, rather than an employee rendering issue.

If you see:

```
GET /api/employees
Status: 200 OK
```

but the UI remains empty, investigate the response data and frontend rendering logic.

## **What is code coverage?**

Code coverage measures how much of your code is executed by tests.

Common coverage measurements:

- Statement coverage: Which statements executed?
- Branch coverage: Which conditional branches executed?
- Function coverage: Which functions executed?
- Line coverage: Which lines executed?

Example:

```
function getDiscount(age) {
  if (age >= 60) {
    return 20;
  }

  return 0;
}
```

If you test only:

```
getDiscount(65);
```

You execute the first branch but not the second.

Your branch coverage is incomplete.

A second test is needed:

```
getDiscount(30);
```

Important:

100% code coverage does not guarantee bug-free software.

A test might execute every line without checking whether the results are correct.

Test quality matters more than chasing a percentage.

## **What are flaky tests?**

A flaky test sometimes passes and sometimes fails without any code change.

Common causes:

- Timing-dependent tests.
- Uncontrolled asynchronous operations.
- Shared state between tests.
- External API dependencies.
- Random test data.
- Tests depending on execution order.

Example of a fragile test:

```
setTimeout(() => {
  expect(true).toBe(true);
}, 1000);
```

This depends on real timing.

Fake timers or properly awaited asynchronous operations make tests more reliable.

## **Testing in a workplace CI pipeline**

CI stands for Continuous Integration.

When you push code to GitHub, a CI pipeline might automatically:

1. Install dependencies.
2. Run lint checks.
3. Run unit tests.
4. Run integration tests.
5. Build the application.
6. Report failures.

A simplified pipeline:

```
Developer pushes code
        |
        v
   CI pipeline
        |
        v
 Install dependencies
        |
        v
    Run tests
        |
        v
  Build application
        |
        v
 Pass or fail
```

If tests fail, the team investigates before merging or releasing the code.

## **Interview questions and answers**

### **Q1. What is the difference between unit, integration and E2E testing?**

Answer:

- Unit testing checks individual units.
- Integration testing checks interactions between components.
- E2E testing checks complete user workflows.

### **Q2. What is the difference between&#x20;**`toBe()`**&#x20;and&#x20;**`toEqual()`**?**

Answer:

- `toBe()` checks strict equality.
- `toEqual()` checks deep equality of object and array contents.

### **Q3. What is mocking?**

Answer:

Mocking replaces a real dependency with a controlled implementation.

For example, you can mock an API response instead of contacting a real backend.

### **Q4. What is a spy?**

Answer:

A spy tracks function calls, arguments and call counts.

It helps verify whether a function was called correctly.

### **Q5. Why should asynchronous tests use&#x20;**`await`**?**

Answer:

Because the test runner must wait for the Promise to settle before deciding whether the test passed.

Without waiting, assertions might not execute before the test finishes.

### **Q6. What is a breakpoint?**

Answer:

A breakpoint pauses code execution at a selected line. You can inspect variables, scope and the call stack.

### **Q7. What is the difference between Step Over and Step Into?**

Answer:

- Step Over executes a function call without entering its body.
- Step Into enters the called function.

### **Q8. What is code coverage?**

Answer:

It measures how much code your tests execute. It does not prove that the code is correct.

### **Q9. What is a flaky test?**

Answer:

A test that produces inconsistent results without relevant code changes.

Timing issues, shared state and external dependencies are common causes.

### **Q10. How would you debug an API issue in a frontend application?**

Answer:

1. Open the browser Network tab.
2. Find the failed request.
3. Inspect its URL, method and status.
4. Check request headers and payload.
5. Inspect the response body.
6. Check the Console for JavaScript errors.
7. Use breakpoints to inspect the frontend logic.

### **Q11. What is the difference between&#x20;**`beforeEach()`**&#x20;and&#x20;**`beforeAll()`**?**

Answer:

- `beforeEach()` runs before every test.
- `beforeAll()` runs once before the tests in its group.

### **Q12. Does 100% code coverage mean an application has no bugs?**

Answer:

No. Coverage measures execution, not correctness. Tests must also verify expected behavior and edge cases.

## **Lesson 5: Strict Mode, Accessibility and Form Validation**

# **Part 1: JavaScript Strict Mode**

## **What is strict mode?**

Strict mode is a restricted mode of JavaScript.

It helps catch common programming mistakes and prevents some unsafe language behavior.

You enable it using:

```
"use strict";
```

It must appear at the beginning of a script or function body to enable strict mode in that scope.

Example:

```
"use strict";

let name = "Ravi";

console.log(name);
```

Modern JavaScript ES modules and JavaScript class bodies automatically use strict mode.

You do not need to write `"use strict"` inside an ES module.

## **Strict mode prevents accidental global variables**

Consider:

```
"use strict";

salary = 50000;

console.log(salary);
```

Result:

```
ReferenceError: salary is not defined
```

Why?

You assigned a value to `salary` without declaring it.

In non-strict classic scripts, this assignment can create a global property. Strict mode prevents it.

Correct version:

```
"use strict";

let salary = 50000;

console.log(salary);
```

## **Strict mode changes&#x20;**`this`

Consider:

```
function showThis() {
  console.log(this);
}

showThis();
```

In a non-strict classic script, a regular function call typically substitutes the global object for `this`.

In strict mode:

```
"use strict";

function showThis() {
  console.log(this);
}

showThis();
```

Output:

```
undefined
```

Why?

Strict mode does not automatically replace an undefined `this` value with the global object.

Remember:

- Regular function in non-strict mode, global substitution for a plain call.
- Regular function in strict mode, `this` remains undefined for a plain call.
- Arrow functions do not have their own `this`. They inherit it from the surrounding lexical scope.

## **Strict mode prevents duplicate parameter names**

This is allowed in a non-strict function:

```
function add(a, a) {
  return a;
}
```

But strict mode rejects it:

```
"use strict";

function add(a, a) {
  return a;
}
```

It produces a SyntaxError.

## **Strict mode prevents deleting certain variables**

Example:

```
"use strict";

let employee = "Ravi";

delete employee;
```

This produces a SyntaxError.

Strict mode also rejects certain other operations, such as deleting a non-configurable property.

## **Strict mode prevents some silent failures**

Consider a non-writable property:

```
const employee = {};

Object.defineProperty(employee, "id", {
  value: 101,
  writable: false
});
```

In non-strict code, assigning a new value to this property fails silently.

In strict mode:

```
"use strict";

employee.id = 202;
```

This throws a TypeError.

The property remains `101`.

## **Other strict mode restrictions**

Strict mode also:

- Rejects assignment to undeclared variables.
- Rejects duplicate parameter names.
- Restricts some legacy octal number syntax.
- Prevents certain invalid uses of `delete`.
- Changes plain-function-call `this` behavior.
- Makes some assignment failures throw errors instead of failing silently.

Interview point:

ES modules are strict automatically. You do not need to add `"use strict"` to every module.

# **Part 2: Web Accessibility**

## **What is web accessibility?**

Web accessibility means designing websites so people with different abilities can use them.

This includes people who:

- Use screen readers.
- Navigate with a keyboard.
- Have low vision.
- Have difficulty distinguishing colors.
- Cannot use a mouse.
- Have temporary or permanent motor limitations.

Accessibility is often abbreviated as a11y.

The number 11 represents the eleven letters between "a" and "y".

## **Use semantic HTML**

Semantic HTML uses elements according to their meaning.

Consider this:

```
<div onclick="saveEmployee()">
  Save Employee
</div>
```

It looks like a button, but it does not automatically behave like a real button.

A better version:

```
<button type="button" onclick="saveEmployee()">
  Save Employee
</button>
```

Why is the button better?

- It supports keyboard interaction.
- It has built-in button behavior.
- Screen readers identify it as a button.
- It supports standard focus behavior.

Other important semantic elements:

| Element     | Purpose                      |
| ----------- | ---------------------------- |
| `<header>`  | Introductory content         |
| `<nav>`     | Navigation links             |
| `<main>`    | Main page content            |
| `<section>` | Thematic content section     |
| `<article>` | Independent content          |
| `<aside>`   | Related or secondary content |
| `<footer>`  | Footer content               |
| `<button>`  | Interactive action           |
| `<form>`    | User input form              |

Prefer meaningful HTML elements over using `<div>` for everything.

## **Headings should follow a logical structure**

Example:

```
<h1>Employee Management</h1>

<h2>Employee Details</h2>

<h3>Personal Information</h3>

<h3>Job Information</h3>

<h2>Employee List</h2>
```

Why?

Screen readers use headings to help users navigate the page.

Use headings based on content hierarchy, not merely to change font size.

A page usually has one main `<h1>`, though HTML does not impose a strict one-h1 rule.

## **Accessible forms and labels**

Consider:

```
<input type="text" placeholder="Enter employee name">
```

The placeholder is not a proper replacement for a label.

Use:

```
<label for="employee-name">
  Employee Name
</label>

<input
  id="employee-name"
  type="text"
  placeholder="Enter employee name"
/>
```

The `for` attribute connects the label to the input's `id`.

Benefits:

- Screen readers can identify the field.
- Clicking the label focuses the input.
- Users understand what information the field requires.

## **Keyboard navigation**

Some users navigate websites without a mouse.

They use keys such as:

- Tab: Move to the next focusable element.
- Shift + Tab: Move to the previous focusable element.
- Enter: Activate a link or button.
- Space: Activate a button or toggle a checkbox.
- Arrow keys: Navigate certain controls and menus.

Example:

```
<button type="button">Save</button>
<button type="button">Cancel</button>
```

Both buttons are keyboard accessible by default.

But this is not automatically keyboard accessible:

```
<div onclick="saveEmployee()">
  Save
</div>
```

Do not create interactive elements using ordinary `<div>` elements unless you also implement all required keyboard and accessibility behavior. Prefer native controls.

## **What is focus?**

Focus identifies the element currently receiving keyboard interaction.

You can inspect focus using:

```
document.activeElement;
```

You can move focus using:

```
document.querySelector("#employee-name").focus();
```

This is useful after form submission when validation fails.

For example, focus the first invalid field so the user knows where to correct the information.

Do not remove the browser's focus outline without providing a clear replacement.

## **What is ARIA?**

ARIA stands for Accessible Rich Internet Applications.

It provides additional accessibility information for elements when native HTML alone does not communicate enough.

Example:

```
<button
  type="button"
  aria-label="Close employee dialog"
>
  X
</button>
```

The accessible name is "Close employee dialog".

Other useful ARIA attributes:

| Attribute          | Purpose                                            |
| ------------------ | -------------------------------------------------- |
| `aria-label`       | Provides an accessible name                        |
| `aria-labelledby`  | References another element for the accessible name |
| `aria-describedby` | References descriptive text                        |
| `aria-expanded`    | Indicates expanded or collapsed state              |
| `aria-hidden`      | Hides content from the accessibility tree          |
| `aria-live`        | Announces dynamic content updates                  |

Example of an error message:

```
<label for="email">Email</label>

<input
  id="email"
  type="email"
  aria-describedby="email-error"
/>

<p id="email-error">
  Enter a valid email address.
</p>
```

The input is associated with the error description.

Important rule:

Use native semantic HTML first. ARIA supplements HTML. It does not automatically add keyboard behavior or make an inaccessible control accessible.

## **Images and alternative text**

Images need appropriate alternative text.

Example:

```
<img
  src="employee-profile.jpg"
  alt="Employee profile"
/>
```

The `alt` text describes the image for users who cannot see it.

For decorative images:

```
<img src="decoration.svg" alt="" />
```

An empty alt tells assistive technology to ignore the decorative image.

Do not write unnecessary descriptions for decorative images.

## **Color contrast and reduced motion**

Text should have sufficient contrast against its background.

WCAG 2.2 AA generally requires:

- At least 4.5:1 contrast for normal text.
- At least 3:1 for large text.
- At least 3:1 for meaningful UI components and graphical objects.

Do not communicate status through color alone.

For example, an error field should use a message or icon as well as a red border.

Some users prefer reduced motion.

You can respect this preference using:

```
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

This is a simplified approach. Review essential animations and interactions so they remain understandable.

# **Part 3: Form Validation**

## **What is form validation?**

Form validation checks whether user input meets the application's requirements.

Suppose your Employee Management System has these fields:

- Employee name.
- Email.
- Age.
- Salary.

You should validate these fields before submitting the form.

There are two major types:

1. Client-side validation.
2. Server-side validation.

### **Client-side validation**

Runs in the browser.

It improves the user experience by identifying mistakes before submission.

### **Server-side validation**

Runs on the backend.

It protects the application because users can bypass browser validation.

Important:

Never trust frontend validation alone. The backend must validate incoming data independently.

## **HTML built-in validation**

HTML provides validation attributes.

| Attribute      | Purpose                       |
| -------------- | ----------------------------- |
| `required`     | Field must not be empty       |
| `type="email"` | Checks email format           |
| `min`          | Minimum numeric value         |
| `max`          | Maximum numeric value         |
| `minlength`    | Minimum text length           |
| `maxlength`    | Maximum text length           |
| `pattern`      | Regular expression constraint |
| `step`         | Allowed numeric increments    |

Example:

```
<form>
  <label for="name">Employee Name</label>

  <input
    id="name"
    type="text"
    required
    minlength="3"
    maxlength="50"
  />

  <label for="email">Email</label>

  <input
    id="email"
    type="email"
    required
  />

  <label for="age">Age</label>

  <input
    id="age"
    type="number"
    min="18"
    max="60"
    required
  />

  <button type="submit">Save</button>
</form>
```

The browser checks these constraints when the form is submitted.

## **JavaScript validation methods**

The browser provides methods to check form validity.

### `checkValidity()`

Returns `true` if the element or form satisfies its validation constraints.

```
const form = document.querySelector("form");

console.log(form.checkValidity());
```

### `reportValidity()`

Checks validity and asks the browser to display validation feedback.

```
form.reportValidity();
```

### `setCustomValidity()`

Sets a custom validation error message.

```
const ageInput = document.querySelector("#age");

ageInput.setCustomValidity(
  "Age must be at least 18"
);
```

Important:

An empty string clears the custom error.

```
ageInput.setCustomValidity("");
```

If you leave the custom message in place, the field remains invalid even after the user changes the value.

## **Practical employee form validation**

Let's build a small form.

## **Employee Registration**

Employee name

Email address

Age

Monthly salary (₹)

Submit employee

Now let's understand how you would write this using ordinary JavaScript and HTML.

```
<form id="employee-form">
  <label for="employee-name">Name</label>
  <input
    id="employee-name"
    name="name"
    required
    minlength="3"
  />

  <label for="employee-email">Email</label>
  <input
    id="employee-email"
    name="email"
    type="email"
    required
  />

  <button type="submit">Save Employee</button>
</form>
```

JavaScript:

```
const form = document.querySelector("#employee-form");

form.addEventListener("submit", function (event) {
  event.preventDefault();

  if (!form.checkValidity()) {
    form.reportValidity();
    return;
  }

  const formData = new FormData(form);

  const employee = {
    name: formData.get("name"),
    email: formData.get("email")
  };

  console.log(employee);
});
```

Understand the sequence:

1. The user submits the form.
2. The `submit` event fires.
3. `preventDefault()` prevents the browser's normal form submission.
4. `checkValidity()` checks all form constraints.
5. `reportValidity()` displays browser validation feedback if needed.
6. `FormData` collects the form values.
7. You prepare the employee object.
8. You send it to the backend after validation.

## **Input event vs change event**

These events are useful when validating forms.

`input` fires whenever the value changes through user input.

`change` fires when the value is committed. Its exact timing depends on the input type.

Example:

```
const nameInput = document.querySelector("#employee-name");

nameInput.addEventListener("input", function () {
  console.log("Current value:", this.value);
});

nameInput.addEventListener("change", function () {
  console.log("Committed value:", this.value);
});
```

Use `input` for immediate feedback while the user types.

Use `change` when you need to react after a value has been committed.

## **What is FormData?**

`FormData` collects values from form controls.

Example:

```
const form = document.querySelector("#employee-form");

const formData = new FormData(form);

console.log(formData.get("name"));
console.log(formData.get("email"));
```

You can also iterate through the entries:

```
for (const [key, value] of formData.entries()) {
  console.log(key, value);
}
```

It is especially useful for file uploads and sending multipart form data.

When sending `FormData` using `fetch()`, do not manually set the `Content-Type` header. The browser must add the multipart boundary.

Example:

```
fetch("/api/employees", {
  method: "POST",
  body: formData
});
```

## **Form validation in Vue**

In Vue, you typically bind form values to reactive state using `v-model`.

Example:

```
<script setup>
import { ref, computed } from "vue";

const name = ref("");
const email = ref("");
const salary = ref("");

const isNameValid = computed(() => {
  return name.value.trim().length >= 3;
});

const isEmailValid = computed(() => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value);
});

const isSalaryValid = computed(() => {
  return salary.value !== "" &&
    Number.isFinite(Number(salary.value)) &&
    Number(salary.value) > 0;
});

const isFormValid = computed(() => {
  return isNameValid.value &&
    isEmailValid.value &&
    isSalaryValid.value;
});

function submitForm() {
  if (!isFormValid.value) {
    return;
  }

  console.log({
    name: name.value.trim(),
    email: email.value,
    salary: Number(salary.value)
  });
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <label for="name">Employee Name</label>
    <input id="name" v-model="name" />

    <p v-if="name && !isNameValid">
      Name must contain at least 3 characters.
    </p>

    <label for="email">Email</label>
    <input id="email" type="email" v-model="email" />

    <p v-if="email && !isEmailValid">
      Enter a valid email.
    </p>

    <label for="salary">Salary</label>
    <input id="salary" type="number" v-model="salary" />

    <p v-if="salary && !isSalaryValid">
      Salary must be positive.
    </p>

    <button type="submit" :disabled="!isFormValid">
      Save Employee
    </button>
  </form>
</template>
```

Important Vue concepts used here:

- `ref()` stores reactive values.
- `computed()` derives validation results.
- `v-model` connects input values to state.
- `v-if` conditionally displays errors.
- `@submit.prevent` handles submission and prevents default browser behavior.
- `:disabled` binds the button's disabled state.

# **Interview questions and answers**

### **Q1. What is strict mode?**

Answer:

Strict mode is a restricted JavaScript execution mode. It catches certain mistakes and prevents unsafe behavior, such as accidental assignment to undeclared variables.

### **Q2. Are JavaScript modules automatically strict?**

Answer:

Yes. ES modules execute in strict mode automatically.

### **Q3. What happens to&#x20;**`this`**&#x20;in a regular function call under strict mode?**

Answer:

It remains `undefined` for a plain function call.

### **Q4. What is web accessibility?**

Answer:

It means designing websites so people with different abilities can use them, including people who rely on screen readers or keyboard navigation.

### **Q5. Why should you use a button instead of a clickable div?**

Answer:

A native button provides built-in keyboard interaction, focus behavior and screen-reader semantics.

### **Q6. What is ARIA?**

Answer:

ARIA adds accessibility information to HTML elements, especially for dynamic or custom interfaces. It does not automatically provide keyboard behavior.

### **Q7. Why are labels important in forms?**

Answer:

Labels identify form fields for users and assistive technologies. They also allow users to click the label to focus the input.

### **Q8. What is the difference between client-side and server-side validation?**

Answer:

- Client-side validation improves the user experience.
- Server-side validation protects the application and its data.

You need both.

### **Q9. What is the difference between&#x20;**`checkValidity()`**&#x20;and&#x20;**`reportValidity()`**?**

Answer:

- `checkValidity()` returns whether the input or form is valid.
- `reportValidity()` checks validity and displays browser validation feedback.

### **Q10. What does&#x20;**`setCustomValidity()`**&#x20;do?**

Answer:

It sets a custom validation message. Passing an empty string clears the custom error.

### **Q11. What is the difference between input and change events?**

Answer:

- `input` fires as the user changes the value.
- `change` fires when the value is committed, with timing depending on the control.

### **Q12. What is FormData?**

Answer:

FormData collects values from form controls. It is useful for submitting form data and uploading files.

### **Q13. Should you remove the focus outline from buttons?**

Answer:

No, not without providing a clear alternative. Keyboard users need to see which element has focus.

### **Q14. Does frontend validation protect your backend?**

Answer:

No. Users can bypass frontend validation. The backend must independently validate all incoming data.

# **Lesson 6: URL, URLSearchParams and Intl API**

These APIs help you work with URLs, query parameters, dates, numbers, currencies and different languages.

They are useful in real frontend applications and JavaScript interviews.

# **URL API**

## **What is the URL API?**

The URL API helps you create, read, modify and validate URLs.

Consider this URL:

```
https://example.com:8080/employees/25?department=IT&active=true#details
```

Its parts are:

| Part         | Value                        |
| ------------ | ---------------------------- |
| Protocol     | `https:`                     |
| Hostname     | `example.com`                |
| Port         | `8080`                       |
| Pathname     | `/employees/25`              |
| Query string | `?department=IT&active=true` |
| Hash         | `#details`                   |

You can extract these values using JavaScript.

```
const url = new URL(
  "https://example.com:8080/employees/25?department=IT&active=true#details"
);

console.log(url.protocol);
console.log(url.hostname);
console.log(url.port);
console.log(url.pathname);
console.log(url.search);
console.log(url.hash);
```

Output:

```
https:
example.com
8080
/employees/25
?department=IT&active=true
#details
```

Important properties:

| Property   | Purpose                  |
| ---------- | ------------------------ |
| `href`     | Complete URL             |
| `origin`   | Scheme + hostname + port |
| `protocol` | Protocol                 |
| `hostname` | Domain name              |
| `port`     | Port number              |
| `pathname` | Path                     |
| `search`   | Query string             |
| `hash`     | Fragment identifier      |
| `username` | URL username             |
| `password` | URL password             |

## **Creating and modifying URLs**

You do not need to concatenate URL strings manually.

Example:

```
const url = new URL("https://example.com/employees");

url.pathname = "/employees/25";
url.search = "?department=IT";
url.hash = "details";

console.log(url.href);
```

Output:

```
https://example.com/employees/25?department=IT#details
```

You can also change individual properties:

```
url.hostname = "api.example.com";
url.protocol = "https:";
```

The URL object updates its serialized URL accordingly.

## **Relative URLs**

A relative URL needs a base URL.

```
const url = new URL(
  "/employees/25",
  "https://example.com"
);

console.log(url.href);
```

Output:

```
https://example.com/employees/25
```

Without a base URL:

```
new URL("/employees/25");
```

This throws a TypeError because the relative URL has no base.

In browser code, you often use:

```
const url = new URL("/employees", window.location.origin);
```

This builds a URL using the current page's origin.

## **URLSearchParams**

`URLSearchParams` is used to work with query parameters.

Consider:

```
https://example.com/employees?department=IT&active=true
```

You want to extract `department` and `active`.

```
const params = new URLSearchParams(
  "department=IT&active=true"
);

console.log(params.get("department"));
console.log(params.get("active"));
```

Output:

```
IT
true
```

Notice that query parameter values are strings. The value `"true"` is not the Boolean `true`.

### **Important URLSearchParams methods**

| Method       | Purpose                                 |
| ------------ | --------------------------------------- |
| `get()`      | Gets the first matching value           |
| `getAll()`   | Gets all values for a key               |
| `set()`      | Sets a value, replacing existing values |
| `append()`   | Adds another value                      |
| `has()`      | Checks whether a key exists             |
| `delete()`   | Removes a parameter                     |
| `keys()`     | Iterates over parameter names           |
| `values()`   | Iterates over values                    |
| `entries()`  | Iterates over key-value pairs           |
| `toString()` | Converts parameters into a query string |

### **Add and update query parameters**

```
const params = new URLSearchParams();

params.set("department", "IT");
params.set("active", "true");

console.log(params.toString());
```

Output:

```
department=IT&active=true
```

Add another parameter:

```
params.append("role", "Developer");
```

Update an existing parameter:

```
params.set("department", "HR");
```

Remove a parameter:

```
params.delete("active");
```

Check whether a parameter exists:

```
console.log(params.has("role")); // true
```

### **Duplicate query parameters**

Consider:

```
?skill=Vue&skill=JavaScript&skill=React
```

Use `getAll()`:

```
const params = new URLSearchParams(
  "skill=Vue&skill=JavaScript&skill=React"
);

console.log(params.get("skill"));
console.log(params.getAll("skill"));
```

Output:

```
Vue
["Vue", "JavaScript", "React"]
```

Important:

- `get()` returns the first matching value.
- `getAll()` returns every matching value.
- `set()` replaces all existing values for the key.
- `append()` adds another value.

### **Build an API URL safely**

Suppose your Employee Management System has search, department and page filters.

Instead of manually concatenating strings:

```
const url = new URL("/api/employees", window.location.origin);

url.searchParams.set("search", "Ravi Kumar");
url.searchParams.set("department", "IT");
url.searchParams.set("page", "2");

console.log(url.href);
```

The browser handles URL encoding.

This is important when values contain spaces, symbols or special characters.

Example:

```
const params = new URLSearchParams();

params.set("search", "Ravi & Kumar");

console.log(params.toString());
```

Output:

```
search=Ravi+%26+Kumar
```

The `&` inside the value is encoded as `%26`, so it does not get mistaken for a parameter separator.

### **URLSearchParams with Fetch**

```
async function searchEmployees(search, department) {
  const url = new URL(
    "/api/employees",
    window.location.origin
  );

  url.searchParams.set("search", search);
  url.searchParams.set("department", department);

  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}

searchEmployees("Ravi Kumar", "IT");
```

This is cleaner and safer than manually building a query string.

# **Intl API**

## **What is the Intl API?**

`Intl` stands for Internationalization.

It provides language-sensitive formatting and comparison.

Different countries use different conventions for:

- Dates.
- Times.
- Numbers.
- Currencies.
- Decimal separators.
- Thousands separators.
- Sorting text.

Example:

The number 1234567.89 might appear as:

```
India:       12,34,567.89
US:          1,234,567.89
Germany:     1.234.567,89
```

The `Intl` API handles these differences.

## **Intl.NumberFormat**

This formats numbers according to a locale.

```
const number = 1234567.89;

const india = new Intl.NumberFormat("en-IN");
const usa = new Intl.NumberFormat("en-US");
const germany = new Intl.NumberFormat("de-DE");

console.log(india.format(number));
console.log(usa.format(number));
console.log(germany.format(number));
```

Output:

```
12,34,567.89
1,234,567.89
1.234.567,89
```

A locale determines formatting conventions.

Examples:

- `en-IN`: English, India.
- `en-US`: English, United States.
- `de-DE`: German, Germany.
- `ja-JP`: Japanese, Japan.

## **Currency formatting**

This is useful for displaying employee salaries, product prices and invoices.

```
const salary = 75000;

const formatter = new Intl.NumberFormat("en-IN", {
  style: "currency",
  currency: "INR"
});

console.log(formatter.format(salary));
```

Output:

```
₹75,000.00
```

You can configure decimal places:

```
const formatter = new Intl.NumberFormat("en-IN", {
  style: "currency",
  currency: "INR",
  maximumFractionDigits: 0
});

console.log(formatter.format(75000));
```

Output:

```
₹75,000
```

US dollars:

```
const formatter = new Intl.NumberFormat("en-US", {
  style: "currency",
  currency: "USD"
});

console.log(formatter.format(75000));
```

Output:

```
$75,000.00
```

The same number receives different formatting based on the locale and currency.

## **Percentage formatting**

```
const formatter = new Intl.NumberFormat("en-IN", {
  style: "percent"
});

console.log(formatter.format(0.25));
```

Output:

```
25%
```

Why?

The percentage formatter multiplies the value by 100 and adds the percentage symbol.

Example:

```
formatter.format(0.85); // 85%
```

## **Intl.DateTimeFormat**

Different countries display dates differently.

Example date:

```
const date = new Date("2026-12-03T10:30:00Z");
```

Format it for different locales:

```
const india = new Intl.DateTimeFormat("en-IN");
const usa = new Intl.DateTimeFormat("en-US");
const japan = new Intl.DateTimeFormat("ja-JP");

console.log(india.format(date));
console.log(usa.format(date));
console.log(japan.format(date));
```

The output follows each locale's date conventions.

You can control the format.

```
const formatter = new Intl.DateTimeFormat("en-IN", {
  day: "2-digit",
  month: "long",
  year: "numeric"
});

console.log(formatter.format(date));
```

Possible output:

```
03 December 2026
```

### **Formatting time**

```
const date = new Date();

const formatter = new Intl.DateTimeFormat("en-IN", {
  hour: "2-digit",
  minute: "2-digit",
  second: "2-digit",
  hour12: true
});

console.log(formatter.format(date));
```

You can also specify a time zone:

```
const formatter = new Intl.DateTimeFormat("en-IN", {
  dateStyle: "full",
  timeStyle: "long",
  timeZone: "Asia/Kolkata"
});

console.log(formatter.format(new Date()));
```

Important:

The `Date` object stores a timestamp. `Intl.DateTimeFormat` controls how you display it in a locale and time zone.

### **Intl.RelativeTimeFormat**

This formats relative time.

Examples:

```
2 days ago
in 3 months
yesterday
tomorrow
```

JavaScript:

```
const formatter = new Intl.RelativeTimeFormat("en", {
  numeric: "auto"
});

console.log(formatter.format(-2, "day"));
console.log(formatter.format(3, "month"));
console.log(formatter.format(-1, "day"));
```

Output:

```
2 days ago
in 3 months
yesterday
```

This is useful for activity feeds and notifications.

### **Intl.Collator**

`Intl.Collator` performs locale-sensitive string comparison.

Consider:

```
const names = ["Zara", "Apple", "Mango", "Äpple"];
```

You can sort using:

```
const collator = new Intl.Collator("en");

names.sort(collator.compare);

console.log(names);
```

Why use it?

Different languages have different alphabetic sorting rules. `Intl.Collator` handles locale-specific comparisons better than simple Unicode code-point comparison.

You can configure comparison:

```
const collator = new Intl.Collator("en", {
  sensitivity: "base",
  numeric: true
});

console.log(collator.compare("Employee 2", "Employee 10"));
```

With `numeric: true`, numeric portions are compared numerically.

This helps sort names such as:

```
Employee 1
Employee 2
Employee 10
```

instead of ordinary string ordering.

# **Practical Employee Management Example**

Suppose your employee application needs to:

- Search employees.
- Filter by department.
- Display salaries in Indian currency.
- Display joining dates in a readable format.
- Show when an employee joined.

```
const employee = {
  id: 101,
  name: "Ravi",
  department: "IT",
  salary: 75000,
  joiningDate: new Date("2024-11-15")
};
```

Format the salary:

```
const salaryFormatter = new Intl.NumberFormat("en-IN", {
  style: "currency",
  currency: "INR",
  maximumFractionDigits: 0
});

console.log(salaryFormatter.format(employee.salary));
```

Format the joining date:

```
const dateFormatter = new Intl.DateTimeFormat("en-IN", {
  day: "2-digit",
  month: "short",
  year: "numeric"
});

console.log(dateFormatter.format(employee.joiningDate));
```

Build the search URL:

```
const url = new URL(
  "/api/employees",
  "https://example.com"
);

url.searchParams.set("department", employee.department);
url.searchParams.set("search", employee.name);

console.log(url.href);
```

These APIs help keep frontend code clean, readable and maintainable.

# **Interview Questions and Answers**

### **Q1. What is the difference between URL and URLSearchParams?**

Answer:

- `URL` represents and provides access to the complete URL.
- `URLSearchParams` handles the query parameters inside a URL.

### **Q2. What happens when you create a URL using a relative path without a base?**

Answer:

It throws a TypeError because JavaScript cannot resolve the relative path without a base URL.

### **Q3. What is the difference between&#x20;**`get()`**&#x20;and&#x20;**`getAll()`**?**

Answer:

- `get()` returns the first matching value.
- `getAll()` returns all values for that parameter.

### **Q4. What is the difference between&#x20;**`set()`**&#x20;and&#x20;**`append()`**?**

Answer:

- `set()` replaces existing values for a key.
- `append()` adds another value without removing existing ones.

### **Q5. Why should you use URLSearchParams instead of manual string concatenation?**

Answer:

It handles encoding and query parameter construction, reducing mistakes with spaces, ampersands and special characters.

### **Q6. What is the Intl API?**

Answer:

It is a JavaScript API for language-sensitive formatting and comparison, including dates, numbers, currencies and strings.

### **Q7. How do you format an Indian currency value?**

Answer:

```
const formatter = new Intl.NumberFormat("en-IN", {
  style: "currency",
  currency: "INR"
});

formatter.format(50000);
```

### **Q8. What is the difference between Date and Intl.DateTimeFormat?**

Answer:

- `Date` represents a date and time as a timestamp with date-related operations.
- `Intl.DateTimeFormat` formats a date for a chosen locale and time zone.

### **Q9. What is Intl.RelativeTimeFormat?**

Answer:

It formats relative time expressions such as "2 days ago" and "in 3 months".

### **Q10. Why use Intl.Collator?**

Answer:

It performs language-sensitive string comparisons and sorting. Its numeric option also helps sort values such as Employee 2 before Employee 10.

# **Lesson 7: Proxy and Reflect**

Proxy and Reflect are advanced JavaScript features.

They help you intercept and control operations on objects.

They are also important for understanding Vue 3 reactivity.

# **Proxy**

## **What is a Proxy?**

A Proxy is an object that wraps another object and lets you intercept operations performed on it.

For example, you have an employee object:

```
const employee = {
  name: "Ravi",
  salary: 50000
};

employee.salary = 60000;
```

JavaScript updates the salary directly.

But what if you want to:

- Detect when someone changes the salary.
- Validate the new salary.
- Prevent invalid values.
- Log property access.
- Track which properties your application reads.

You can use a Proxy.

Syntax:

```
const proxy = new Proxy(target, handler);
```

`target` is the original object.

`handler` contains methods called traps. Each trap intercepts a particular operation.

## **The get trap**

The `get` trap intercepts property access.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const handler = {
  get(target, property) {
    console.log(`Accessing ${property}`);

    return target[property];
  }
};

const proxy = new Proxy(employee, handler);

console.log(proxy.name);
console.log(proxy.salary);
```

Output:

```
Accessing name
Ravi

Accessing salary
50000
```

What happened?

1. You accessed `proxy.name`.
2. JavaScript called the `get` trap.
3. The trap received the original object and property name.
4. It returned the property's value.

Notice that you accessed the Proxy, not the original object.

## **The set trap**

The `set` trap intercepts property updates.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const handler = {
  set(target, property, value) {
    console.log(`Updating ${property}`);

    target[property] = value;

    return true;
  }
};

const proxy = new Proxy(employee, handler);

proxy.salary = 60000;

console.log(employee.salary);
```

Output:

```
Updating salary
60000
```

The Proxy intercepted the assignment and updated the original object.

Important:

The `set` trap should return a Boolean.

- `true` means the operation succeeded.
- `false` means the operation failed.

In strict mode, returning `false` from a failed assignment causes a TypeError.

## **Validate data using Proxy**

This is a practical example.

Suppose employee salaries must be greater than zero.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const handler = {
  set(target, property, value) {
    if (property === "salary" && value <= 0) {
      throw new Error("Salary must be greater than zero");
    }

    target[property] = value;
    return true;
  }
};

const proxy = new Proxy(employee, handler);

proxy.salary = 60000;

console.log(proxy.salary);
```

Output:

```
60000
```

Now try:

```
proxy.salary = -1000;
```

It throws:

```
Error: Salary must be greater than zero
```

The original salary remains unchanged.

This is useful for validation at the object-operation level. Real applications should still validate important data at their API or backend boundary.

## **The deleteProperty trap**

This trap intercepts property deletion.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const proxy = new Proxy(employee, {
  deleteProperty(target, property) {
    console.log(`Deleting ${property}`);

    return delete target[property];
  }
});

delete proxy.salary;

console.log(employee);
```

Output:

```
Deleting salary
{ name: "Ravi" }
```

## **The has trap**

The `has` trap intercepts the `in` operator.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const proxy = new Proxy(employee, {
  has(target, property) {
    console.log(`Checking ${property}`);

    return property in target;
  }
});

console.log("name" in proxy);
console.log("age" in proxy);
```

Output:

```
Checking name
true

Checking age
false
```

## **The ownKeys trap**

This trap intercepts operations that request an object's own property keys.

For example:

- `Object.keys()`
- `Object.getOwnPropertyNames()`
- `Reflect.ownKeys()`

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const proxy = new Proxy(employee, {
  ownKeys(target) {
    console.log("Getting keys");

    return Reflect.ownKeys(target);
  }
});

console.log(Object.keys(proxy));
```

Output:

```
Getting keys
["name", "salary"]
```

## **Other important Proxy traps**

| Trap                       | Intercepts                    |
| -------------------------- | ----------------------------- |
| `get`                      | Reading a property            |
| `set`                      | Setting a property            |
| `deleteProperty`           | Deleting a property           |
| `has`                      | The `in` operator             |
| `ownKeys`                  | Getting property keys         |
| `apply`                    | Calling a function            |
| `construct`                | Using `new`                   |
| `getOwnPropertyDescriptor` | Getting a property descriptor |
| `defineProperty`           | Defining a property           |
| `getPrototypeOf`           | Getting the prototype         |
| `setPrototypeOf`           | Setting the prototype         |
| `isExtensible`             | Checking extensibility        |
| `preventExtensions`        | Preventing extensions         |

You do not need to memorize every trap immediately. Understand the common ones first.

# **Reflect API**

## **What is Reflect?**

`Reflect` is a built-in JavaScript object that provides methods for performing common object operations.

For example:

```
const employee = {
  name: "Ravi",
  salary: 50000
};

console.log(Reflect.get(employee, "name"));

Reflect.set(employee, "salary", 60000);

console.log(employee.salary);
```

Output:

```
Ravi
60000
```

Compare ordinary JavaScript operations with Reflect:

| Ordinary operation        | Reflect method                        |
| ------------------------- | ------------------------------------- |
| `obj.name`                | `Reflect.get(obj, "name")`            |
| `obj.name = "Ravi"`       | `Reflect.set(obj, "name", "Ravi")`    |
| `"name" in obj`           | `Reflect.has(obj, "name")`            |
| `delete obj.name`         | `Reflect.deleteProperty(obj, "name")` |
| `Object.keys(obj)`        | `Reflect.ownKeys(obj)`                |
| `Object.defineProperty()` | `Reflect.defineProperty()`            |
| `Object.getPrototypeOf()` | `Reflect.getPrototypeOf()`            |
| `Object.setPrototypeOf()` | `Reflect.setPrototypeOf()`            |

One important difference:

`Reflect.ownKeys()` returns all own string and Symbol keys. `Object.keys()` returns only enumerable own string keys.

## **Why use Reflect inside Proxy?**

Consider this Proxy:

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const proxy = new Proxy(employee, {
  get(target, property) {
    console.log(`Reading ${property}`);

    return target[property];
  },

  set(target, property, value) {
    console.log(`Updating ${property}`);

    target[property] = value;
    return true;
  }
});
```

This works.

But JavaScript provides Reflect methods to perform the original operation more consistently.

Improved version:

```
const proxy = new Proxy(employee, {
  get(target, property, receiver) {
    console.log(`Reading ${property}`);

    return Reflect.get(target, property, receiver);
  },

  set(target, property, value, receiver) {
    console.log(`Updating ${property}`);

    return Reflect.set(target, property, value, receiver);
  }
});
```

Here:

- Proxy intercepts the operation.
- Reflect performs the underlying operation.
- The handler can add its own logic before or after it.

`receiver` is usually the Proxy through which the property access or assignment happened. It matters for getters, setters and inheritance.

## **Reflect.set returns a Boolean**

```
const employee = {
  salary: 50000
};

const result = Reflect.set(employee, "salary", 60000);

console.log(result);
console.log(employee.salary);
```

Output:

```
true
60000
```

If the operation fails, `Reflect.set()` returns `false` instead of throwing solely because the assignment failed.

This differs from ordinary assignment in strict mode, which throws when an assignment fails.

# **Proxy and Vue 3 Reactivity**

This is the most important connection for your Vue development work.

## **How does Vue 3 detect changes?**

Consider a Vue component:

```
import { reactive } from "vue";

const employee = reactive({
  name: "Ravi",
  salary: 50000
});
```

When you change the salary:

```
employee.salary = 60000;
```

Vue needs to detect the change and update the relevant parts of the UI.

Vue 3 uses JavaScript Proxies for reactive objects.

At a simplified level, it works like this:

**1. Component reads a property**

`employee.salary`

**2. Proxy get trap runs**

Vue tracks the property as a dependency.

**3. You update the property**

`employee.salary = 60000`

**4. Proxy set trap runs**

Vue triggers effects that depend on the changed property.

**5. Vue schedules the necessary UI update**

This is a simplified explanation of Vue's dependency tracking. Vue also handles effects, scheduling, nested objects and other details.

## **A simplified reactive system using Proxy**

Let's build a small example to understand the basic idea.

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const reactiveEmployee = new Proxy(employee, {
  get(target, property, receiver) {
    console.log(`Tracking: ${property}`);

    return Reflect.get(target, property, receiver);
  },

  set(target, property, value, receiver) {
    const result = Reflect.set(
      target,
      property,
      value,
      receiver
    );

    console.log(`Changed: ${property}`);

    return result;
  }
});

console.log(reactiveEmployee.salary);

reactiveEmployee.salary = 60000;
```

Output:

```
Tracking: salary
50000

Changed: salary
```

This demonstrates how a Proxy detects reads and writes.

It does not yet implement Vue's full reactivity system. A real reactive system also needs to store which effects depend on which properties and rerun those effects when relevant properties change.

# **Important Limitations**

## **Proxy limitations**

Keep these points in mind:

1\. A Proxy does not automatically intercept operations performed directly on the original target.

```
const employee = { salary: 50000 };

const proxy = new Proxy(employee, {
  set(target, property, value) {
    console.log("Changed");
    return Reflect.set(target, property, value);
  }
});

employee.salary = 60000; // No Proxy trap runs.

proxy.salary = 70000;    // Proxy trap runs.
```

2\. A Proxy is not the same object as its target.

```
console.log(proxy === employee); // false
```

3. Some built-in objects have internal behavior that makes naive Proxy wrapping problematic. For example, methods on a proxied `Map` or `Date` might fail because they expect the original object as their receiver.
4. Proxy traps must obey JavaScript's invariants. For example, a Proxy cannot report a different value for a non-configurable, non-writable own data property.

# **Interview Questions and Answers**

### **Q1. What is a Proxy in JavaScript?**

Answer:

A Proxy wraps an object and intercepts operations such as reading, writing, deleting and checking properties.

### **Q2. What is a handler?**

Answer:

A handler is an object containing traps. These traps define what happens when an operation is performed on the Proxy.

### **Q3. What are get and set traps?**

Answer:

- `get` intercepts property reads.
- `set` intercepts property assignments.

### **Q4. What is Reflect?**

Answer:

Reflect is a built-in object that provides methods for performing JavaScript object operations. It is often used inside Proxy traps to perform the original operation.

### **Q5. What is the difference between Proxy and Reflect?**

Answer:

- Proxy intercepts operations.
- Reflect performs operations through standard methods.

### **Q6. How does Vue 3 use Proxy?**

Answer:

Vue 3 uses Proxies to intercept property reads and writes on reactive objects.

It tracks dependencies when properties are read and triggers relevant effects when properties change.

### **Q7. Does changing the original target trigger a Proxy trap?**

Answer:

No. The operation must go through the Proxy.

### **Q8. Is a Proxy equal to its target?**

Answer:

No. A Proxy and its target are separate objects.

### **Q9. What does Reflect.set return?**

Answer:

It returns a Boolean indicating whether the assignment succeeded.

### **Q10. Why is Reflect useful inside Proxy traps?**

Answer:

It performs the original operation while preserving important JavaScript behavior, including the receiver used by getters and setters.

# **Practical Coding Problem**

### **Problem: Create a validated employee object**

Requirements:

- Employee name must be a string.
- Salary must be a positive number.
- Reject invalid assignments.
- Log successful updates.

Solution:

```
const employee = {
  name: "Ravi",
  salary: 50000
};

const validatedEmployee = new Proxy(employee, {
  set(target, property, value, receiver) {
    if (property === "name" && typeof value !== "string") {
      throw new TypeError("Name must be a string");
    }

    if (
      property === "salary" &&
      (typeof value !== "number" || value <= 0)
    ) {
      throw new TypeError("Salary must be a positive number");
    }

    const success = Reflect.set(
      target,
      property,
      value,
      receiver
    );

    if (success) {
      console.log(`${String(property)} updated successfully`);
    }

    return success;
  }
});

validatedEmployee.name = "Arun";
validatedEmployee.salary = 65000;

console.log(validatedEmployee);
```

Output:

```
name updated successfully
salary updated successfully

{
  name: "Arun",
  salary: 65000
}
```

Try an invalid assignment:

```
validatedEmployee.salary = -5000;
```

It throws a TypeError and leaves the previous salary unchanged.

# **File API and FormData**

Frontend applications often need to handle files.

Examples:

- Uploading an employee profile photo.
- Uploading a resume.
- Importing employee records from CSV or Excel.
- Previewing an image before uploading.
- Sending documents to a backend API.

JavaScript provides the File API and FormData for these tasks.

# **File API**

## **What is the File API?**

The File API lets JavaScript access files selected by users.

A browser does not allow websites to freely read files from your computer. The user must grant access, usually by selecting files through an HTML file input or dropping them into a page.

Example:

```
<input type="file" id="fileInput">
```

This displays a file selection control.

JavaScript:

```
const input = document.getElementById("fileInput");

input.addEventListener("change", function(event) {
  const file = event.target.files[0];

  console.log(file);
});
```

When you select a file, the `change` event runs.

`event.target.files` contains the selected files as a FileList.

## **What is a File object?**

A File object represents a file selected by the user.

It inherits from Blob.

A File provides properties such as:

| Property       | Purpose                 |
| -------------- | ----------------------- |
| `name`         | File name               |
| `size`         | File size in bytes      |
| `type`         | MIME type               |
| `lastModified` | Last modified timestamp |

Example:

```
const input = document.getElementById("fileInput");

input.addEventListener("change", function(event) {
  const file = event.target.files[0];

  if (!file) return;

  console.log(file.name);
  console.log(file.size);
  console.log(file.type);
  console.log(file.lastModified);
});
```

Suppose you select `resume.pdf`.

Possible output:

```
resume.pdf
102400
application/pdf
1764750000000
```

The size is in bytes. The MIME type identifies the file's media format.

## **What is FileList?**

`FileList` is the collection returned by the file input.

```
const files = input.files;

console.log(files.length);
```

If you select three files, the FileList contains three File objects.

Access them using an index:

```
const firstFile = files[0];
const secondFile = files[1];
```

Or iterate:

```
for (const file of files) {
  console.log(file.name);
}
```

You can enable multiple file selection:

```
<input type="file" id="fileInput" multiple>
```

## **File input restrictions**

You can use the `accept` attribute to guide the file picker.

Only image types:

```
<input type="file" accept="image/*">
```

PDF files:

```
<input type="file" accept=".pdf">
```

PDF and Word documents:

```
<input type="file" accept=".pdf,.doc,.docx">
```

Important:

`accept` is a file-picker hint, not a security guarantee. Users and browsers can still provide unexpected files. Validate files on the backend too.

# **Reading Files**

## **What is FileReader?**

`FileReader` reads the contents of a File or Blob.

It supports several reading methods:

| Method                 | Purpose                           |
| ---------------------- | --------------------------------- |
| `readAsText()`         | Reads text                        |
| `readAsDataURL()`      | Reads as a Base64 data URL        |
| `readAsArrayBuffer()`  | Reads binary data                 |
| `readAsBinaryString()` | Legacy method, avoid for new code |

### **Example: Read a text file**

```
const input = document.getElementById("fileInput");

input.addEventListener("change", function(event) {
  const file = event.target.files[0];

  if (!file) return;

  const reader = new FileReader();

  reader.onload = function() {
    console.log(reader.result);
  };

  reader.onerror = function() {
    console.error("File reading failed");
  };

  reader.readAsText(file);
});
```

How it works:

1. User selects a file.
2. JavaScript gets the File object.
3. FileReader starts reading it.
4. The `load` event fires when reading finishes.
5. `reader.result` contains the file contents.

FileReader is asynchronous. Your code does not block while the file is being read.

## **Read an image as a Data URL**

A Data URL contains the file's data encoded into a string.

Example:

```
data:image/png;base64,iVBORw0KGgo...
```

JavaScript:

```
const input = document.getElementById("fileInput");

input.addEventListener("change", function(event) {
  const file = event.target.files[0];

  if (!file) return;

  const reader = new FileReader();

  reader.onload = function() {
    const image = document.createElement("img");

    image.src = reader.result;

    document.body.appendChild(image);
  };

  reader.readAsDataURL(file);
});
```

This creates an image preview without uploading the image to a server.

However, Base64 data URLs increase the size of binary data and use additional memory.

For image previews, an object URL is often more efficient.

## **URL.createObjectURL()**

`URL.createObjectURL()` creates a temporary URL representing a File or Blob.

```
const input = document.getElementById("fileInput");

input.addEventListener("change", function(event) {
  const file = event.target.files[0];

  if (!file) return;

  const image = document.createElement("img");

  const imageURL = URL.createObjectURL(file);

  image.src = imageURL;

  document.body.appendChild(image);
});
```

The URL looks similar to:

```
blob:https://example.com/...
```

It points to the selected file's data.

When you no longer need it, release the URL:

```
URL.revokeObjectURL(imageURL);
```

This helps avoid retaining unnecessary resources.

Important distinction:

- `FileReader.readAsDataURL()` reads the file and creates a Base64 data URL.
- `URL.createObjectURL()` creates a temporary reference to the file data.

For image previews, object URLs are often the better choice.

## **Blob**

Blob stands for Binary Large Object.

It represents immutable raw data.

You can create a Blob yourself:

```
const content = "Employee Name: Ravi";

const blob = new Blob([content], {
  type: "text/plain"
});

console.log(blob.size);
console.log(blob.type);
```

Create a downloadable file:

```
const blob = new Blob(
  ["Employee Name: Ravi"],
  { type: "text/plain" }
);

const url = URL.createObjectURL(blob);

const link = document.createElement("a");

link.href = url;
link.download = "employee.txt";
link.click();

URL.revokeObjectURL(url);
```

This creates a downloadable text file in the browser.

# **FormData**

## **What is FormData?**

FormData is used to construct key-value data for sending form information to a server.

It supports strings and files.

Example:

```
const formData = new FormData();

formData.append("name", "Ravi");
formData.append("department", "IT");
formData.append("salary", "50000");
```

Add a file:

```
formData.append("resume", file);
```

Here, `file` is a File object obtained from a file input.

## **Important FormData methods**

| Method      | Purpose                          |
| ----------- | -------------------------------- |
| `append()`  | Adds a value                     |
| `set()`     | Replaces existing values         |
| `get()`     | Gets the first matching value    |
| `getAll()`  | Gets all values                  |
| `has()`     | Checks whether a key exists      |
| `delete()`  | Removes a key                    |
| `entries()` | Iterates through key-value pairs |
| `keys()`    | Iterates through keys            |
| `values()`  | Iterates through values          |

Example:

```
const formData = new FormData();

formData.append("name", "Ravi");
formData.append("skill", "Vue");
formData.append("skill", "JavaScript");

console.log(formData.get("name"));
console.log(formData.getAll("skill"));
console.log(formData.has("name"));
```

Output:

```
Ravi
["Vue", "JavaScript"]
true
```

Remember:

- `append()` adds another value.
- `set()` replaces the existing values for a key.

## **Upload a file using Fetch**

Suppose your Employee Management System has a profile form.

HTML:

```
<form id="employeeForm">
  <input type="text" id="name" placeholder="Employee name">

  <input type="text" id="department" placeholder="Department">

  <input type="file" id="resume">

  <button type="submit">Save Employee</button>
</form>
```

JavaScript:

```
const form = document.getElementById("employeeForm");

form.addEventListener("submit", async function(event) {
  event.preventDefault();

  const name = document.getElementById("name").value;
  const department = document.getElementById("department").value;
  const file = document.getElementById("resume").files[0];

  const formData = new FormData();

  formData.append("name", name);
  formData.append("department", department);

  if (file) {
    formData.append("resume", file);
  }

  try {
    const response = await fetch("/api/employees", {
      method: "POST",
      body: formData
    });

    if (!response.ok) {
      throw new Error(`Upload failed: ${response.status}`);
    }

    const result = await response.json();

    console.log("Employee saved:", result);
  } catch (error) {
    console.error(error);
  }
});
```

Important: Do not manually set the `Content-Type` header to `multipart/form-data` when sending FormData with Fetch.

The browser must add the multipart boundary. It sets the correct header automatically.

# **FormData vs JSON**

## **When should you use FormData or JSON?**

| Feature              | JSON                                  | FormData              |
| -------------------- | ------------------------------------- | --------------------- |
| Text values          | Yes                                   | Yes                   |
| Nested objects       | Yes                                   | Not directly          |
| File upload          | Requires encoding or another approach | Built-in File support |
| Typical content type | `application/json`                    | `multipart/form-data` |
| Common use           | API data                              | Forms with files      |

Example JSON:

```
const employee = {
  name: "Ravi",
  department: "IT",
  salary: 50000
};

fetch("/api/employees", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(employee)
});
```

Example FormData:

```
const formData = new FormData();

formData.append("name", "Ravi");
formData.append("department", "IT");
formData.append("resume", file);

fetch("/api/employees", {
  method: "POST",
  body: formData
});
```

Use JSON for ordinary structured data. Use FormData when sending files with form fields.

# **File Validation and Security**

## **Validate file size**

Suppose your application accepts files up to 2 MB.

```
const MAX_SIZE = 2 * 1024 * 1024;

function validateFileSize(file) {
  if (file.size > MAX_SIZE) {
    throw new Error("File size must not exceed 2 MB");
  }

  return true;
}
```

Why multiply by 1024 twice?

- 1 KB = 1024 bytes.
- 1 MB = 1024 KB.
- 2 MB = 2 × 1024 × 1024 bytes.

## **Validate file type**

Suppose you only accept JPEG and PNG images.

```
function validateFileType(file) {
  const allowedTypes = [
    "image/jpeg",
    "image/png"
  ];

  if (!allowedTypes.includes(file.type)) {
    throw new Error("Only JPEG and PNG images are allowed");
  }

  return true;
}
```

Combine both checks:

```
function validateImage(file) {
  if (!file) {
    throw new Error("Please select an image");
  }

  validateFileSize(file);
  validateFileType(file);

  return true;
}
```

Security warning:

`file.type` is supplied by the browser and is not a trustworthy security boundary. The backend must independently validate the actual file content, enforce size limits and apply safe storage rules.

For uploaded files, the backend should also consider:

- Randomized server-side filenames.
- File signature or magic-byte validation.
- Malware scanning where appropriate.
- Storage outside executable web directories.
- Access control.
- Safe download headers.

# **Modern File API**

## **Blob.text()**

For reading text files, modern browsers provide a simpler option.

```
async function readTextFile(file) {
  const text = await file.text();

  console.log(text);
}
```

This avoids the event-based FileReader code.

## **Blob.arrayBuffer()**

For binary data:

```
async function readBinaryFile(file) {
  const buffer = await file.arrayBuffer();

  console.log(buffer);
}
```

This is useful when working with binary formats, file processing or APIs that need an ArrayBuffer.

## **Drag and Drop Files**

You can allow users to drag files into a page.

HTML:

```
<div id="dropZone">
  Drop your files here
</div>
```

JavaScript:

```
const dropZone = document.getElementById("dropZone");

dropZone.addEventListener("dragover", function(event) {
  event.preventDefault();
});

dropZone.addEventListener("drop", function(event) {
  event.preventDefault();

  const files = event.dataTransfer.files;

  for (const file of files) {
    console.log(file.name);
  }
});
```

Why call `preventDefault()`?

The browser's default drop behavior might open the file or navigate away from the page. Preventing the default allows your application to handle the drop.

For a production drop zone, also provide keyboard-accessible file selection and clear feedback for invalid files.

# **Vue 3 Practical Example**

Here is how you might preview an employee profile image in Vue 3.

```
<script setup>
import { ref, onUnmounted } from "vue";

const selectedFile = ref(null);
const previewUrl = ref("");

function handleFileChange(event) {
  const file = event.target.files[0];

  if (!file) return;

  if (!file.type.startsWith("image/")) {
    alert("Please select an image");
    return;
  }

  if (file.size > 2 * 1024 * 1024) {
    alert("Image must be below 2 MB");
    return;
  }

  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value);
  }

  selectedFile.value = file;
  previewUrl.value = URL.createObjectURL(file);
}

async function uploadImage() {
  if (!selectedFile.value) return;

  const formData = new FormData();

  formData.append("profileImage", selectedFile.value);

  const response = await fetch("/api/employees/profile-image", {
    method: "POST",
    body: formData
  });

  if (!response.ok) {
    throw new Error("Image upload failed");
  }
}

onUnmounted(() => {
  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value);
  }
});
</script>

<template>
  <div>
    <input
      type="file"
      accept="image/*"
      @change="handleFileChange"
    />

    <img
      v-if="previewUrl"
      :src="previewUrl"
      alt="Employee profile preview"
      width="150"
    />

    <button @click="uploadImage">
      Upload Image
    </button>
  </div>
</template>
```

Notice the connection to earlier Vue lessons:

- `ref()` stores reactive state.
- `@change` handles file selection.
- `v-if` controls preview visibility.
- `onUnmounted()` releases the temporary URL.
- FormData sends the file to the backend.

# **Interview Questions and Answers**

### **Q1. What is the difference between File and Blob?**

Answer:

Blob represents immutable raw data.

File extends Blob and adds file-related information such as its name and last-modified time.

### **Q2. What does&#x20;**`input.files`**&#x20;return?**

Answer:

It returns a FileList containing the selected File objects.

### **Q3. What is FileReader?**

Answer:

FileReader asynchronously reads the contents of File and Blob objects.

### **Q4. What is the difference between readAsDataURL and URL.createObjectURL?**

Answer:

- `readAsDataURL()` reads the file and produces a Base64 data URL.
- `createObjectURL()` creates a temporary URL referencing the file data.

Object URLs are often more efficient for previews.

### **Q5. What is FormData?**

Answer:

FormData stores key-value pairs and supports sending files with ordinary form fields.

### **Q6. Why should you not manually set Content-Type when sending FormData?**

Answer:

The browser must generate the multipart boundary and include it in the Content-Type header. Setting the header manually often results in an invalid request.

### **Q7. What is the difference between append and set?**

Answer:

`append()` adds another value. `set()` replaces existing values for that key.

### **Q8. How do you validate file size?**

Answer:

Check the File object's `size` property, which is measured in bytes.

### **Q9. Is the accept attribute sufficient for file security?**

Answer:

No. It only guides the file picker. The backend must validate the uploaded file independently.

### **Q10. Why should you revoke an object URL?**

Answer:

To release the temporary resource when the preview is no longer needed.

# **Coding Problems with Answers**

### **Problem 1: Display the names of all selected files.**

Solution:

```
function displayFileNames(files) {
  return Array.from(files).map(file => file.name);
}
```

Explanation:

- `FileList` is converted into an array.
- `map()` extracts each file's name.
- The result is an array of filenames.

### **Problem 2: Calculate the total size of selected files.**

Solution:

```
function getTotalFileSize(files) {
  return Array.from(files).reduce(
    (total, file) => total + file.size,
    0
  );
}
```

Explanation:

`reduce()` adds the size of each file and returns the total number of bytes.

### **Problem 3: Accept only PDF files below 5 MB.**

Solution:

```
function validateResume(file) {
  const maxSize = 5 * 1024 * 1024;

  if (!file) {
    return false;
  }

  if (file.type !== "application/pdf") {
    return false;
  }

  if (file.size > maxSize) {
    return false;
  }

  return true;
}
```

This is client-side validation. The backend must repeat the checks and inspect the actual file content.

# **Lesson 9: WebSockets and Server-Sent Events**

Most websites use HTTP request-response communication.

For example:

1. Your frontend sends a request.
2. The server processes it.
3. The server sends a response.
4. The communication for that request finishes.

But what if your application needs continuous updates?

Examples:

- Chat applications.
- Live notifications.
- Stock price updates.
- Employee activity dashboards.
- Live order tracking.
- Multiplayer games.

WebSockets and Server-Sent Events help build these features.

# **Understand the communication models**

## **Traditional HTTP communication**

Suppose your employee dashboard displays the number of active employees.

Your frontend requests:

```
const response = await fetch("/api/employees/active-count");
const data = await response.json();

console.log(data.count);
```

The server returns:

```
{
  "count": 25
}
```

But if the count changes to 26, your frontend does not automatically know.

It needs another request.

This is where real-time communication becomes useful.

## **2. Polling**

Polling means repeatedly asking the server for updates.

```
async function getEmployeeCount() {
  const response = await fetch("/api/employees/active-count");

  if (!response.ok) {
    throw new Error("Request failed");
  }

  const data = await response.json();

  console.log(data.count);
}

setInterval(getEmployeeCount, 5000);
```

The frontend asks the server every five seconds.

**Polling**

Frontend

Request

Server

Response

Frontend

Repeats every five seconds.

Advantages:

- Simple to implement.
- Works with ordinary HTTP APIs.
- Easy to understand and debug.

Disadvantages:

- Repeated requests even when nothing changes.
- Updates arrive only at the next polling interval.
- Creates unnecessary network traffic.

You can also use long polling, where the server holds a request open until an update is available or a timeout occurs. It reduces some unnecessary requests but still uses HTTP request-response cycles.

# **WebSockets**

## **What is WebSocket?**

WebSocket is a communication protocol that provides a persistent, two-way connection between a client and a server.

Two-way communication means:

- The client sends messages to the server.
- The server sends messages to the client.
- Both sides communicate over the same connection.

Unlike ordinary HTTP request-response communication, the server does not need to wait for a new client request before sending a WebSocket message.

**WebSocket communication**

**Frontend**

**Server**

Client message

Server message

Both sides send messages whenever needed.

Common use cases:

- Live chat.
- Multiplayer games.
- Collaborative editing.
- Real-time dashboards.
- Live trading applications.

## **How does a WebSocket connection start?**

A WebSocket connection normally begins with an HTTP handshake.

The browser sends an HTTP request containing an upgrade request.

The server accepts the upgrade and responds with:

```
101 Switching Protocols
```

The connection then switches to the WebSocket protocol.

After the handshake, both sides exchange WebSocket frames over the persistent connection.

Important:

- `ws://` is the WebSocket scheme.
- `wss://` is the secure WebSocket scheme.
- `wss://` uses TLS encryption.

## **Create a WebSocket connection**

JavaScript provides the built-in `WebSocket` API.

```
const socket = new WebSocket("wss://example.com/chat");
```

This starts connecting to the server.

The browser provides several WebSocket events.

| Event     | Meaning                |
| --------- | ---------------------- |
| `open`    | Connection established |
| `message` | Message received       |
| `error`   | Error occurred         |
| `close`   | Connection closed      |

Example:

```
const socket = new WebSocket("wss://example.com/chat");

socket.addEventListener("open", () => {
  console.log("Connected to server");
});

socket.addEventListener("message", (event) => {
  console.log("Received:", event.data);
});

socket.addEventListener("error", (event) => {
  console.error("WebSocket error:", event);
});

socket.addEventListener("close", (event) => {
  console.log("Connection closed:", event.code);
});
```

## **Send messages to the server**

Use `send()`.

```
const socket = new WebSocket("wss://example.com/chat");

socket.addEventListener("open", () => {
  socket.send("Hello Server");
});
```

You should send messages only when the connection is open.

Check:

```
if (socket.readyState === WebSocket.OPEN) {
  socket.send("Hello Server");
}
```

### **WebSocket readyState values**

| Constant     | Value | Meaning                         |
| ------------ | ----- | ------------------------------- |
| `CONNECTING` | 0     | Connection is being established |
| `OPEN`       | 1     | Connection is open              |
| `CLOSING`    | 2     | Connection is closing           |
| `CLOSED`     | 3     | Connection is closed            |

Example:

```
console.log(socket.readyState);
```

## **Send JSON data**

In real applications, you often exchange structured data.

Example:

```
const employeeUpdate = {
  type: "SALARY_UPDATED",
  employeeId: 101,
  salary: 65000
};

socket.send(JSON.stringify(employeeUpdate));
```

The server receives a JSON string.

When the browser receives a JSON message:

```
socket.addEventListener("message", (event) => {
  const data = JSON.parse(event.data);

  console.log(data.type);
  console.log(data.employeeId);
  console.log(data.salary);
});
```

Note: WebSocket messages support text and binary data. `event.data` is not always a JSON string. Your application must agree on the message format.

## **Close a WebSocket connection**

```
socket.close();
```

You can provide a close code and reason:

```
socket.close(1000, "User disconnected");
```

Code `1000` means normal closure.

You should close connections when they are no longer needed.

For example, when a chat component is destroyed, clean up its connection and event listeners.

## **WebSocket error handling**

A basic implementation:

```
const socket = new WebSocket("wss://example.com/chat");

socket.addEventListener("open", () => {
  console.log("Connected");
});

socket.addEventListener("message", (event) => {
  console.log(event.data);
});

socket.addEventListener("error", (event) => {
  console.error("Connection error", event);
});

socket.addEventListener("close", () => {
  console.log("Disconnected");
});
```

Important:

The browser's WebSocket `error` event provides limited diagnostic details. The `close` event provides a close code and reason where available.

For production applications, you should consider:

- Reconnection strategies.
- Exponential backoff.
- Heartbeats or ping/pong handling.
- Authentication.
- Message validation.
- Connection cleanup.
- Server-side authorization.

The browser WebSocket API does not expose a native `ping()` method. Servers commonly handle WebSocket protocol ping/pong frames, or applications use heartbeat messages.

# **Server-Sent Events**

## **What are Server-Sent Events?**

Server-Sent Events, or SSE, allow a server to send continuous updates to a browser over an HTTP connection.

Unlike WebSockets, SSE is one-way communication.

The server sends messages to the client.

The client does not send messages back over the SSE connection.

**SSE communication**

**Frontend**

**Server**

Continuous server updates

The server sends updates. The browser listens.

Use cases:

- Live notifications.
- Order status updates.
- News feeds.
- Monitoring dashboards.
- Progress updates for long-running tasks.

## **Create an SSE connection**

The browser provides the `EventSource` API.

```
const source = new EventSource("/api/notifications");
```

Listen for messages:

```
source.addEventListener("message", (event) => {
  console.log("Notification:", event.data);
});
```

Listen for connection events:

```
source.addEventListener("open", () => {
  console.log("SSE connected");
});

source.addEventListener("error", () => {
  console.log("SSE connection error");
});
```

Unlike WebSocket, you do not call `send()` on EventSource.

## **How does the server send SSE messages?**

SSE uses the HTTP response content type:

```
Content-Type: text/event-stream
```

The server sends messages in a specific format.

```
data: Employee 101 joined the team

data: Employee 102 updated their profile
```

Each event ends with a blank line.

The browser receives each event through the `message` event.

A JSON message is also possible:

```
data: {"employeeId":101,"status":"active"}
```

JavaScript:

```
source.addEventListener("message", (event) => {
  const data = JSON.parse(event.data);

  console.log(data.employeeId);
  console.log(data.status);
});
```

## **Named SSE events**

You can send custom event names.

Server response:

```
event: employeeUpdate
data: {"id":101,"department":"IT"}
```

Browser:

```
source.addEventListener("employeeUpdate", (event) => {
  const employee = JSON.parse(event.data);

  console.log(employee);
});
```

This helps separate different types of notifications.

## **Close an SSE connection**

```
source.close();
```

This stops the EventSource connection and its automatic reconnection attempts.

By default, EventSource attempts to reconnect after an unexpected disconnection.

The server can suggest a reconnection delay using:

```
retry: 5000
```

This requests a retry delay of five seconds.

SSE also supports event IDs. Browsers use the last received event ID when reconnecting, allowing servers to resume from a known point when the server supports it.

## **SSE authentication limitation**

The native `EventSource` constructor does not support arbitrary request headers.

For example, you cannot directly provide an `Authorization: Bearer ...` header through its standard constructor options.

It supports credentials configuration:

```
const source = new EventSource("/api/notifications", {
  withCredentials: true
});
```

For authenticated SSE, common approaches include:

- Secure cookies with suitable SameSite and CSRF protections.
- A carefully designed short-lived connection token.
- A Fetch-based streaming implementation when custom headers are required.

Avoid placing long-lived secrets in URLs because URLs often appear in logs and other systems.

# **WebSocket vs SSE vs Polling**

## **Key differences**

| Feature                      | Polling                | WebSocket        | SSE                    |
| ---------------------------- | ---------------------- | ---------------- | ---------------------- |
| Communication                | Repeated HTTP requests | Two-way          | Server to client       |
| Persistent connection        | No                     | Yes              | Yes                    |
| Server sends updates anytime | Only through responses | Yes              | Yes                    |
| Client sends messages        | HTTP requests          | Yes              | Separate HTTP requests |
| Automatic reconnection       | You implement it       | You implement it | Built in               |
| Data format                  | Any HTTP response      | Text or binary   | Text                   |
| Browser API                  | `fetch()`              | `WebSocket`      | `EventSource`          |

### **Which should you choose?**

Use polling when:

- Updates are infrequent.
- A simple HTTP approach is enough.
- A short delay is acceptable.

Use WebSockets when:

- Both sides need continuous communication.
- You are building chat or collaborative applications.
- Low-latency interactive updates matter.

Use SSE when:

- The server sends updates to the browser.
- The browser does not need two-way communication over the same connection.
- Automatic reconnection is useful.

# **Practical Employee Dashboard Example**

## **Live employee notifications with SSE**

Imagine your Employee Management System needs to show a notification when an employee joins.

JavaScript:

```
const source = new EventSource("/api/employee-events");

source.addEventListener("employeeUpdate", (event) => {
  const employee = JSON.parse(event.data);

  console.log(`${employee.name} joined the company`);

  // Update the employee dashboard here.
});
```

The server sends:

```
event: employeeUpdate
data: {"id":101,"name":"Ravi","department":"IT"}
```

The browser receives the update without repeatedly requesting the server.

## **Live chat with WebSocket**

```
const socket = new WebSocket("wss://example.com/chat");

function sendMessage(message) {
  if (socket.readyState !== WebSocket.OPEN) {
    console.log("Chat connection is not ready");
    return;
  }

  socket.send(JSON.stringify({
    type: "CHAT_MESSAGE",
    message: message
  }));
}

socket.addEventListener("message", (event) => {
  const data = JSON.parse(event.data);

  if (data.type === "CHAT_MESSAGE") {
    console.log("New message:", data.message);
  }
});
```

This supports sending and receiving chat messages through one persistent connection.

# **Vue 3 Integration**

## **Using WebSocket in Vue 3**

```
<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const messages = ref([]);
let socket = null;

onMounted(() => {
  socket = new WebSocket("wss://example.com/chat");

  socket.addEventListener("message", (event) => {
    messages.value.push(event.data);
  });
});

function sendMessage(message) {
  if (socket?.readyState === WebSocket.OPEN) {
    socket.send(message);
  }
}

onUnmounted(() => {
  socket?.close();
});
</script>

<template>
  <div>
    <h2>Chat Messages</h2>

    <ul>
      <li v-for="(message, index) in messages" :key="index">
        {{ message }}
      </li>
    </ul>

    <button @click="sendMessage('Hello')">
      Send Message
    </button>
  </div>
</template>
```

What is happening?

1. `onMounted()` opens the connection.
2. The message event receives server updates.
3. `messages` is reactive.
4. Vue updates the template when messages change.
5. `onUnmounted()` closes the connection.

For a production chat application, also handle connection errors, reconnection, message IDs and duplicate messages. Do not use array indexes as message keys when messages have stable IDs.

## **Using SSE in Vue 3**

```
<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const notifications = ref([]);
let source = null;

onMounted(() => {
  source = new EventSource("/api/notifications");

  source.addEventListener("message", (event) => {
    notifications.value.push(event.data);
  });
});

onUnmounted(() => {
  source?.close();
});
</script>

<template>
  <div>
    <h2>Notifications</h2>

    <ul>
      <li
        v-for="(notification, index) in notifications"
        :key="index"
      >
        {{ notification }}
      </li>
    </ul>
  </div>
</template>
```

Vue handles the UI updates. EventSource handles the incoming stream.

# **Interview Questions and Answers**

### **Q1. What is polling?**

Answer:

Polling means repeatedly sending requests to a server at fixed intervals to check for updates.

### **Q2. What is WebSocket?**

Answer:

WebSocket is a protocol that provides persistent, two-way communication between a client and server.

### **Q3. What is SSE?**

Answer:

Server-Sent Events allow a server to send continuous event updates to a browser over an HTTP connection.

### **Q4. What is the main difference between WebSocket and SSE?**

Answer:

- WebSocket supports two-way communication.
- SSE supports one-way communication from server to browser.

### **Q5. What does HTTP 101 mean in a WebSocket handshake?**

Answer:

It means the server is switching protocols and accepting the WebSocket upgrade.

### **Q6. What are&#x20;**`ws://`**&#x20;and&#x20;**`wss://`**?**

Answer:

- `ws://` is the WebSocket URL scheme.
- `wss://` is the secure WebSocket URL scheme using TLS.

### **Q7. What is&#x20;**`readyState`**?**

Answer:

It indicates the current WebSocket connection state: connecting, open, closing or closed.

### **Q8. Does WebSocket automatically reconnect?**

Answer:

No. The browser WebSocket API does not automatically reconnect. The application must implement reconnection logic.

### **Q9. Does EventSource automatically reconnect?**

Answer:

Yes. Native EventSource attempts to reconnect after an unexpected disconnection unless the connection is explicitly closed.

### **Q10. Can SSE send messages from the browser to the server?**

Answer:

Not through the EventSource connection. The browser needs another mechanism, such as Fetch, to send data to the server.

### **Q11. Which is suitable for a live chat application?**

Answer:

WebSocket is generally suitable because both participants need to send and receive messages continuously.

### **Q12. Which is suitable for a live notification feed?**

Answer:

SSE is often a good choice because the server mainly sends notifications to the browser.

### **Q13. What is the purpose of&#x20;**`EventSource.close()`**?**

Answer:

It closes the SSE connection and stops automatic reconnection.

### **Q14. Why should you clean up WebSocket connections in Vue?**

Answer:

To prevent unnecessary open connections, resource usage and unwanted event handling after a component is destroyed.

# **Coding Problems with Answers**

### **Problem 1: Check whether a WebSocket is open before sending a message.**

Solution:

```
function sendWebSocketMessage(socket, message) {
  if (socket.readyState !== WebSocket.OPEN) {
    return false;
  }

  socket.send(message);

  return true;
}
```

Explanation:

The function checks the connection state before sending. It returns `false` when the connection is not open.

### **Problem 2: Create an SSE connection and handle incoming notifications.**

Solution:

```
function connectNotifications() {
  const source = new EventSource("/api/notifications");

  source.addEventListener("message", (event) => {
    console.log("Notification:", event.data);
  });

  source.addEventListener("error", () => {
    console.log("SSE connection error");
  });

  return source;
}

const source = connectNotifications();
```

To stop receiving updates:

```
source.close();
```

### **Problem 3: Implement basic WebSocket reconnection.**

Solution:

```
let socket;
let retryDelay = 1000;
let retryTimer;

function connect() {
  socket = new WebSocket("wss://example.com/chat");

  socket.addEventListener("open", () => {
    console.log("Connected");

    retryDelay = 1000;
  });

  socket.addEventListener("close", () => {
    console.log("Disconnected");

    retryTimer = setTimeout(() => {
      connect();

      retryDelay = Math.min(retryDelay * 2, 30000);
    }, retryDelay);
  });

  socket.addEventListener("error", () => {
    socket.close();
  });
}

connect();
```

Explanation:

- Starts with a one-second retry delay.
- Doubles the delay after each failed connection.
- Caps the delay at 30 seconds.
- Resets the delay after a successful connection.

This is a teaching example. A production implementation should also support intentional shutdown, prevent duplicate connection attempts, add jitter to retry delays and handle authentication failures.

# **Lesson 10: Service Workers and Progressive Web Apps (PWA)**

Service Workers allow web applications to work with network requests, caching and certain background tasks.

They are an important part of Progressive Web Apps.

Examples:

- Opening previously visited pages while offline.
- Caching images, CSS and JavaScript.
- Showing notifications.
- Updating cached application files.
- Installing a website like an application.

# **Service Workers**

## **What is a Service Worker?**

A Service Worker is a JavaScript file that runs separately from your webpage.

It acts as a programmable network proxy between your application and the network.

It can:

- Intercept eligible network requests.
- Return cached responses.
- Fetch resources from the network.
- Cache application resources.
- Handle certain background events.
- Display push notifications.

A Service Worker does not directly access the DOM.

For example, it cannot use:

```
document.querySelector("h1");
window.alert("Hello");
```

It runs in its own worker context.

## **How does a Service Worker work?**

Consider an employee dashboard.

The user visits your application for the first time.

1. The browser downloads the webpage.
2. Your application registers a Service Worker.
3. The Service Worker installs.
4. It caches selected application resources.
5. On later visits, it can return cached resources.
6. If the network is unavailable, it can serve eligible cached content.

**Service Worker architecture**

**Webpage**

HTML, CSS and JavaScript

Requests and responses

**Service Worker**

Intercepts eligible requests

**Cache Storage**

Saved responses

**Network**

Server resources

The Service Worker decides whether to use a cached response or request data from the network.

## **Register a Service Worker**

First, create a file named `service-worker.js`.

Register it from your main JavaScript file:

```
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("/service-worker.js")
    .then((registration) => {
      console.log("Service Worker registered");
    })
    .catch((error) => {
      console.error("Registration failed:", error);
    });
}
```

Explanation:

- `navigator.serviceWorker` provides access to Service Worker functionality.
- `register()` registers the worker.
- The browser downloads and processes the worker script.
- Registration returns a Promise.

Important requirements:

- Service Workers require a secure context.
- HTTPS is required in production.
- `localhost` is treated as secure for development.
- The worker's default scope depends on its script location. A root-level worker such as `/service-worker.js` normally controls pages across the site's path.

## **Service Worker lifecycle**

A Service Worker has important lifecycle stages.

1. Registration.
2. Installation.
3. Waiting.
4. Activation.
5. Fetch and other event handling.

Let's understand them.

### **Install**

The browser downloads the Service Worker and fires its `install` event.

You commonly cache essential application resources here.

### **Waiting**

If an older Service Worker already controls open pages, the new worker often waits before activation.

This avoids replacing the active worker while existing pages still depend on it.

### **Activate**

The new Service Worker becomes active.

You can clean up outdated caches here.

### **Fetch**

When controlled pages make eligible requests, the Service Worker can intercept them.

It can respond using the cache, the network or another strategy.

# **Cache Storage API**

## **What is Cache Storage?**

Cache Storage lets a Service Worker store and retrieve Request and Response objects.

It is different from localStorage.

| Cache Storage                     | localStorage                                 |
| --------------------------------- | -------------------------------------------- |
| Stores Request/Response pairs     | Stores string key-value pairs                |
| Asynchronous API                  | Synchronous API                              |
| Commonly used for network caching | Commonly used for small application settings |
| Available in Service Workers      | Available in window contexts                 |

## **Cache application resources**

Inside `service-worker.js`:

```
const CACHE_NAME = "employee-app-v1";

const APP_FILES = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js"
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => {
        return cache.addAll(APP_FILES);
      })
  );
});
```

Explanation:

`caches.open()` opens or creates a cache.

`cache.addAll()` downloads the listed resources and stores their responses.

`event.waitUntil()` tells the browser that installation depends on this asynchronous operation.

If caching fails, installation can fail too.

Note: Your file paths must match the actual files served by your application.

## **Intercept network requests**

Add a fetch listener:

```
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request)
      .then((cachedResponse) => {
        if (cachedResponse) {
          return cachedResponse;
        }

        return fetch(event.request);
      })
  );
});
```

What happens?

1. A controlled page makes a request.
2. The Service Worker receives the fetch event.
3. It checks Cache Storage.
4. If a cached response exists, it returns it.
5. Otherwise, it requests the resource from the network.

This is called a cache-first strategy.

## **Clean old caches**

Suppose you update your application from version 1 to version 2.

You change the cache name:

```
const CACHE_NAME = "employee-app-v2";
```

During activation, delete old caches:

```
self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    })
  );
});
```

Why?

Old cached files might contain outdated code or resources.

This example assumes your application owns the relevant caches. In a larger application, use a unique cache naming convention so you do not delete caches belonging to other features.

# **Caching Strategies**

## **Cache First**

Try the cache first. Use the network if the resource is missing.

```
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      return cachedResponse || fetch(event.request);
    })
  );
});
```

Useful for:

- Application icons.
- Fonts.
- Static assets.
- Versioned images.

Advantage: Fast responses when cached.

Disadvantage: Cached content might become outdated unless you manage expiration or versions.

## **Network First**

Try the network first. Fall back to cache if the network fails.

```
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request)
      .catch(() => caches.match(event.request))
  );
});
```

Useful for:

- Frequently changing content.
- Certain API responses.
- Pages where fresh data matters.

Advantage: Prefers fresh content.

Disadvantage: Slower when the network is unavailable or unreliable.

This basic example does not update the cache. A complete network-first strategy often stores successful network responses.

## **Stale While Revalidate**

Return cached content immediately, while requesting a fresh copy in the background.

```
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.open("employee-cache-v1").then(async (cache) => {
      const cachedResponse = await cache.match(event.request);

      const networkPromise = fetch(event.request).then((response) => {
        if (response.ok) {
          cache.put(event.request, response.clone());
        }

        return response;
      });

      return cachedResponse || networkPromise;
    })
  );
});
```

Useful for:

- News feeds.
- Product images.
- Frequently viewed content that does not need to be instantly fresh.

Why `response.clone()`?

A Response body is a stream. Once consumed, it cannot be read again normally.

The cache needs one copy, while the application receives the other.

Production code should also handle network failures when a cached response exists and should avoid caching unsuitable responses.

## **Compare caching strategies**

| Strategy               | First choice | Fallback                      |
| ---------------------- | ------------ | ----------------------------- |
| Cache First            | Cache        | Network                       |
| Network First          | Network      | Cache                         |
| Stale While Revalidate | Cache        | Network updates in background |

Choose based on how fresh the data needs to be.

# **Offline Applications**

## **What does offline support mean?**

An offline application provides useful functionality without an active internet connection.

For example, your Employee Management System might allow users to:

- Open previously cached application pages.
- View previously saved employee information.
- Read cached documents.
- Prepare changes to submit later.

But caching the application shell does not automatically make all application data available offline.

You need to decide what data to store and how to synchronize it.

## **Offline fallback page**

Suppose your application has a page called `offline.html`.

Cache it during installation:

```
const CACHE_NAME = "employee-app-v1";

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll([
        "/",
        "/offline.html"
      ]);
    })
  );
});
```

You can use it as a fallback for navigation requests:

```
self.addEventListener("fetch", (event) => {
  if (event.request.mode === "navigate") {
    event.respondWith(
      fetch(event.request).catch(async () => {
        return await caches.match("/offline.html");
      })
    );
  }
});
```

Now, if a navigation request fails due to a network error, the browser receives the cached offline page.

This is a basic example. Production code should account for navigation response caching, request methods and cache updates.

# **Background Features**

## **Background Sync**

Background Sync allows a Service Worker to retry certain tasks when network connectivity returns.

Example scenario:

A user submits an employee update while offline.

Your application stores the pending update locally. When connectivity returns, the browser can trigger a background sync event.

Conceptual registration:

```
const registration = await navigator.serviceWorker.ready;

if ("sync" in registration) {
  await registration.sync.register("employee-update");
}
```

Service Worker:

```
self.addEventListener("sync", (event) => {
  if (event.tag === "employee-update") {
    event.waitUntil(syncEmployeeUpdates());
  }
});

async function syncEmployeeUpdates() {
  // Read pending updates from IndexedDB.
  // Send them to the server.
  // Remove successfully synchronized updates.
}
```

Important:

- Background Sync support varies across browsers.
- It is not guaranteed to run at an exact time.
- You need persistent storage for pending operations, commonly IndexedDB.
- You need retry and duplicate-submission protection.

Background Sync is not the same as keeping a JavaScript process running continuously.

## **Push Notifications**

Push notifications allow a server to send messages to a browser through a push service.

The general flow:

1. The user grants notification permission.
2. The application subscribes to push notifications.
3. The subscription is sent to the application server.
4. The server sends a push message through a push service.
5. The browser wakes the Service Worker to handle the push event.
6. The Service Worker displays the notification.

Example:

```
self.addEventListener("push", (event) => {
  const data = event.data?.json() ?? {
    title: "Employee Update",
    body: "You have a new notification"
  };

  event.waitUntil(
    self.registration.showNotification(data.title, {
      body: data.body,
      icon: "/icon.png"
    })
  );
});
```

Permission must be requested from the page, usually following a user action:

```
const permission = await Notification.requestPermission();

console.log(permission);
```

Possible results:

- `granted`
- `denied`
- `default`

Push notifications require a secure context and appropriate browser support.

# **Progressive Web Apps**

## **What is a PWA?**

A Progressive Web App is a web application that uses web platform features to provide an app-like experience.

Depending on browser and operating system support, it can offer:

- Installability.
- An application icon.
- A standalone display mode.
- Offline experiences.
- Push notifications.
- Cached resources.

A PWA is still a web application. It is not automatically a native Android or iOS application.

## **Web App Manifest**

A manifest provides information about your application.

Create `manifest.json`:

```
{
  "name": "Employee Management System",
  "short_name": "Employees",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#2563eb",
  "icons": [
    {
      "src": "/icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

Add it to your HTML:

```
<link rel="manifest" href="/manifest.json">
```

Important manifest properties:

| Property           | Purpose                            |
| ------------------ | ---------------------------------- |
| `name`             | Full application name              |
| `short_name`       | Short display name                 |
| `start_url`        | URL opened when launched           |
| `display`          | Preferred display mode             |
| `icons`            | Application icons                  |
| `theme_color`      | Browser or application theme color |
| `background_color` | Background during launch           |

A valid manifest alone does not guarantee installability. Browser-specific install criteria also apply.

## **Display modes**

Common display modes:

| Mode         | Behavior                                     |
| ------------ | -------------------------------------------- |
| `browser`    | Opens in normal browser UI                   |
| `standalone` | Opens in an app-like window                  |
| `minimal-ui` | Provides limited browser controls            |
| `fullscreen` | Uses the available screen without browser UI |

Example:

```
{
  "display": "standalone"
}
```

## **How to check whether the application is running as an installed PWA**

```
const isStandalone =
  window.matchMedia("(display-mode: standalone)").matches;

console.log(isStandalone);
```

On some platforms, additional checks might be needed.

# **Service Worker Limitations and Security**

## **Important limitations**

Remember these points:

1. Service Workers do not have direct DOM access.
2. They require HTTPS, except for trusted development origins such as localhost.
3. They have their own lifecycle and might be stopped when idle.
4. They do not run continuously like a permanently active server.
5. Browser storage can be cleared or evicted.
6. They control pages only within their scope.
7. Their features vary by browser.

## **Security considerations**

Service Workers can intercept network requests, so their code needs careful handling.

- Use HTTPS.
- Cache only resources you intend to store.
- Avoid caching sensitive authenticated responses without a clear security design.
- Do not treat cached permissions or roles as proof of authorization.
- Validate important operations on the server.
- Avoid caching private data on shared devices without appropriate protections.
- Update Service Workers carefully to avoid stale application code.

# **Vue 3 and Vite Integration**

## **Can Vue 3 applications use Service Workers?**

Yes.

Vue itself does not provide the Service Worker API. You use browser APIs or a PWA plugin.

For Vite applications, `vite-plugin-pwa` is a popular option.

Install:

```
npm install -D vite-plugin-pwa
```

Configure it in `vite.config.js`:

```
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import { VitePWA } from "vite-plugin-pwa";

export default defineConfig({
  plugins: [
    vue(),

    VitePWA({
      registerType: "autoUpdate",

      manifest: {
        name: "Employee Management System",
        short_name: "Employees",
        theme_color: "#ffffff",
        icons: [
          {
            src: "/icon-192.png",
            sizes: "192x192",
            type: "image/png"
          },
          {
            src: "/icon-512.png",
            sizes: "512x512",
            type: "image/png"
          }
        ]
      }
    })
  ]
});
```

Then register the generated Service Worker from your application entry point:

```
import { registerSW } from "virtual:pwa-register";

registerSW({ immediate: true });
```

This setup requires the plugin's Vite configuration and supported build environment. The plugin handles much of the Service Worker generation and asset precaching.

For production, review the generated caching rules and update behavior. Do not assume every API response should be cached.

# **Interview Questions and Answers**

### **Q1. What is a Service Worker?**

Answer:

A Service Worker is a background worker that can intercept network requests, manage caches and handle supported background events.

### **Q2. Can a Service Worker access the DOM?**

Answer:

No. It runs in a separate worker context and does not have direct access to `window` or `document`.

### **Q3. What is the Service Worker lifecycle?**

Answer:

Registration, installation, waiting, activation and event handling.

### **Q4. What is Cache Storage?**

Answer:

It is an asynchronous browser API that stores Request and Response objects.

### **Q5. What is the difference between localStorage and Cache Storage?**

Answer:

localStorage stores synchronous string key-value pairs. Cache Storage stores Request and Response objects asynchronously.

### **Q6. What is a cache-first strategy?**

Answer:

It checks the cache first and uses the network if no suitable cached response exists.

### **Q7. What is a network-first strategy?**

Answer:

It tries the network first and uses a cached response if the network request fails.

### **Q8. What is stale while revalidate?**

Answer:

It returns cached content immediately while fetching a fresh version in the background.

### **Q9. What is a PWA?**

Answer:

A Progressive Web App is a web application that uses platform features to provide an app-like experience, such as installation and offline support.

### **Q10. What is a Web App Manifest?**

Answer:

It is a JSON file that describes the application's name, icons, launch URL, display mode and other application metadata.

### **Q11. Does registering a Service Worker automatically make a website a PWA?**

Answer:

No. A PWA needs suitable application metadata, installability requirements and an app-like experience. A Service Worker alone is insufficient.

### **Q12. What is Background Sync?**

Answer:

It allows a Service Worker to retry certain operations when network connectivity returns, subject to browser support.

### **Q13. What is Push API?**

Answer:

It allows a browser to receive push messages from a server through a push service, even when the application page is not open.

### **Q14. Why should old caches be deleted?**

Answer:

To prevent outdated resources from being served after a new application version is activated.

### **Q15. Why does a Service Worker need HTTPS?**

Answer:

Service Workers have powerful network and background capabilities. Browsers restrict them to secure contexts to reduce security risks.

# **Coding Problems with Answers**

### **Problem 1: Register a Service Worker.**

Solution:

```
if ("serviceWorker" in navigator) {
  navigator.serviceWorker
    .register("/service-worker.js")
    .then(() => {
      console.log("Registered successfully");
    })
    .catch((error) => {
      console.error(error);
    });
}
```

Explanation:

Check browser support first. Then register the worker and handle the Promise result.

### **Problem 2: Cache a resource during installation.**

Solution:

```
const CACHE_NAME = "app-cache-v1";

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll([
        "/",
        "/index.html",
        "/styles.css"
      ]);
    })
  );
});
```

Explanation:

The worker opens a cache and adds the listed resources. The installation waits for the caching operation.

### **Problem 3: Return cached content when the network fails.**

Solution:

```
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request).catch(async () => {
      const cachedResponse = await caches.match(event.request);

      if (cachedResponse) {
        return cachedResponse;
      }

      return new Response("You are offline", {
        status: 503,
        headers: {
          "Content-Type": "text/plain"
        }
      });
    })
  );
});
```

Explanation:

- Try the network.
- If it fails, check Cache Storage.
- If a cached response exists, return it.
- Otherwise, return an offline response.

## **Lesson 11: Custom Events and Advanced Cancellation**

This lesson covers two important JavaScript concepts:

1. Custom Events, for communication between independent parts of an application.
2. AbortController and AbortSignal, for cancelling ongoing operations.

Both are useful in real frontend applications.

# **Custom Events**

### **What is an event?**

An event is a signal that something happened.

Examples:

- A user clicks a button.
- A user types into an input.
- A form is submitted.
- A page finishes loading.

JavaScript listens for these events and runs a function.

```
const button = document.querySelector("#saveButton");

button.addEventListener("click", function () {
    console.log("Button clicked");
});
```

Here:

- `click` is the event.
- `addEventListener()` registers the listener.
- The callback runs when the event occurs.

### **What is a custom event?**

A custom event is an event you create yourself.

JavaScript provides the `CustomEvent` constructor.

```
const event = new CustomEvent("employeeAdded");

document.dispatchEvent(event);
```

Here:

- `"employeeAdded"` is your custom event name.
- `dispatchEvent()` triggers the event.
- `document` is the event target.

To listen for it:

```
document.addEventListener("employeeAdded", function () {
    console.log("A new employee was added");
});
```

When `dispatchEvent()` runs, the listener executes.

### **Passing data with CustomEvent**

Use the `detail` property to pass data.

```
const employee = {
    id: 101,
    name: "Rahul",
    salary: 45000
};

const event = new CustomEvent("employeeAdded", {
    detail: employee
});

document.dispatchEvent(event);
```

Listen for the event:

```
document.addEventListener("employeeAdded", function (event) {
    console.log(event.detail);
    console.log(event.detail.name);
});
```

Output:

```
{ id: 101, name: "Rahul", salary: 45000 }
Rahul
```

`event.detail` contains the data passed when creating the event.

### **A practical example: Employee Management System**

Suppose your application has two independent modules:

- Employee Form: adds employees.
- Employee Dashboard: displays the employee count.

The form does not need to know how the dashboard works.

It only announces that an employee was added.

```
function addEmployee(name, salary) {
    const employee = {
        id: Date.now(),
        name,
        salary
    };

    document.dispatchEvent(
        new CustomEvent("employeeAdded", {
            detail: employee
        })
    );
}

document.addEventListener("employeeAdded", function (event) {
    console.log("New employee:", event.detail.name);
});

addEmployee("Rahul", 45000);
```

Output:

```
New employee: Rahul
```

This creates loose coupling.

Loose coupling means one module does not need to know the internal implementation of another module.

### **Custom events with bubbling**

By default, a custom event does not bubble.

Consider this:

```
const event = new CustomEvent("employeeAdded", {
    detail: {
        name: "Rahul"
    }
});

document.querySelector("#employeeList").dispatchEvent(event);
```

A listener attached to an ancestor will not receive this event by default.

Enable bubbling:

```
const event = new CustomEvent("employeeAdded", {
    detail: {
        name: "Rahul"
    },
    bubbles: true
});

document.querySelector("#employeeList").dispatchEvent(event);
```

Now an ancestor listener can receive it:

```
document.addEventListener("employeeAdded", function (event) {
    console.log(event.detail.name);
});
```

The event travels through the DOM's bubbling phase.

### **Understanding CustomEvent options**

The constructor accepts three important options.

| Option       | Meaning                                       | Default |
| ------------ | --------------------------------------------- | ------- |
| `detail`     | Data attached to the event                    | `null`  |
| `bubbles`    | Allows the event to bubble                    | `false` |
| `cancelable` | Allows listeners to cancel its default action | `false` |
| `composed`   | Allows it to cross Shadow DOM boundaries      | `false` |

Example:

```
const event = new CustomEvent("employeeAdded", {
    detail: { name: "Rahul" },
    bubbles: true,
    cancelable: true,
    composed: true
});
```

`composed: true` matters when working with Web Components and Shadow DOM.

It allows the event to cross the Shadow DOM boundary and reach listeners outside the component.

### **preventDefault() with custom events**

A cancelable custom event allows a listener to reject the event's proposed action.

```
document.addEventListener("beforeEmployeeDelete", function (event) {
    event.preventDefault();
});

const event = new CustomEvent("beforeEmployeeDelete", {
    cancelable: true
});

const result = document.dispatchEvent(event);

console.log(result);
```

Output:

```
false
```

Why?

- `cancelable: true` allows cancellation.
- `preventDefault()` cancels the event's default action.
- `dispatchEvent()` returns `false` when a cancelable event was canceled.

Important distinction:

- `preventDefault()` cancels the event's default action.
- `stopPropagation()` stops the event from travelling further through the DOM.

A custom event does not automatically perform an action. Your application code decides what cancellation means.

### **Custom events execute synchronously**

This is an important interview concept.

```
document.addEventListener("employeeAdded", function () {
    console.log("Listener executed");
});

console.log("Before dispatch");

document.dispatchEvent(
    new CustomEvent("employeeAdded")
);

console.log("After dispatch");
```

Output:

```
Before dispatch
Listener executed
After dispatch
```

The listener executes during the `dispatchEvent()` call.

`dispatchEvent()` does not wait for asynchronous work inside listeners.

For example:

```
document.addEventListener("employeeAdded", async function () {
    await fetch("/api/employees");
    console.log("API completed");
});

document.dispatchEvent(
    new CustomEvent("employeeAdded")
);

console.log("Dispatch finished");
```

The output order is:

```
Dispatch finished
API completed
```

The event listener starts synchronously, but its continuation after `await` runs asynchronously.

### **When should you use custom events?**

Useful situations:

- Independent JavaScript modules need to communicate.
- A Web Component needs to notify its parent.
- A reusable component needs to announce an action.
- You want DOM-based event communication without direct module references.

Do not use custom events for every communication problem.

In Vue, prefer:

- Props for parent-to-child data.
- Emits for child-to-parent communication.
- Shared state or a store for application-wide state.

Custom DOM events are useful when communicating across DOM boundaries or integrating independent browser components.

# **AbortController and AbortSignal**

### **What problem does AbortController solve?**

Imagine a search input.

The user types:

```
R
Ra
Rah
Rahul
```

Your application sends an API request for every search.

Four requests start.

But the user only needs the latest result.

Older requests waste resources. Worse, an older response might arrive after the latest response and overwrite the correct result.

AbortController helps cancel supported operations.

### **What is AbortController?**

JavaScript provides the `AbortController` API.

Create a controller:

```
const controller = new AbortController();
```

Get its signal:

```
const signal = controller.signal;
```

Cancel the operation:

```
controller.abort();
```

The signal communicates the cancellation request to operations that support it.

Important terms:

- `AbortController`: controls cancellation.
- `AbortSignal`: communicates whether cancellation was requested.
- `abort()`: requests cancellation.
- `signal.aborted`: tells you whether the signal has been aborted.

### **Cancelling a Fetch request**

```
const controller = new AbortController();

fetch("/api/employees", {
    signal: controller.signal
})
    .then(response => response.json())
    .then(data => {
        console.log(data);
    })
    .catch(error => {
        if (error.name === "AbortError") {
            console.log("Request cancelled");
        } else {
            console.error(error);
        }
    });

// Cancel the request
controller.abort();
```

What happens?

1. The controller is created.
2. Its signal is passed to Fetch.
3. Fetch starts the request.
4. `abort()` requests cancellation.
5. Fetch rejects its Promise.
6. The catch block handles the cancellation.

Cancellation does not guarantee the server stops processing a request it has already received. It cancels the client-side operation and response handling supported by Fetch.

### **Checking whether a signal was aborted**

```
const controller = new AbortController();

console.log(controller.signal.aborted);

controller.abort();

console.log(controller.signal.aborted);
```

Output:

```
false
true
```

You can also provide a cancellation reason:

```
const controller = new AbortController();

controller.abort("User cancelled the operation");

console.log(controller.signal.aborted);
console.log(controller.signal.reason);
```

`signal.reason` contains the reason supplied to `abort()`.

You can check for cancellation with:

```
controller.signal.throwIfAborted();
```

If the signal has already been aborted, this throws its abort reason.

### **One controller can cancel multiple requests**

Suppose you load employee details and salary information together.

```
const controller = new AbortController();

const options = {
    signal: controller.signal
};

const employeeRequest = fetch("/api/employees/101", options);

const salaryRequest = fetch("/api/employees/101/salary", options);

controller.abort();
```

Both requests receive the same signal.

Calling `abort()` cancels both supported operations.

This is useful when multiple requests belong to one screen or workflow.

Use separate controllers when you need to cancel operations independently.

### **AbortController is one-shot**

Once aborted, a signal remains aborted.

You cannot reuse it for a new request.

Incorrect approach:

```
const controller = new AbortController();

controller.abort();

fetch("/api/employees", {
    signal: controller.signal
});
```

The request receives an already-aborted signal.

Correct approach:

```
function loadEmployees() {
    const controller = new AbortController();

    fetch("/api/employees", {
        signal: controller.signal
    });
}
```

Each new operation gets a fresh controller.

### **Cancelling event listeners**

You can also use AbortController to remove event listeners.

```
const controller = new AbortController();

document.addEventListener("click", function () {
    console.log("Document clicked");
}, {
    signal: controller.signal
});
```

Cancel the listener:

```
controller.abort();
```

The browser removes listeners registered with that signal.

This is convenient when a component mounts and unmounts.

Instead of manually removing several listeners, one controller can clean them up together.

### **AbortSignal.timeout()**

You can create a signal that automatically aborts after a specified duration.

```
const signal = AbortSignal.timeout(5000);

fetch("/api/employees", {
    signal
})
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => {
        console.log(error.name);
    });
```

Here, the request gets a five-second timeout.

If the timeout expires before the operation completes, the signal aborts.

The rejection commonly has the name `TimeoutError`.

Browser support varies. Check your target browsers before relying on newer AbortSignal methods.

### **Combining multiple signals with AbortSignal.any()**

Sometimes you want an operation to stop when either:

- The user cancels it.
- A timeout expires.

Use `AbortSignal.any()`.

```
const controller = new AbortController();

const timeoutSignal = AbortSignal.timeout(5000);

const combinedSignal = AbortSignal.any([
    controller.signal,
    timeoutSignal
]);

fetch("/api/employees", {
    signal: combinedSignal
});
```

Now either event cancels the request:

```
controller.abort();
```

Or the timeout expires.

`AbortSignal.any()` is supported in modern browsers, but check compatibility for your target environment.

### **Cancellation is cooperative**

This is an important concept.

AbortController does not forcibly stop every JavaScript function.

An operation must support the signal or listen for it.

For example:

```
function performTask(signal) {
    return new Promise((resolve, reject) => {
        if (signal.aborted) {
            reject(signal.reason);
            return;
        }

        signal.addEventListener("abort", function () {
            reject(signal.reason);
        }, { once: true });

        // Start the operation here.
    });
}
```

The function checks the signal and responds to cancellation.

For custom operations, you must implement this behavior yourself.

# **Preventing Race Conditions**

### **What is a race condition?**

A race condition happens when the result depends on the order in which operations finish.

Consider this sequence:

1. User searches for "Rah".
2. Request A starts.
3. User changes the search to "Rahul".
4. Request B starts.
5. Request B finishes first.
6. Request A finishes later.

Without protection, the older result might overwrite the newer result.

The solution is to cancel the previous request when a new search starts.

### **Search example using AbortController**

```
let currentController = null;

async function searchEmployees(searchText) {
    // Cancel the previous request
    if (currentController) {
        currentController.abort();
    }

    // Create a fresh controller
    currentController = new AbortController();

    try {
        const response = await fetch(
            `/api/employees?search=${encodeURIComponent(searchText)}`,
            {
                signal: currentController.signal
            }
        );

        if (!response.ok) {
            throw new Error("Failed to fetch employees");
        }

        const employees = await response.json();

        console.log(employees);
    } catch (error) {
        if (error.name === "AbortError") {
            console.log("Previous search cancelled");
        } else {
            console.error(error);
        }
    }
}
```

Now, when a new search starts:

- The previous request is cancelled.
- A fresh controller is created.
- The new request starts.

This reduces unnecessary work and prevents many stale-response problems.

For more complex operations, also use a request ID or latest-request check. Cancellation alone does not protect against every possible asynchronous race.

### **AbortController in Vue 3**

In Vue, you often fetch data when a reactive value changes.

Use a watcher and cancel the previous request.

```
import { ref, watch, onUnmounted } from "vue";

const searchText = ref("");
const employees = ref([]);

let controller = null;

watch(searchText, async (newValue) => {
    if (controller) {
        controller.abort();
    }

    controller = new AbortController();

    try {
        const response = await fetch(
            `/api/employees?search=${encodeURIComponent(newValue)}`,
            {
                signal: controller.signal
            }
        );

        if (!response.ok) {
            throw new Error("Failed to fetch employees");
        }

        employees.value = await response.json();

    } catch (error) {
        if (error.name !== "AbortError") {
            console.error(error);
        }
    }
});

onUnmounted(() => {
    if (controller) {
        controller.abort();
    }
});
```

This covers two situations:

- A new search cancels the previous request.
- Leaving the component cancels the active request.

In production, you should also decide how to handle an empty search and whether to debounce input.

### **AbortController vs Promise.race()**

These two are often confused.

Suppose you write:

```
Promise.race([
    fetch("/api/employees"),
    new Promise((resolve) => {
        setTimeout(() => resolve("Timeout"), 5000);
    })
]);
```

If the timeout Promise wins, `Promise.race()` settles with `"Timeout"`.

But the Fetch request continues running.

`Promise.race()` does not cancel the losing operation.

With AbortController:

```
const controller = new AbortController();

const timeoutId = setTimeout(() => {
    controller.abort();
}, 5000);

try {
    const response = await fetch("/api/employees", {
        signal: controller.signal
    });

    clearTimeout(timeoutId);

    const data = await response.json();
    console.log(data);

} catch (error) {
    if (error.name === "AbortError") {
        console.log("Request timed out or was cancelled");
    }
}
```

This version requests cancellation of Fetch when the timer expires.

| Promise.race()                         | AbortController                      |
| -------------------------------------- | ------------------------------------ |
| Settles when the first Promise settles | Sends a cancellation signal          |
| Does not cancel losing operations      | Cancels supported operations         |
| Useful for racing results              | Useful for stopping unnecessary work |

# **Interview Questions and Answers**

### **Q1. What is a CustomEvent?**

A CustomEvent is an event created by application code.

It allows one part of an application to notify other parts that something happened.

```
const event = new CustomEvent("employeeAdded", {
    detail: { name: "Rahul" }
});

document.dispatchEvent(event);
```

### **Q2. What is the difference between Event and CustomEvent?**

`Event` represents a standard event.

`CustomEvent` extends the event functionality by allowing application data through `detail`.

```
const standardEvent = new Event("refresh");

const customEvent = new CustomEvent("employeeAdded", {
    detail: { id: 101 }
});
```

### **Q3. Do custom events bubble by default?**

No.

You must explicitly enable bubbling:

```
new CustomEvent("employeeAdded", {
    bubbles: true
});
```

### **Q4. Does dispatchEvent() execute listeners asynchronously?**

No.

Event listeners execute synchronously during the `dispatchEvent()` call.

Asynchronous work started inside a listener continues asynchronously.

### **Q5. What is AbortController?**

AbortController provides a way to send cancellation signals to supported operations, such as Fetch requests and event listeners.

### **Q6. What is AbortSignal?**

AbortSignal communicates the cancellation state and reason.

You pass it to an operation that supports cancellation.

### **Q7. Can one AbortController cancel multiple Fetch requests?**

Yes.

Pass the same `controller.signal` to multiple requests. Calling `controller.abort()` requests cancellation of all those operations.

### **Q8. Can you reuse an aborted controller?**

No.

An aborted signal stays aborted. Create a new controller for the next operation.

### **Q9. Does Promise.race() cancel the losing Promise?**

No.

It only determines which Promise settles the race first. It does not cancel the other operation.

### **Q10. Why use AbortController in a Vue watcher?**

When a reactive value changes, the previous API request might no longer be relevant.

AbortController helps cancel the previous request so an outdated result does not interfere with the latest search.

# **Coding Problems with Answers**

### **Problem 1: Create a custom event when an employee is added**

Solution:

```
function addEmployee(name) {
    const employee = {
        id: Date.now(),
        name: name
    };

    const event = new CustomEvent("employeeAdded", {
        detail: employee
    });

    document.dispatchEvent(event);
}

document.addEventListener("employeeAdded", function (event) {
    console.log("Added:", event.detail.name);
});

addEmployee("Rahul");
```

Explanation:

- `addEmployee()` creates the employee.
- `CustomEvent` carries the employee object.
- `dispatchEvent()` triggers the event.
- The listener reads the employee from `event.detail`.

### **Problem 2: Cancel a Fetch request after three seconds**

Solution:

```
const controller = new AbortController();

setTimeout(() => {
    controller.abort();
}, 3000);

fetch("/api/employees", {
    signal: controller.signal
})
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => {
        if (error.name === "AbortError") {
            console.log("Request cancelled");
        } else {
            console.error(error);
        }
    });
```

Explanation:

- The request starts immediately.
- A timer requests cancellation after three seconds.
- If Fetch has not completed, it rejects due to cancellation.
- The catch block handles the error.

### **Problem 3: Cancel the previous search request**

Solution:

```
let controller = null;

async function searchEmployees(name) {
    if (controller) {
        controller.abort();
    }

    controller = new AbortController();

    try {
        const response = await fetch(
            `/api/employees?name=${encodeURIComponent(name)}`,
            {
                signal: controller.signal
            }
        );

        if (!response.ok) {
            throw new Error("Request failed");
        }

        const data = await response.json();

        console.log(data);

    } catch (error) {
        if (error.name !== "AbortError") {
            console.error(error);
        }
    }
}
```

Explanation:

- Every search creates a new controller.
- The previous controller is aborted first.
- Only the latest request remains active, assuming the previous operation supports cancellation.

## **Lesson 12: JavaScript Tooling and Build Process**

This lesson covers the tools you use in real development projects.

You have already used Node.js, npm, Vite and Git while setting up your Vue Employee Management System. Now let's understand what happens behind those commands.

# **Node.js and npm**

### **What is Node.js?**

JavaScript originally ran inside web browsers.

Node.js allows JavaScript to run outside the browser.

It uses the V8 JavaScript engine, which is also used by Chrome.

Developers use Node.js for:

- Running JavaScript scripts.
- Building frontend applications.
- Running development servers.
- Backend development.
- Automating development tasks.
- Running testing and code-quality tools.

Example:

Create a file named `app.js`.

```
console.log("Hello from Node.js");
```

Run it in the terminal:

```
node app.js
```

Output:

```
Hello from Node.js
```

Node.js executes the JavaScript file without requiring a browser.

### **What is npm?**

npm stands for Node Package Manager.

It helps you:

- Install JavaScript packages.
- Manage project dependencies.
- Run project scripts.
- Share and publish packages.

For example:

```
npm install axios
```

This installs the Axios package into your project.

You can then import it:

```
import axios from "axios";
```

Important: npm is a package manager and command-line tool. It is distributed with Node.js installations.

### **What is a package?**

A package is reusable code distributed for installation.

Examples:

| Package  | Purpose                       |
| -------- | ----------------------------- |
| Vue      | Frontend framework            |
| Axios    | HTTP requests                 |
| Vite     | Development and build tooling |
| Vitest   | Testing                       |
| ESLint   | Code-quality checks           |
| Prettier | Code formatting               |

Instead of writing every feature yourself, you install packages maintained by other developers.

# **package.json**

### **What is package.json?**

`package.json` is the main configuration file for a Node.js project.

It stores project information, dependencies and scripts.

Example:

```
{
  "name": "employee-management",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "vue": "^3.5.0"
  },
  "devDependencies": {
    "vite": "^6.0.0"
  }
}
```

Let's understand each part.

`name`

The project name.

`version`

The project version.

`private`

Prevents accidental publication to the npm registry when set to `true`.

`type`

Controls how Node.js interprets `.js` files.

- `"module"` enables ES Module interpretation.
- `"commonjs"` uses CommonJS interpretation.

`"scripts"`

Stores commands you can run using npm.

`"dependencies"`

Packages required by the application at runtime.

`"devDependencies"`

Packages primarily needed during development, testing or building.

### **What are npm scripts?**

Look at this:

```
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

You run these scripts using:

```
npm run dev
```

```
npm run build
```

```
npm run preview
```

Special case:

```
npm start
```

npm allows `start` to run without the `run` keyword.

You can also create your own scripts:

```
{
  "scripts": {
    "test": "vitest",
    "check": "eslint ."
  }
}
```

Then run:

```
npm run test
npm run check
```

### **What is the difference between dependencies and devDependencies?**

Suppose your Vue application uses Vue at runtime.

But Vite is primarily needed to develop and build the application.

```
{
  "dependencies": {
    "vue": "^3.5.0"
  },
  "devDependencies": {
    "vite": "^6.0.0"
  }
}
```

Vue belongs in `dependencies`.

Vite generally belongs in `devDependencies`.

In production deployments, the distinction depends on how you deploy. Some platforms need development dependencies during the build stage, even though they are not needed by the running application afterward.

# **package-lock.json and node_modules**

### **What is package-lock.json?**

Suppose your project installs Vue.

Your `package.json` contains:

```
{
  "dependencies": {
    "vue": "^3.5.0"
  }
}
```

The caret `^` allows compatible updates within the same major version range.

The exact version installed might be `3.5.13`, for example.

`package-lock.json` records the exact resolved package versions and dependency tree.

Its purpose is to make installations consistent across machines.

Why does this matter?

Imagine:

- Developer A installs the project today.
- Developer B installs the same project next week.

Without a lockfile, their installations might resolve different compatible package versions.

With the lockfile, npm uses the recorded dependency resolutions.

### **package.json vs package-lock.json**

| package.json                             | package-lock.json                    |
| ---------------------------------------- | ------------------------------------ |
| Declares dependencies and version ranges | Records resolved dependency versions |
| Contains scripts and project metadata    | Records dependency tree details      |
| Usually edited by developers             | Usually updated by npm               |
| Describes what the project needs         | Helps reproduce the installation     |

Important interview point:

Commit both files to Git for an application project.

### **What is node_modules?**

When you install packages:

```
npm install
```

npm downloads the required packages and places them inside:

```
node_modules/
```

For example:

```
employee-management/
│
├── node_modules/
├── public/
├── src/
├── package.json
├── package-lock.json
└── index.html
```

`node_modules` contains installed package code and dependencies.

It is usually excluded from Git using `.gitignore`.

Why?

- It can contain thousands of files.
- It can be recreated from package metadata and the lockfile.
- Committing it makes the repository unnecessarily large.

### **npm install vs npm ci**

These commands are often asked in interviews.

`npm install`

```
npm install
```

- Installs dependencies.
- Can update the lockfile when needed.
- Commonly used during development.

`npm ci`

```
npm ci
```

- Performs a clean installation based on the lockfile.
- Removes the existing `node_modules` first.
- Does not update the lockfile.
- Fails when package.json and package-lock.json are inconsistent.
- Useful in CI/CD pipelines.

Use `npm ci` when you want a reproducible clean installation.

# **Semantic Versioning**

### **What is semantic versioning?**

A package version often follows:

```
MAJOR.MINOR.PATCH
```

Example:

```
3.5.13
```

- Major: `3`
- Minor: `5`
- Patch: `13`

Meaning:

| Version change  | Typical meaning                  |
| --------------- | -------------------------------- |
| 3.5.13 → 4.0.0  | Breaking changes                 |
| 3.5.13 → 3.6.0  | New backward-compatible features |
| 3.5.13 → 3.5.14 | Backward-compatible bug fixes    |

These are versioning conventions. Always check a package's release notes.

### **What do&#x20;**`^`**&#x20;and&#x20;**`~`**&#x20;mean?**

Suppose you have:

```
{
  "dependencies": {
    "vue": "^3.5.0",
    "axios": "~1.7.0"
  }
}
```

`^3.5.0`

Allows compatible updates that do not change the major version, so versions from `3.5.0` up to, but not including, `4.0.0` are allowed.

`~1.7.0`

Allows patch updates from `1.7.0` up to, but not including, `1.8.0`.

Exact installation still depends on the lockfile and npm's resolution process.

Other version formats:

```
{
  "dependencies": {
    "example-a": "1.2.3",
    "example-b": "*"
  }
}
```

- `1.2.3`: exact version.
- `*`: any version matching the package's published version range rules.

Avoid using unrestricted version ranges for critical production dependencies.

# **Vite and Development Servers**

### **What is Vite?**

Vite is a frontend development and build tool.

It provides:

- A local development server.
- Fast development updates.
- Dependency optimization.
- Production builds.
- Support for frameworks such as Vue and React.

You used Vite when creating your Vue application.

```
npm create vite@latest
```

Then:

```
npm install
npm run dev
```

Vite starts a local development server.

You might see an address like:

```
http://localhost:5173/
```

This lets you view your application in the browser.

### **What is Hot Module Replacement?**

HMR stands for Hot Module Replacement.

Imagine you change this:

```
console.log("Hello");
```

to:

```
console.log("Hello World");
```

Without HMR, the development page might need a full reload.

With HMR, Vite updates the affected module in the browser when possible.

In Vue, the Vue plugin supports component updates while preserving some application state.

HMR improves development speed.

It is a development feature, not a production feature.

### **What happens when you run npm run build?**

Your project source code is not normally deployed directly as-is.

The build tool processes it.

For example:

```
npm run build
```

Vite creates production output, typically in:

```
dist/
```

The output contains the files needed to deploy your frontend application.

Example:

```
dist/
│
├── index.html
└── assets/
    ├── index-a8d23.js
    └── index-b91f2.css
```

The exact output depends on your project and build configuration.

# **Bundling, Transpilation and Minification**

These three terms are related, but they mean different things.

### **What is bundling?**

Bundling combines and processes application modules and their dependencies into output files suitable for deployment.

Suppose your project has:

```
src/
├── main.js
├── employee.js
├── salary.js
└── dashboard.js
```

`main.js` imports the other modules.

The build tool follows these imports and creates optimized output bundles or chunks.

Why?

- Reduces the number of files the browser needs to manage.
- Organizes application dependencies.
- Supports code splitting.
- Enables optimization.

Modern builds do not always produce one single bundle. They often produce multiple chunks.

### **What is transpilation?**

Transpilation converts source code into another form of code.

For example, you might write newer JavaScript syntax:

```
const employee = {
    name: "Rahul"
};
```

A transpiler can transform certain newer language features into syntax supported by older browsers.

Tools such as Babel perform JavaScript transpilation.

Important distinction:

Transpilation does not automatically provide every missing browser feature.

For example, transforming syntax does not automatically add missing APIs such as `Promise` or `Array.prototype.includes()`.

Those require polyfills or alternative implementations when targeting older environments.

### **What is minification?**

Minification reduces the size of code by removing unnecessary characters and applying safe transformations.

Before:

```
function calculateSalary(salary, bonus) {
    return salary + bonus;
}
```

After minification, it might look like:

```
function a(b,c){return b+c}
```

The actual output depends on the minifier.

Benefits:

- Smaller JavaScript files.
- Less data transferred.
- Often faster downloads.

Minification does not guarantee faster execution in every case. Its primary goal is reducing output size.

### **What is tree shaking?**

Tree shaking removes unused code from the production build.

Example:

```
// math.js

export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}
```

Your application imports only:

```
import { add } from "./math.js";

console.log(add(10, 20));
```

A production bundler can remove the unused `subtract()` function when it can safely determine it is unused.

This is called tree shaking.

ES Module imports and exports make static analysis easier.

However, side effects and dynamic patterns can limit tree shaking.

### **What is code splitting?**

Code splitting divides application code into smaller chunks.

Instead of downloading every page's JavaScript immediately, the application can load some code only when needed.

Example:

```
async function openReports() {
    const module = await import("./reports.js");

    module.showReports();
}
```

The `import()` expression loads the module dynamically.

This is useful for large applications.

In Vue, route-level lazy loading is a common example:

```
const ReportsPage = () => import("./pages/ReportsPage.vue");
```

The Reports page can be loaded when the user navigates to that route.

# **ESLint and Prettier**

### **What is ESLint?**

ESLint is a JavaScript linting tool.

It identifies potential errors and code-quality issues.

Example:

```
const employeeName = "Rahul";

console.log(employeeNmae);
```

The variable name is misspelled.

ESLint can identify the undefined variable.

Other checks include:

- Unused variables.
- Unreachable code.
- Suspicious conditions.
- Inconsistent coding practices.
- Certain unsafe patterns.

ESLint helps maintain code quality.

### **What is Prettier?**

Prettier is a code formatter.

It automatically formats code into a consistent style.

Before:

```
const employee={name:"Rahul",salary:45000}
```

After formatting:

```
const employee = {
    name: "Rahul",
    salary: 45000
};
```

Prettier focuses on formatting.

ESLint focuses on code-quality rules and potential problems.

Some ESLint rules also relate to formatting, but many teams configure ESLint and Prettier together to avoid conflicting rules.

### **ESLint vs Prettier**

| ESLint                            | Prettier                              |
| --------------------------------- | ------------------------------------- |
| Finds code-quality problems       | Formats code                          |
| Identifies unused variables       | Fixes indentation                     |
| Detects undefined variables       | Standardizes quotes and spacing       |
| Checks configured coding rules    | Standardizes code layout              |
| Can automatically fix some issues | Automatically formats supported files |

Both tools are useful in professional projects.

# **How the complete build process works**

Consider your Vue Employee Management System.

You write code in:

```
src/
├── components/
├── views/
├── assets/
├── App.vue
└── main.js
```

A simplified development and production workflow looks like this:

## **Frontend development workflow**

### **Source code**

Vue, JavaScript, CSS, HTML

### **Development tools**

ESLint, Prettier, tests

### **Vite build process**

Module processing, bundling, code splitting, minification, tree shaking

### **Production output**

Optimized files in dist/

### **Deployment**

Static hosting or web server

This is a conceptual workflow. The exact order and tools vary by project configuration.

### **What happens in your project?**

| Command           | Purpose                             |
| ----------------- | ----------------------------------- |
| `npm install`     | Installs dependencies               |
| `npm run dev`     | Starts development server           |
| `npm run build`   | Creates production build            |
| `npm run preview` | Previews production build locally   |
| `git add .`       | Stages changes                      |
| `git commit`      | Saves a local commit                |
| `git push`        | Pushes commits to remote repository |

# **Interview Questions and Answers**

### **Q1. What is the difference between Node.js and JavaScript?**

JavaScript is a programming language.

Node.js is a runtime environment that executes JavaScript outside the browser.

### **Q2. What is npm?**

npm is a package manager used to install, manage and execute packages and scripts.

### **Q3. What is package.json?**

It stores project metadata, dependency declarations, version information and scripts.

### **Q4. Why do we need package-lock.json?**

It records exact dependency resolutions so installations remain consistent across machines.

### **Q5. Why should node_modules not be committed to Git?**

It contains installed packages and can be recreated from package.json and package-lock.json.

### **Q6. What is the difference between npm install and npm ci?**

`npm install` installs dependencies and can update the lockfile.

`npm ci` performs a clean, lockfile-based installation and fails if the dependency declarations and lockfile are inconsistent.

### **Q7. What is Vite?**

Vite is a frontend development and build tool. It provides a development server and creates production builds.

### **Q8. What is HMR?**

Hot Module Replacement updates changed modules during development without requiring a full page reload when possible.

### **Q9. What is bundling?**

Bundling processes application modules and dependencies into output files for deployment.

### **Q10. What is transpilation?**

Transpilation converts source code into another form of code, often to support older JavaScript syntax targets.

### **Q11. What is minification?**

Minification reduces code size by removing unnecessary characters and applying safe transformations.

### **Q12. What is tree shaking?**

Tree shaking removes unused code from production output when the build tool can determine it is safe.

### **Q13. What is code splitting?**

Code splitting divides application code into smaller chunks that can be loaded when needed.

### **Q14. What is the difference between ESLint and Prettier?**

ESLint checks code quality and potential problems. Prettier formats code consistently.

### **Q15. Why do we use environment variables?**

They allow configuration to differ between development, testing and production.

For example:

```
VITE_API_BASE_URL=https://api.example.com
```

In Vite, client-exposed environment variables normally use the `VITE_` prefix.

Important security point: Anything exposed through frontend environment variables becomes part of the client application. Never put passwords, private API keys or other secrets there.

# **Practical Project Exercise**

Your current project already uses Vite.

Open your Employee Management System folder in VS Code.

Run these commands:

```
npm run dev
```

Then stop the server and run:

```
npm run build
```

Check whether Vite creates the `dist` folder.

Next, open your `package.json` and identify:

1. Project name.
2. Dependencies.
3. Dev dependencies.
4. Available scripts.
5. Project module type, if declared.

You do not need to install additional packages for this exercise.


## **Final Assessment**

# **Section 1: JavaScript language fundamentals**

### **Q1. What is the difference between&#x20;**`undefined`**&#x20;and an undeclared variable?**

`undefined` means a variable exists but has no assigned value.

An undeclared variable has no accessible declaration in the current scope.

```
let employee;

console.log(employee); // undefined

console.log(salary);   // ReferenceError
```

### **Q2. What is the difference between&#x20;**`Object.is()`**&#x20;and&#x20;**`===`**?**

Both compare values, but they differ in two important edge cases.

```
console.log(NaN === NaN);       // false
console.log(Object.is(NaN, NaN)); // true

console.log(+0 === -0);         // true
console.log(Object.is(+0, -0)); // false
```

Use `Object.is()` when you need these distinctions.

### **Q3. What is the difference between&#x20;**`null`**&#x20;and an empty object?**

```
const a = null;
const b = {};

console.log(a); // null
console.log(b); // {}
```

- `null` represents an intentional absence of an object value.
- `{}` is an existing object with no own properties.

### **Q4. What is the difference between&#x20;**`for...in`**&#x20;and&#x20;**`for...of`**?**

`for...in` iterates over enumerable property keys.

`for...of` iterates over values from an iterable.

```
const employees = ["Rahul", "Priya"];

for (const index in employees) {
    console.log(index);
}

// 0
// 1

for (const employee of employees) {
    console.log(employee);
}

// Rahul
// Priya
```

Use `for...of` for array values. Be careful with `for...in` because it can include inherited enumerable properties.

### **Q5. What is the difference between&#x20;**`Object.keys()`**&#x20;and&#x20;**`Reflect.ownKeys()`**?**

```
const id = Symbol("id");

const employee = {
    name: "Rahul",
    [id]: 101
};

console.log(Object.keys(employee));
// ["name"]

console.log(Reflect.ownKeys(employee));
// ["name", Symbol(id)]
```

`Object.keys()` returns own enumerable string keys.

`Reflect.ownKeys()` returns all own string and Symbol keys, including non-enumerable ones.

# **Section 2: Functions and objects**

### **Q6. What is the difference between a function declaration and a function expression?**

Function declaration:

```
function greet() {
    return "Hello";
}
```

Function expression:

```
const greet = function () {
    return "Hello";
};
```

Function declarations are initialized during the relevant scope's instantiation phase and can generally be called before their declaration in that scope.

Function expressions depend on the variable declaration and assignment.

### **Q7. What is the difference between&#x20;**`Object.create()`**&#x20;and a class constructor?**

`Object.create()` creates an object with a specified prototype.

```
const employeePrototype = {
    greet() {
        console.log("Hello");
    }
};

const employee = Object.create(employeePrototype);

employee.greet();
```

A class provides a structured syntax for creating objects and defining methods and inheritance.

```
class Employee {
    greet() {
        console.log("Hello");
    }
}

const employee = new Employee();

employee.greet();
```

Both use JavaScript's prototype system.

### **Q8. What happens when you use&#x20;**`delete`**&#x20;on an object property?**

```
const employee = {
    name: "Rahul",
    salary: 45000
};

delete employee.salary;

console.log(employee);
```

Output:

```
{ name: "Rahul" }
```

`delete` removes a configurable own property.

It does not delete a variable declaration.

### **Q9. What is the difference between&#x20;**`Object.freeze()`**&#x20;and&#x20;**`const`**?**

```
const employee = {
    name: "Rahul"
};

employee.name = "Priya"; // Allowed

employee = {}; // TypeError
```

`const` prevents reassignment of the variable binding.

`Object.freeze()` prevents modification of an object's own properties at the top level.

```
const employee = Object.freeze({
    name: "Rahul"
});

employee.name = "Priya"; // Fails to modify
```

Freezing is shallow unless you recursively freeze nested objects.

# **Section 3: Asynchronous JavaScript**

### **Q10. What is the difference between a microtask and a task?**

Microtasks include:

- Promise callbacks.
- `queueMicrotask()` callbacks.
- MutationObserver callbacks.

Tasks include:

- Timer callbacks.
- Many user interaction event callbacks.
- Other host-scheduled tasks.

After a task completes, the browser generally processes the microtask queue before proceeding to a rendering opportunity or another task.

Example:

```
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```

Output:

```
A
D
C
B
```

Why?

1. Synchronous code runs first.
2. The Promise callback enters the microtask queue.
3. The timer callback enters a task queue.
4. Microtasks run before the next timer task.

### **Q11. Does&#x20;**`setTimeout(fn, 0)`**&#x20;execute immediately?**

No.

It schedules a timer callback for a later task.

The callback runs after the current synchronous work and relevant microtasks, subject to browser scheduling and timer rules.

### **Q12. What is the difference between&#x20;**`Promise.all()`**&#x20;and&#x20;**`Promise.allSettled()`**?**

`Promise.all()` rejects when one input rejects.

`Promise.allSettled()` waits until every input settles and reports each outcome.

```
const results = await Promise.allSettled([
    Promise.resolve("Success"),
    Promise.reject("Failed")
]);

console.log(results);
```

The result contains one fulfilled entry and one rejected entry.

### **Q13. What is the difference between concurrency and parallelism?**

Concurrency means multiple operations make progress during overlapping periods.

Parallelism means multiple operations execute at the same time.

For example:

- JavaScript can manage multiple asynchronous network requests concurrently.
- Web Workers can execute JavaScript in separate threads, allowing parallel computation.

### **Q14. What is a race condition in frontend applications?**

A race condition occurs when the order of asynchronous completion affects the result.

Example:

- Search request A starts.
- Search request B starts.
- B finishes first.
- A finishes later and overwrites B's result.

Use cancellation, request identifiers or latest-result checks to prevent stale updates.

# **Section 4: Browser and DOM**

### **Q15. What is the difference between the DOM and BOM?**

DOM means Document Object Model.

It represents the document as a tree of nodes.

BOM means Browser Object Model.

It refers broadly to browser-provided objects such as:

- `window`
- `location`
- `history`
- `navigator`
- `screen`

The DOM provides document manipulation APIs. The BOM provides browser environment APIs.

### **Q16. What is the difference between&#x20;**`DOMContentLoaded`**&#x20;and&#x20;**`load`**?**

`DOMContentLoaded` fires after the HTML has been parsed and deferred scripts have executed.

`load` fires after the page and its dependent resources, such as images and stylesheets, have loaded.

```
document.addEventListener("DOMContentLoaded", () => {
    console.log("HTML parsed");
});

window.addEventListener("load", () => {
    console.log("Page resources loaded");
});
```

### **Q17. What is event delegation?**

Event delegation attaches one listener to a parent instead of attaching listeners to many child elements.

```
document.querySelector("#employeeList")
    .addEventListener("click", (event) => {

        const button = event.target.closest(".delete-button");

        if (!button) return;

        console.log("Delete employee");
    });
```

This also works for matching child elements added later.

### **Q18. What causes layout thrashing?**

Repeatedly alternating DOM writes and layout-dependent reads can force the browser to calculate layout repeatedly.

Problematic pattern:

```
element.style.width = "200px";

console.log(element.offsetWidth);

element.style.height = "100px";

console.log(element.offsetHeight);
```

A better approach is to group DOM writes and perform necessary reads separately.

This reduces unnecessary layout calculations.

# **Section 5: Networking and security**

### **Q19. What is the difference between HTTP and HTTPS?**

HTTP is an application-layer protocol used for web communication.

HTTPS is HTTP protected by TLS.

TLS provides:

- Encryption.
- Integrity protection.
- Server authentication through certificates.

### **Q20. What is the difference between 401 and 403?**

`401 Unauthorized` means valid authentication credentials are missing or not accepted.

`403 Forbidden` means the server refuses access to the requested resource.

The user might be authenticated but lack permission.

### **Q21. Does CORS protect an API from unauthorized access?**

No.

CORS controls whether browser JavaScript from one origin is allowed to read responses from another origin.

It does not replace server-side authentication or authorization.

An API must validate access independently.

### **Q22. What is the difference between XSS and CSRF?**

XSS injects malicious script into a trusted website's execution context.

CSRF tricks a user's browser into sending an unwanted authenticated request to another site.

Defences differ:

- XSS: safe output handling, sanitization, CSP.
- CSRF: SameSite cookies, CSRF tokens and origin checks.

# **Section 6: Data, storage and memory**

### **Q23. What is the difference between localStorage and IndexedDB?**

| localStorage                   | IndexedDB                            |
| ------------------------------ | ------------------------------------ |
| Synchronous API                | Asynchronous API                     |
| Stores strings                 | Stores structured data               |
| Simple key-value storage       | Object stores and indexes            |
| Suitable for small preferences | Suitable for larger application data |

### **Q24. What causes a memory leak?**

A memory leak occurs when an application retains objects that it no longer needs.

Examples:

- Unremoved event listeners.
- Unclosed timers or intervals.
- Growing collections.
- Detached DOM elements retained by references.
- Closures holding unnecessary data.

### **Q25. What is garbage collection?**

Garbage collection is automatic memory management.

A JavaScript engine identifies objects that are no longer reachable from its roots and reclaims their memory.

Circular references alone do not cause memory leaks in modern reachability-based garbage collectors.

# **Section 7: Build tools and project workflow**

### **Q26. What is the difference between development and production builds?**

Development builds prioritize fast feedback, debugging and source updates.

Production builds prioritize optimized output, smaller files and deployment.

### **Q27. What is tree shaking?**

Tree shaking removes unused code from a production build when the bundler can determine it is safe.

### **Q28. What is the difference between a dependency and a devDependency?**

A dependency is needed by the application at runtime.

A devDependency is primarily needed during development, testing or building.

### **Q29. Why should environment variables not contain frontend secrets?**

Vite-exposed variables are included in the client application.

Users can inspect the generated JavaScript and discover those values.

Never put private credentials or secret API keys in frontend environment variables.

# **Section 8: Coding readiness**

These final problems check whether you understand the main JavaScript building blocks used in coding interviews.

### **Q30. Find the first non-repeating character.**

Input:

```
"swiss"
```

Expected output:

```
w
```

Solution:

```
function firstNonRepeating(str) {
    const frequency = new Map();

    for (const char of str) {
        frequency.set(
            char,
            (frequency.get(char) || 0) + 1
        );
    }

    for (const char of str) {
        if (frequency.get(char) === 1) {
            return char;
        }
    }

    return null;
}

console.log(firstNonRepeating("swiss"));
```

Explanation:

1. Count every character.
2. Traverse the string again.
3. Return the first character with frequency one.

Time complexity: O(n).

Auxiliary space: O(k), where k is the number of distinct characters.

### **Q31. Remove duplicates from an array.**

Input:

```
[1, 2, 2, 3, 4, 4, 5]
```

Expected output:

```
[1, 2, 3, 4, 5]
```

Solution:

```
function removeDuplicates(arr) {
    return [...new Set(arr)];
}

console.log(removeDuplicates([1, 2, 2, 3, 4, 4, 5]));
```

Explanation:

A Set stores unique values and preserves their insertion order.

Time complexity: Expected O(n).

Auxiliary space: O(n).

### **Q32. Find the second-largest distinct number.**

Input:

```
[10, 5, 20, 8, 20, 15]
```

Expected output:

```
15
```

Solution:

```
function secondLargest(arr) {
    let largest = -Infinity;
    let second = -Infinity;

    for (const num of arr) {
        if (num > largest) {
            second = largest;
            largest = num;
        } else if (num < largest && num > second) {
            second = num;
        }
    }

    return second === -Infinity ? null : second;
}

console.log(secondLargest([10, 5, 20, 8, 20, 15]));
```

Explanation:

- Track the largest number.
- Track the second-largest distinct number.
- Update both as you traverse the array.

Time complexity: O(n).

Auxiliary space: O(1).

This solution assumes the input contains finite numbers. It returns `null` when there is no second-largest distinct value.

### **Q33. Check whether two strings are anagrams.**

Input:

```
"listen"
"silent"
```

Expected output:

```
true
```

Solution:

```
function areAnagrams(str1, str2) {
    if (str1.length !== str2.length) {
        return false;
    }

    const frequency = new Map();

    for (const char of str1) {
        frequency.set(
            char,
            (frequency.get(char) || 0) + 1
        );
    }

    for (const char of str2) {
        const count = frequency.get(char) || 0;

        if (count === 0) {
            return false;
        }

        frequency.set(char, count - 1);
    }

    return true;
}

console.log(areAnagrams("listen", "silent"));
```

Explanation:

1. Count the characters in the first string.
2. Decrease the counts using the second string.
3. If a character is missing, return false.
4. Otherwise, the strings are anagrams.

Time complexity: O(n).

Auxiliary space: O(k), where k is the number of distinct characters.

This version compares exact characters and case. It does not normalize spaces, punctuation or letter case.


## **JavaScript Internationalization and Unicode Text Processing**

Let's start with a basic problem.

Suppose you have this JavaScript string:

```
const text = "Hello 😊";
console.log(text.length);
```

You might expect the length to be `7`, because it contains five letters, one space and one emoji.

But JavaScript prints:

```
8
```

Why?

To understand this, we need to learn how JavaScript stores and processes text.

## **How JavaScript represents strings**

JavaScript uses UTF-16 encoding to represent strings.

UTF-16 represents text using 16-bit code units.

A code unit is a basic unit JavaScript uses when storing and processing a string.

Consider:

```
const name = "A";

console.log(name.length); // 1
```

The letter `A` uses one UTF-16 code unit.

Now consider:

```
const emoji = "😊";

console.log(emoji.length); // 2
```

The emoji uses two UTF-16 code units.

This explains why `length` does not always return the number of visible characters.

## **Unicode, code points and code units**

These three terms are important.

Unicode

Unicode is a universal standard that assigns a unique number to characters used by different writing systems.

Examples:

- `A` has Unicode code point U+0041.
- `₹` has Unicode code point U+20B9.
- `😊` has Unicode code point U+1F60A.

Code point

A code point is the number assigned to a Unicode character.

JavaScript provides `codePointAt()` to retrieve a code point.

```
const text = "😊";

console.log(text.codePointAt(0).toString(16));
// 1f60a
```

Code unit

A code unit is the 16-bit unit used by UTF-16.

JavaScript provides `charCodeAt()` to retrieve a code unit.

```
const text = "😊";

console.log(text.charCodeAt(0).toString(16));
// d83d

console.log(text.charCodeAt(1).toString(16));
// de0a
```

The emoji is represented by two code units called a surrogate pair.

**How the emoji is represented**

# **D83D**

High surrogate

# **DE0A**

Low surrogate

Together, these two code units represent 😊, Unicode code point U+1F60A.

## **Why string.length sometimes gives unexpected results**

Let's compare three strings.

```
const a = "A";
const b = "😊";
const c = "𐐷";

console.log(a.length); // 1
console.log(b.length); // 2
console.log(c.length); // 2
```

The first character uses one code unit. The other two use surrogate pairs.

Remember:

`string.length` counts UTF-16 code units, not visible characters.

## **Iterating over Unicode characters**

A common mistake is using a traditional `for` loop.

```
const text = "A😊B";

for (let i = 0; i < text.length; i++) {
    console.log(text[i]);
}
```

Output:

```
A
� 
�
B
```

The emoji gets split into its two surrogate halves.

Use `for...of` instead.

```
const text = "A😊B";

for (const char of text) {
    console.log(char);
}
```

Output:

```
A
😊
B
```

`for...of` iterates over Unicode code points rather than individual UTF-16 code units.

You can also use the spread operator:

```
const text = "A😊B";

console.log([...text]);
// ["A", "😊", "B"]

console.log([...text].length);
// 3
```

Important distinction: even code-point iteration does not always count user-perceived characters correctly. Some visible characters consist of multiple Unicode code points. We'll cover those next.

## **Practical coding example**

Problem: Count Unicode code points in a string.

Solution:

```
function countCharacters(text) {
    return [...text].length;
}

console.log(countCharacters("Hello"));
// 5

console.log(countCharacters("Hello 😊"));
// 7

console.log(countCharacters("A😊B"));
// 3
```

Explanation:

1. `[...text]` converts the string into an array of Unicode code points.
2. `.length` counts the array elements.
3. This avoids splitting surrogate pairs.

Complexity:

- Time: O(n)
- Space: O(n)

Here, n represents the number of Unicode code points.

## **Interview questions with answers**

Q1. What is the difference between `charAt()` and `codePointAt()`?

Answer:

`charAt()` returns a string containing one UTF-16 code unit.

`codePointAt()` returns the Unicode code point beginning at the specified UTF-16 index.

```
const text = "😊";

console.log(text.charAt(0)); 
// First surrogate half

console.log(text.codePointAt(0));
// 128522
```

Q2. Why does `"😊".length` return 2?

Answer:

Because the emoji is outside the Basic Multilingual Plane and UTF-16 represents it using two code units.

Q3. Does `[...text].length` always give the number of visible characters?

Answer:

No. It counts Unicode code points. A visible character sometimes consists of multiple code points.

Q4. Which is better for Unicode iteration, a traditional `for` loop or `for...of`?

Answer:

`for...of` is better because it iterates over code points and preserves surrogate pairs.

## **Important topic: Code points vs visible characters**

Consider these strings:

```
const text1 = "é";
const text2 = "e\u0301";
```

They look identical on screen.

But their internal representations differ.

- `text1` uses one Unicode code point, U+00E9.
- `text2` uses two code points: U+0065 and U+0301.

The second string combines the letter `e` with a combining acute accent.

```
console.log(text1.length); // 1
console.log(text2.length); // 2

console.log([...text1].length); // 1
console.log([...text2].length); // 2
```

This introduces another concept: grapheme clusters.

A grapheme cluster represents a user-perceived character. It might contain one or multiple Unicode code points.

JavaScript provides `Intl.Segmenter` to split text into grapheme clusters.

```
const text = "e\u0301";

const segmenter = new Intl.Segmenter(
    "en",
    { granularity: "grapheme" }
);

const characters = [...segmenter.segment(text)];

console.log(characters.length);
// 1
```

This correctly counts the combined `é` as one visible character.

Another example:

```
const text = "😊👨‍👩‍👧‍👦";

const segmenter = new Intl.Segmenter(
    "en",
    { granularity: "grapheme" }
);

console.log([...segmenter.segment(text)].length);
// 2
```

The family emoji contains multiple code points joined together, but it is one grapheme cluster.

**Three different ways to count text**

| Method             | What it counts      |
| ------------------ | ------------------- |
| `text.length`      | UTF-16 code units   |
| `[...text].length` | Unicode code points |
| `Intl.Segmenter`   | Grapheme clusters   |

## **Practical interview problem**

Problem: Write a function that counts the number of user-perceived characters in a string.

Solution:

```
function countVisibleCharacters(text) {
    const segmenter = new Intl.Segmenter(
        undefined,
        { granularity: "grapheme" }
    );

    return [...segmenter.segment(text)].length;
}

console.log(countVisibleCharacters("Hello"));
// 5

console.log(countVisibleCharacters("😊"));
// 1

console.log(countVisibleCharacters("e\u0301"));
// 1

console.log(countVisibleCharacters("👨‍👩‍👧‍👦"));
// 1
```

Explanation:

- `Intl.Segmenter` splits text into grapheme clusters.
- `granularity: "grapheme"` requests user-perceived character boundaries.
- The spread operator converts the segments into an array.
- `.length` returns the number of segments.

Time complexity: O(n), where n is the length of the input text.

Space complexity: O(n) for the resulting array.

## **Unicode normalization**

Two strings sometimes look identical but have different internal representations.

For example:

```
const text1 = "é";
const text2 = "e\u0301";

console.log(text1 === text2);
// false
```

Why?

- `text1` contains one code point: U+00E9.
- `text2` contains two code points: U+0065 and U+0301.

JavaScript compares their underlying string sequences. It does not automatically treat them as equivalent.

This creates problems in:

- Search functionality.
- Username comparisons.
- Duplicate detection.
- Text validation.
- Sorting and filtering.

### **The&#x20;**`normalize()`**&#x20;method**

JavaScript provides `String.prototype.normalize()`.

It supports four normalization forms:

| Form | Meaning                     |
| ---- | --------------------------- |
| NFC  | Canonical composition       |
| NFD  | Canonical decomposition     |
| NFKC | Compatibility composition   |
| NFKD | Compatibility decomposition |

Let's understand each one.

### **NFC: Canonical Composition**

NFC combines characters into a composed form where one exists.

```
const text = "e\u0301";

const result = text.normalize("NFC");

console.log(result);
console.log(result === "é");
// true
```

### **NFD: Canonical Decomposition**

NFD decomposes characters into their canonical components.

```
const text = "é";

const result = text.normalize("NFD");

console.log([...result]);
// ["e", "́"]
```

The accented character becomes a base letter and a combining accent.

### **NFKC: Compatibility Composition**

NFKC also handles compatibility characters.

For example, some full-width characters have compatibility equivalents.

```
const text = "ＡＢＣ";

console.log(text.normalize("NFKC"));
// ABC
```

### **NFKD: Compatibility Decomposition**

NFKD decomposes compatibility characters into their compatibility equivalents.

```
const text = "Ａ";

console.log(text.normalize("NFKD"));
// A
```

### **When should you use normalization?**

For ordinary text search, NFC is a sensible default when you want canonically equivalent text to compare consistently.

```
function areEquivalent(a, b) {
    return a.normalize("NFC") === b.normalize("NFC");
}

console.log(areEquivalent("é", "e\u0301"));
// true
```

For compatibility matching, NFKC or NFKD might help. But they can change distinctions that matter.

For example, compatibility normalization can turn certain presentation or formatting characters into ordinary characters. Do not apply it blindly to passwords, legal text, source code or identifiers.

Normalization also does not remove accents.

```
const text = "café";

console.log(text.normalize("NFD"));
// Still displays café
```

To remove combining marks for a search feature, you need an additional step:

```
function removeAccents(text) {
    return text
        .normalize("NFD")
        .replace(/\p{M}/gu, "");
}

console.log(removeAccents("café"));
// cafe
```

This is a search-oriented transformation. It is not appropriate for every language or every text-processing task.

## **Advanced Unicode regular expressions**

JavaScript regular expressions support Unicode property escapes.

These help you identify character categories across writing systems.

### **Common Unicode properties**

| Pattern | Matches         |
| ------- | --------------- |
| `\p{L}` | Letters         |
| `\p{N}` | Numbers         |
| `\p{M}` | Combining marks |
| `\p{P}` | Punctuation     |
| `\p{S}` | Symbols         |
| `\p{Z}` | Separators      |

Use the `u` flag for Unicode-aware matching.

```
const text = "Hello नमस्ते 123";

const letters = text.match(/\p{L}+/gu);

console.log(letters);
// ["Hello", "नमस्ते"]
```

The `+` means one or more consecutive matching characters.

### **Match numbers from different writing systems**

```
const text = "Price: 123, मूल्य: १२३";

console.log(text.match(/\p{N}+/gu));
// ["123", "१२३"]
```

This is more comprehensive than ASCII-only digit matching.

### **Match Greek letters**

```
const text = "Hello Ελληνικά";

console.log(text.match(/\p{Script=Greek}+/gu));
// ["Ελληνικά"]
```

### **Why&#x20;**`\w`**&#x20;and&#x20;**`\d`**&#x20;are limited**

Many developers assume:

- `\w` matches every language's letters.
- `\d` matches every writing system's digits.

That is not a safe assumption.

In ordinary JavaScript regex usage:

- `\w` primarily matches ASCII letters, digits and underscore.
- `\d` matches ASCII digits `0` through `9`.

For Unicode letters and numbers, use property escapes.

### **The&#x20;**`u`**&#x20;and&#x20;**`v`**&#x20;flags**

The `u` flag enables Unicode-aware regex behavior.

Modern JavaScript also supports the `v` flag, which adds advanced Unicode set operations and string-property matching.

Use `v` only when your target JavaScript environments support it.

## **Locale-sensitive case conversion**

Consider the letter `I`.

In English:

```
console.log("INDIGO".toLowerCase());
// indigo
```

But Turkish has two different lowercase forms:

- `I` becomes `ı`.
- `İ` becomes `i`.

Use `toLocaleLowerCase()` when locale-specific casing matters.

```
console.log("INDIGO".toLocaleLowerCase("tr"));
// ındıgo

console.log("İSTANBUL".toLocaleLowerCase("tr"));
// istanbul
```

Compare it with:

```
console.log("INDIGO".toLowerCase());
// indigo
```

The result differs.

### `toLowerCase()`**&#x20;vs&#x20;**`toLocaleLowerCase()`

| Method                | Purpose                               |
| --------------------- | ------------------------------------- |
| `toLowerCase()`       | General Unicode lowercase conversion  |
| `toLocaleLowerCase()` | Locale-sensitive lowercase conversion |

Uppercase has the same distinction:

```
console.log("istanbul".toLocaleUpperCase("tr"));
// ISTANBUL
```

### **Important Greek example**

Greek sigma has different lowercase forms depending on its position.

```
console.log("ΟΣ".toLowerCase());
// ος
```

The final sigma is `ς`, while the normal lowercase sigma is `σ`.

This is an example of context-sensitive casing.

### **Case conversion is not full Unicode case folding**

Case folding is a more comprehensive process used for caseless text comparison.

Lowercasing does not always produce a universal case-insensitive comparison key.

For example, the German letter `ß` has special uppercase behavior:

```
console.log("straße".toUpperCase());
// STRASSE
```

For internationalized search, define your matching rules carefully. Lowercasing alone is not a complete solution.

## **Locale-aware sorting with Intl.Collator**

Suppose you sort employee names:

```
const names = ["Zara", "Álvaro", "Ana", "Ömer"];

console.log(names.sort());
```

JavaScript's default sorting compares strings by UTF-16 code units. It does not automatically follow the alphabetic rules of a particular language.

Use `Intl.Collator`.

```
const names = ["Zara", "Álvaro", "Ana", "Ömer"];

const collator = new Intl.Collator("en");

names.sort((a, b) => collator.compare(a, b));

console.log(names);
```

The collator applies locale-specific comparison rules.

### **Numeric sorting**

Consider:

```
const versions = ["Item 10", "Item 2", "Item 1"];

versions.sort();

console.log(versions);
```

Lexicographic sorting does not give the expected numeric order.

Use:

```
const collator = new Intl.Collator("en", {
    numeric: true
});

versions.sort(collator.compare);

console.log(versions);
// ["Item 1", "Item 2", "Item 10"]
```

### **Sensitivity options**

`Intl.Collator` supports several comparison settings.

| Option    | Behavior                                        |
| --------- | ----------------------------------------------- |
| `base`    | Ignores differences in base letters and accents |
| `accent`  | Considers accents, ignores case                 |
| `case`    | Considers case, generally ignores accents       |
| `variant` | Considers both case and accents                 |

Example:

```
const collator = new Intl.Collator("en", {
    sensitivity: "base"
});

console.log(collator.compare("cafe", "café"));
// 0
```

A result of `0` means the strings compare as equivalent under the selected options.

### **Practical employee sorting**

```
const employees = [
    { name: "Zara", salary: 50000 },
    { name: "Álvaro", salary: 60000 },
    { name: "Ana", salary: 45000 }
];

const collator = new Intl.Collator("en", {
    sensitivity: "base"
});

employees.sort((a, b) =>
    collator.compare(a.name, b.name)
);

console.log(employees);
```

This is useful when your application displays names from different languages.

Remember, `sort()` mutates the original array. Use `[...employees].sort(...)` when you need to preserve it.

## **Advanced number formatting with Intl.NumberFormat**

Avoid manually adding commas or currency symbols.

Different locales follow different formatting rules.

```
const number = 1234567.89;

console.log(
    new Intl.NumberFormat("en-IN").format(number)
);
// 12,34,567.89

console.log(
    new Intl.NumberFormat("en-US").format(number)
);
// 1,234,567.89
```

### **Currency formatting**

```
const salary = 75000;

const formatter = new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR"
});

console.log(formatter.format(salary));
// ₹75,000.00
```

### **Percentage formatting**

```
const formatter = new Intl.NumberFormat("en-IN", {
    style: "percent"
});

console.log(formatter.format(0.25));
// 25%
```

Notice that `0.25` becomes `25%`.

### **Unit formatting**

```
const formatter = new Intl.NumberFormat("en-US", {
    style: "unit",
    unit: "kilometer",
    unitDisplay: "long"
});

console.log(formatter.format(25));
// 25 kilometers
```

### **Controlling decimal places**

```
const formatter = new Intl.NumberFormat("en-IN", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
});

console.log(formatter.format(1234.5));
// 1,234.50
```

### **Significant digits**

Significant digits control the total number of meaningful digits.

```
const formatter = new Intl.NumberFormat("en-US", {
    maximumSignificantDigits: 4
});

console.log(formatter.format(12345.678));
// 12,350
```

### **formatToParts()**

Sometimes you need the individual components of a formatted number.

```
const formatter = new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR"
});

console.log(formatter.formatToParts(75000));
```

The result is an array of objects containing parts such as:

- Currency symbol.
- Integer digits.
- Group separators.
- Decimal separator.
- Fraction digits.

This is useful when building custom financial displays without guessing where separators and currency symbols belong.

## **Advanced date and time formatting**

Use `Intl.DateTimeFormat` instead of manually assembling dates.

```
const date = new Date("2026-12-03T10:30:00Z");

const formatter = new Intl.DateTimeFormat("en-IN", {
    dateStyle: "long",
    timeStyle: "short",
    timeZone: "Asia/Kolkata"
});

console.log(formatter.format(date));
```

The output is localized for India and uses the specified time zone.

### **Why timeZone matters**

The same instant appears at different local times in different time zones.

```
const date = new Date("2026-12-03T10:30:00Z");

const india = new Intl.DateTimeFormat("en-IN", {
    timeZone: "Asia/Kolkata",
    hour: "numeric",
    minute: "2-digit"
});

const london = new Intl.DateTimeFormat("en-GB", {
    timeZone: "Europe/London",
    hour: "numeric",
    minute: "2-digit"
});

console.log(india.format(date));
console.log(london.format(date));
```

Both format the same instant. They display different local times.

Important:

- A locale controls formatting conventions.
- A time zone controls how an instant maps to local clock time.
- A JavaScript `Date` represents an instant in time, not a stored time zone.

### **formatToParts()**

```
const formatter = new Intl.DateTimeFormat("en-IN", {
    day: "2-digit",
    month: "long",
    year: "numeric"
});

console.log(
    formatter.formatToParts(new Date())
);
```

This gives you individual date components for custom rendering.

## **More useful Intl APIs**

JavaScript's internationalization API includes several other useful classes.

### **Intl.RelativeTimeFormat**

Formats relative time.

```
const formatter = new Intl.RelativeTimeFormat("en", {
    numeric: "auto"
});

console.log(formatter.format(-1, "day"));
// yesterday

console.log(formatter.format(2, "day"));
// in 2 days
```

### **Intl.ListFormat**

Formats lists according to locale rules.

```
const formatter = new Intl.ListFormat("en", {
    style: "long",
    type: "conjunction"
});

console.log(formatter.format(["Vue", "React", "Angular"]));
// Vue, React, and Angular
```

It also supports disjunction:

```
const formatter = new Intl.ListFormat("en", {
    type: "disjunction"
});

console.log(formatter.format(["Tea", "Coffee"]));
// Tea or Coffee
```

### **Intl.PluralRules**

Determines the plural category for a number.

```
const rules = new Intl.PluralRules("en");

console.log(rules.select(1));
// one

console.log(rules.select(5));
// other
```

You can use this to select localized messages.

```
function getEmployeeMessage(count) {
    const rules = new Intl.PluralRules("en");

    return rules.select(count) === "one"
        ? `${count} employee`
        : `${count} employees`;
}

console.log(getEmployeeMessage(1));
// 1 employee

console.log(getEmployeeMessage(5));
// 5 employees
```

Different languages have different plural categories. Do not assume every language follows English singular/plural rules.

### **Intl.DisplayNames**

Displays localized names for languages, regions and currencies.

```
const languages = new Intl.DisplayNames("en", {
    type: "language"
});

console.log(languages.of("te"));
// Telugu

console.log(languages.of("hi"));
// Hindi
```

### **Intl.Locale**

Provides information about a locale identifier.

```
const locale = new Intl.Locale("en-IN");

console.log(locale.language);
// en

console.log(locale.region);
// IN
```

### **Intl.Segmenter**

We already used it for grapheme clusters. It also supports word and sentence segmentation.

```
const text = "Hello world. Welcome to JavaScript.";

const segmenter = new Intl.Segmenter("en", {
    granularity: "word"
});

for (const item of segmenter.segment(text)) {
    if (item.isWordLike) {
        console.log(item.segment);
    }
}
```

This is useful for language-aware word segmentation. Splitting on spaces is not sufficient for every writing system.

## **Locale identifiers and language negotiation**

A locale identifier follows the BCP 47 language-tag format.

Examples:

- `en-US`: English, United States.
- `en-IN`: English, India.
- `te-IN`: Telugu, India.
- `hi-IN`: Hindi, India.
- `fr-FR`: French, France.
- `ja-JP`: Japanese, Japan.

You can inspect the browser's preferred languages:

```
console.log(navigator.language);
console.log(navigator.languages);
```

For example, the browser might return:

```
en-IN
["en-IN", "te-IN", "hi-IN"]
```

These values depend on the user's browser settings.

When creating formatters, you can pass a locale explicitly:

```
const formatter = new Intl.NumberFormat("te-IN", {
    style: "currency",
    currency: "INR"
});
```

Or allow the runtime's default locale:

```
const formatter = new Intl.NumberFormat();
```

For production applications, it is often better to use the user's selected application language rather than relying only on the browser default.

## **Unicode security and data quality**

Unicode introduces some subtle security risks.

### **Confusable characters**

Two characters can look similar but have different code points.

For example, Latin `a` and Cyrillic `а` look almost identical.

This creates risks in:

- Usernames.
- Domain names.
- Account identification.
- Search and duplicate detection.

Do not assume two visually similar strings are identical.

### **Bidirectional control characters**

Some Unicode control characters influence how text is displayed from right to left or left to right.

They are useful for legitimate multilingual text, but malicious use can make source code, filenames or messages appear misleading.

### **Practical precautions**

- Normalize text according to a clearly defined policy.
- Validate identifiers on the server.
- Do not treat visual similarity as proof of identity.
- Avoid removing arbitrary Unicode characters.
- Use established internationalization and security libraries for advanced identifier handling.
- Preserve original user text when exact representation matters.

## **Practical Employee Management System example**

Let's combine several concepts.

Requirements:

1. Sort employee names using locale-aware comparison.
2. Display salaries using Indian currency formatting.
3. Display joining dates using Indian date formatting.
4. Count visible characters in employee names.

```
const employees = [
    {
        name: "Ravi",
        salary: 75000,
        joiningDate: "2024-11-15"
    },
    {
        name: "Álvaro",
        salary: 85000,
        joiningDate: "2023-06-10"
    },
    {
        name: "Ananya",
        salary: 65000,
        joiningDate: "2025-01-20"
    }
];

const collator = new Intl.Collator("en-IN", {
    sensitivity: "base"
});

const currencyFormatter = new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR",
    maximumFractionDigits: 0
});

const dateFormatter = new Intl.DateTimeFormat("en-IN", {
    day: "2-digit",
    month: "short",
    year: "numeric",
    timeZone: "Asia/Kolkata"
});

const segmenter = new Intl.Segmenter("en-IN", {
    granularity: "grapheme"
});

const sortedEmployees = [...employees].sort(
    (a, b) => collator.compare(a.name, b.name)
);

for (const employee of sortedEmployees) {
    const visibleCharacters =
        [...segmenter.segment(employee.name)].length;

    console.log({
        name: employee.name,
        salary: currencyFormatter.format(employee.salary),
        joiningDate: dateFormatter.format(
            new Date(`${employee.joiningDate}T00:00:00`)
        ),
        visibleCharacters
    });
}
```

This example combines Unicode-aware text processing with locale-specific formatting.

## **Interview questions and answers**

Q1. What is the difference between Unicode and UTF-16?

Answer:

Unicode assigns code points to characters. UTF-16 is an encoding that represents those code points using one or two 16-bit code units.

Q2. Why does JavaScript string length return 2 for some emoji?

Answer:

Because those emoji require two UTF-16 code units.

Q3. Does `Array.from()` count visible characters?

Answer:

No. It iterates over Unicode code points. Use `Intl.Segmenter` with `granularity: "grapheme"` to count grapheme clusters.

Q4. What is the difference between NFC and NFD?

Answer:

NFC composes canonically equivalent sequences where possible. NFD decomposes them into canonical components.

Q5. What is the difference between NFC and NFKC?

Answer:

NFC handles canonical equivalence. NFKC also applies compatibility transformations, which can remove distinctions such as certain presentation forms.

Q6. Why should you use `Intl.Collator` instead of default sorting?

Answer:

Because default string sorting is based on UTF-16 code units. `Intl.Collator` applies locale-specific comparison rules and supports options such as numeric sorting and accent sensitivity.

Q7. What is the difference between `toLowerCase()` and `toLocaleLowerCase()`?

Answer:

`toLowerCase()` performs general Unicode lowercase conversion. `toLocaleLowerCase()` applies locale-specific casing rules, such as Turkish dotted and dotless I.

Q8. Does `Intl.NumberFormat` change the stored number?

Answer:

No. It formats a number for display. It does not change the underlying numeric value.

Q9. Why should you specify a time zone in `Intl.DateTimeFormat`?

Answer:

Because the same instant displays at different local clock times in different time zones. Explicit time-zone selection makes the display predictable.

Q10. What does `Intl.PluralRules` do?

Answer:

It determines the plural category for a number according to locale rules. It helps applications select the correct localized message.

## **Coding problems with solutions**

### **Problem 1: Count visible characters**

```
function countVisibleCharacters(text) {
    const segmenter = new Intl.Segmenter(undefined, {
        granularity: "grapheme"
    });

    return [...segmenter.segment(text)].length;
}

console.log(countVisibleCharacters("Hello 😊"));
// 7

console.log(countVisibleCharacters("👨‍👩‍👧‍👦"));
// 1
```

### **Problem 2: Compare two strings after canonical normalization**

```
function compareNormalized(a, b) {
    return a.normalize("NFC") === b.normalize("NFC");
}

console.log(compareNormalized("é", "e\u0301"));
// true
```

### **Problem 3: Sort product names with numeric ordering**

```
function sortProducts(products) {
    const collator = new Intl.Collator("en", {
        numeric: true,
        sensitivity: "base"
    });

    return [...products].sort(collator.compare);
}

console.log(
    sortProducts(["Product 10", "Product 2", "Product 1"])
);

// ["Product 1", "Product 2", "Product 10"]
```

### **Problem 4: Format employee salaries**

```
function formatSalary(salary) {
    return new Intl.NumberFormat("en-IN", {
        style: "currency",
        currency: "INR",
        maximumFractionDigits: 0
    }).format(salary);
}

console.log(formatSalary(125000));
// ₹1,25,000
```

## **Advanced JavaScript Regular Expressions and Parsing**

Regular expressions, commonly called regex, help you search, match, validate and extract patterns from text.

You already know basic regex concepts. Now we'll cover the advanced features used in real applications and technical interviews.

## **Review of basic regex syntax**

A regular expression is a pattern used to match text.

```
const pattern = /hello/i;

console.log(pattern.test("Hello World"));
// true
```

Here:

- `/hello/` defines the pattern.
- `i` makes matching case-insensitive.
- `test()` returns a Boolean.

Common symbols:

| Pattern | Meaning                                                          |
| ------- | ---------------------------------------------------------------- |
| `.`     | Any character except line terminators by default                 |
| `^`     | Start of input                                                   |
| `$`     | End of input                                                     |
| `*`     | Zero or more                                                     |
| `+`     | One or more                                                      |
| `?`     | Zero or one                                                      |
| `{n}`   | Exactly n repetitions                                            |
| `{n,m}` | Between n and m repetitions                                      |
| `[]`    | Character set                                                    |
| `()`    | Capturing group                                                  |
| `\d`    | ASCII digit                                                      |
| `\s`    | Whitespace                                                       |
| `\w`    | ASCII word character set, broadly letters, digits and underscore |

Example:

```
const pattern = /^\d{3}-\d{4}$/;

console.log(pattern.test("123-4567"));
// true

console.log(pattern.test("12-4567"));
// false
```

The anchors ensure the entire string matches the pattern.

## **Capturing groups**

Parentheses create capturing groups.

They let you extract specific parts of a match.

```
const text = "Employee: Ravi, ID: 105";

const pattern = /Employee: (\w+), ID: (\d+)/;

const result = text.match(pattern);

console.log(result[0]);
// Employee: Ravi, ID: 105

console.log(result[1]);
// Ravi

console.log(result[2]);
// 105
```

Explanation:

- Group 1 captures the employee name.
- Group 2 captures the employee ID.
- `result[0]` contains the entire match.

### **Non-capturing groups**

Sometimes you need grouping without storing the captured value.

Use `(?:...)`.

```
const pattern = /(?:Mr|Ms|Dr)\. (\w+)/;

const result = "Dr. Ravi".match(pattern);

console.log(result[0]);
// Dr. Ravi

console.log(result[1]);
// Ravi
```

The prefix group is non-capturing. Only the name is captured.

This is useful when you need grouping for alternatives or repetition but do not need the group value.

## **Named capturing groups**

Numbered groups become difficult to understand when a pattern has many captures.

JavaScript supports named capturing groups.

Syntax:

```
(?<name>pattern)
```

Example:

```
const text = "2026-12-03";

const pattern =
    /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;

const result = text.match(pattern);

console.log(result.groups.year);
// 2026

console.log(result.groups.month);
// 12

console.log(result.groups.day);
// 03
```

You can also use named groups in replacement strings.

```
const text = "2026-12-03";

const result = text.replace(
    /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/,
    "$<day>/$<month>/$<year>"
);

console.log(result);
// 03/12/2026
```

Named groups improve readability and reduce dependence on group positions.

## **Backreferences**

A backreference matches the same text previously captured by a group.

Suppose you want to identify repeated words.

```
const text = "hello hello";

const pattern = /\b(\w+)\s+\1\b/i;

console.log(pattern.test(text));
// true
```

Explanation:

- `(\w+)` captures a word.
- `\s+` matches one or more whitespace characters.
- `\1` matches the exact text captured by group 1.
- `\b` marks word boundaries.

Another example:

```
const text = "2026-2026";

const pattern = /^(\d{4})-\1$/;

console.log(pattern.test(text));
// true
```

The second four-digit section must match the first.

### **Named backreferences**

You can also reference named groups.

```
const pattern =
    /^(?<word>\w+)\s+\k<word>$/i;

console.log(pattern.test("hello hello"));
// true

console.log(pattern.test("hello world"));
// false
```

`\k<word>` refers to the named group.

## **Lookahead assertions**

A lookahead checks what appears next without consuming those characters.

There are two types.

### **Positive lookahead**

Syntax:

```
(?=pattern)
```

Example: Match a number only when it is followed by `USD`.

```
const text = "100 USD, 200 INR";

const pattern = /\d+(?=\sUSD)/g;

console.log(text.match(pattern));
// ["100"]
```

The lookahead checks for ` USD`, but does not include it in the match.

### **Negative lookahead**

Syntax:

```
(?!pattern)
```

Example: Match numbers not followed by `USD`.

```
const text = "100 USD, 200 INR";

const pattern = /\d+(?!\sUSD)/g;

console.log(text.match(pattern));
```

Be careful with this pattern. The engine can backtrack and match a shorter digit sequence if the negative assertion succeeds there. A better pattern for this particular example is:

```
const pattern = /\b\d+\b(?!\sUSD)/g;

console.log(text.match("100 USD, 200 INR"));
// ["200"]
```

The word boundaries prevent partial-number matches.

## **Lookbehind assertions**

A lookbehind checks what appears before the match.

### **Positive lookbehind**

Syntax:

```
(?<=pattern)
```

Example: Extract numbers preceded by `₹`.

```
const text = "₹500 and $200";

const pattern = /(?<=₹)\d+/g;

console.log(text.match(pattern));
// ["500"]
```

The currency symbol is checked but excluded from the matched text.

### **Negative lookbehind**

Syntax:

```
(?<!pattern)
```

Example: Match numbers not preceded by `₹`.

```
const text = "₹500 and $200";

const pattern = /(?<!₹)\b\d+\b/g;

console.log(text.match(pattern));
// ["200"]
```

Lookbehind support is available in modern JavaScript engines. Check your target browser or runtime if you support older environments.

## **Greedy and lazy quantifiers**

This is one of the most important regex concepts.

Consider:

```
const text = "<b>Hello</b><b>World</b>";

console.log(text.match(/<b>.*<\/b>/)[0]);
```

Output:

```
<b>Hello</b><b>World</b>
```

Why?

Because `*` is greedy. It tries to match as much text as possible while allowing the entire pattern to succeed.

### **Lazy matching**

Add `?` after a quantifier to make it lazy.

```
const text = "<b>Hello</b><b>World</b>";

console.log(text.match(/<b>.*?<\/b>/g));
```

Output:

```
["<b>Hello</b>", "<b>World</b>"]
```

Comparison:

| Greedy  | Lazy     |
| ------- | -------- |
| `*`     | `*?`     |
| `+`     | `+?`     |
| `?`     | `??`     |
| `{2,5}` | `{2,5}?` |

Greedy means maximum possible match.

Lazy means minimum possible match that allows the rest of the pattern to succeed.

Important: Lazy matching does not automatically make a regex faster or safer.

Also, regex is not a reliable HTML parser. Nested tags, attributes, comments and malformed markup require an HTML parser.

## **Character classes and advanced matching**

You can define custom character sets.

```
const pattern = /[a-zA-Z]+/g;

console.log("Hello123 World".match(pattern));
// ["Hello", "World"]
```

Negated character sets use `^` inside brackets.

```
const pattern = /[^0-9]+/g;

console.log("abc123xyz".match(pattern));
// ["abc", "xyz"]
```

### **Character ranges**

```
const pattern = /[a-f0-9]+/gi;

console.log("A1B2Z9".match(pattern));
// ["A1B2", "9"]
```

### **Unicode property escapes**

From our previous lesson:

```
const text = "Hello नमस्ते 123";

console.log(text.match(/\p{L}+/gu));
// ["Hello", "नमस्ते"]
```

Use Unicode property escapes when processing international text.

## **Regex flags**

Flags control how a regular expression behaves.

| Flag | Meaning                              |
| ---- | ------------------------------------ |
| `g`  | Global matching                      |
| `i`  | Case-insensitive                     |
| `m`  | Multiline anchors                    |
| `s`  | Dot matches line terminators         |
| `u`  | Unicode-aware matching               |
| `y`  | Sticky matching                      |
| `d`  | Include match indices                |
| `v`  | Advanced Unicode sets and properties |

### **Global flag**

```
const text = "cat dog cat";

console.log(text.match(/cat/g));
// ["cat", "cat"]
```

Without `g`, `match()` returns only the first match and its captures.

### **Multiline flag**

```
const text = `Ravi
Ananya
Kiran`;

console.log(text.match(/^Ananya$/m));
// ["Ananya"]
```

With `m`, `^` and `$` match the start and end of individual lines.

### **DotAll flag**

```
const text = "Hello\nWorld";

console.log(/Hello.World/.test(text));
// false

console.log(/Hello.World/s.test(text));
// true
```

The `s` flag allows `.` to match line terminators.

### **Sticky flag**

The `y` flag requires matching at the regex's current `lastIndex`.

```
const text = "hello world";

const pattern = /\w+/y;

console.log(pattern.exec(text)[0]);
// hello

console.log(pattern.lastIndex);
// 5

console.log(pattern.exec(text));
// null
```

The next attempt starts exactly at index 5, which contains a space. It does not skip ahead to `world`.

Sticky matching is useful when building tokenizers.

### **Match indices with the&#x20;**`d`**&#x20;flag**

```
const pattern = /(?<name>\w+)/d;

const result = pattern.exec("Employee Ravi");

console.log(result.indices[0]);
// [0, 12]

console.log(result.indices.groups.name);
// [0, 12]
```

The `d` flag provides start and end indices for matches and capture groups.

## **Important issue: Global regex and lastIndex**

A global or sticky regex maintains an internal `lastIndex`.

```
const pattern = /cat/g;

console.log(pattern.test("cat")); 
// true

console.log(pattern.lastIndex);
// 3

console.log(pattern.test("cat"));
// false

console.log(pattern.lastIndex);
// 0
```

Why does the second call return false?

- First call starts at index 0 and matches.
- `lastIndex` becomes 3.
- Second call starts at index 3, which is the end of the string.
- No match is found.
- `lastIndex` resets to 0.

This behavior often causes bugs when you reuse global regex objects.

For independent tests, reset `lastIndex`:

```
pattern.lastIndex = 0;

console.log(pattern.test("cat"));
// true
```

## **The&#x20;**`exec()`**&#x20;method**

`exec()` returns detailed match information.

```
const text = "Employee Ravi, Employee Ananya";

const pattern = /Employee (\w+)/g;

let result;

while ((result = pattern.exec(text)) !== null) {
    console.log(result[1]);
}
```

Output:

```
Ravi
Ananya
```

With a global regex, repeated calls to `exec()` find successive matches.

The `lastIndex` property tracks where the next search begins.

This pattern is commonly used in tokenizers and parsers.

## **Replacing text with a function**

`replace()` supports a replacement callback.

```
const text = "ravi:50000, ananya:70000";

const result = text.replace(
    /(\w+):(\d+)/g,
    (match, name, salary) => {
        return `${name.toUpperCase()}: ₹${salary}`;
    }
);

console.log(result);
// RAVI: ₹50000, ANANYA: ₹70000
```

The callback receives:

1. Entire matched text.
2. Captured group 1.
3. Captured group 2.
4. Match position.
5. Original input string.

Named captures are also available through the final groups argument when present.

This is useful for dynamic text transformation.

## **Regex performance and catastrophic backtracking**

This is an important software engineering topic.

Some regex patterns take an extremely long time on certain inputs.

This can cause Regular Expression Denial of Service, or ReDoS.

Consider:

```
const pattern = /^(a+)+$/;
```

For a long string containing many `a` characters followed by `!`, the engine may explore many possible ways to divide the `a` characters among the nested repetitions.

For example:

```
const text = "aaaaaaaaaaaaaaaaaaaa!";

console.log(pattern.test(text));
```

The example is short enough to illustrate the pattern. Avoid experimenting with extremely long strings against vulnerable patterns because execution time can grow dramatically.

### **Why does this happen?**

The nested quantifiers create overlapping ways to match the same characters.

For a sequence of `a` characters, the engine explores different groupings:

```
aaaa
a + aaa
aa + aa
aaa + a
a + a + aa
...
```

When the final `!` causes the match to fail, the engine may backtrack through many possibilities.

This can produce exponential-time behavior.

### **Safer approach**

For this specific pattern, a simpler regex works:

```
const pattern = /^a+$/;

console.log(pattern.test("aaaa"));
// true

console.log(pattern.test("aaaa!"));
// false
```

General prevention:

- Avoid nested ambiguous quantifiers.
- Avoid overlapping alternatives with repetition.
- Keep input length bounded.
- Validate untrusted input carefully.
- Use simpler patterns where possible.
- Use a parser for structured languages.
- Consider regex engines with guaranteed linear-time behavior for suitable workloads.

JavaScript's built-in regex engine does not offer a general timeout option for synchronous regex execution.

## **Regex vs parser**

A regex is suitable for relatively local text patterns.

Examples:

- Checking a simple identifier format.
- Extracting a date-shaped string.
- Finding repeated words.
- Splitting simple delimited text.
- Extracting fields from predictable log lines.

A parser is better for nested or structured languages.

Examples:

- HTML.
- JSON.
- Programming languages.
- Nested expressions.
- Complex configuration files.

For JSON, use:

```
const data = JSON.parse('{"name":"Ravi","salary":50000}');

console.log(data.name);
// Ravi
```

Do not try to parse arbitrary JSON using a giant regular expression.

For HTML, use the browser's DOM parser:

```
const parser = new DOMParser();

const documentObject = parser.parseFromString(
    "<p>Hello</p>",
    "text/html"
);

console.log(
    documentObject.querySelector("p").textContent
);
// Hello
```

For untrusted HTML, parsing alone does not sanitize it. Apply an established sanitization strategy before inserting untrusted content into the live DOM.

## **Building a simple tokenizer**

A tokenizer breaks input into meaningful units called tokens.

Consider this expression:

```
salary + bonus * 2
```

We want to identify:

- Identifiers.
- Numbers.
- Operators.

A simple tokenizer:

```
function tokenize(input) {
    const pattern = /\s*(?<token>[A-Za-z_]\w*|\d+|[+*/()-])/gy;

    const tokens = [];

    let result;

    while (pattern.lastIndex < input.length) {
        result = pattern.exec(input);

        if (!result) {
            throw new Error(
                `Unexpected character at index ${pattern.lastIndex}`
            );
        }

        tokens.push(result.groups.token);
    }

    return tokens;
}

console.log(tokenize("salary + bonus * 2"));
```

Output:

```
["salary", "+", "bonus", "*", "2"]
```

Explanation:

- `\s*` skips optional whitespace.
- The named group captures the token.
- `[A-Za-z_]\w*` matches identifiers.
- `\d+` matches integers.
- `[+*/()-]` matches operators and parentheses.
- The sticky flag `y` forces matching at the current position.
- `lastIndex` tracks the next position.

This is a basic tokenizer, not a complete expression parser. It does not handle decimals, Unicode identifiers, strings or operator precedence.

## **Advanced interview questions with answers**

Q1. What is the difference between capturing and non-capturing groups?

Answer:

Capturing groups store matched text for later extraction or backreferences. Non-capturing groups `(?:...)` group patterns without storing their match.

Q2. What is a backreference?

Answer:

A backreference matches the same text captured earlier by a group. For example, `\1` refers to the first capturing group.

Q3. What is the difference between lookahead and lookbehind?

Answer:

Lookahead checks what follows the current position. Lookbehind checks what precedes it. Neither assertion consumes the checked text.

Q4. What is the difference between greedy and lazy matching?

Answer:

Greedy quantifiers try to match as much text as possible. Lazy quantifiers try to match as little as possible while still allowing the pattern to succeed.

Q5. What is the difference between `match()` and `exec()`?

Answer:

`match()` returns matches according to the regex flags. With `g`, it returns all matched strings. `exec()` returns detailed information about one match at a time and updates `lastIndex` for global or sticky patterns.

Q6. What is catastrophic backtracking?

Answer:

It occurs when a regex engine explores an enormous number of possible matching paths because of ambiguous or nested repetition. It can cause severe performance problems.

Q7. What is ReDoS?

Answer:

Regular Expression Denial of Service. An attacker supplies input designed to make a vulnerable regex consume excessive CPU time.

Q8. What is the difference between `g` and `y`?

Answer:

`g` searches forward for the next match. `y` requires a match exactly at `lastIndex`.

Q9. Why is regex not ideal for parsing HTML?

Answer:

HTML has nested structure, attributes, comments and complex syntax. A proper HTML parser understands this structure, while regex does not reliably handle arbitrary nesting.

Q10. What is the purpose of named capturing groups?

Answer:

They give captured values meaningful names, improving readability and making extraction easier through `result.groups`.

## **Coding problems with solutions**

### **Problem 1: Extract all email-shaped strings**

```
function extractEmails(text) {
    const pattern =
        /[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/gi;

    return text.match(pattern) || [];
}

const text = "Contact ravi@example.com or ananya@test.org";

console.log(extractEmails(text));
// ["ravi@example.com", "ananya@test.org"]
```

Note: This is a practical pattern for extracting common email-shaped strings. It is not a complete implementation of the email address standard. Use confirmation and appropriate server-side validation for real registration workflows.

### **Problem 2: Find consecutive repeated words**

```
function findRepeatedWords(text) {
    const pattern = /\b(\w+)\s+\1\b/gi;

    return text.match(pattern) || [];
}

console.log(
    findRepeatedWords("This is is a test test")
);

// ["is is", "test test"]
```

This example uses ASCII-oriented `\w`. For international text, use a Unicode-aware pattern and appropriate word segmentation.

### **Problem 3: Convert dates from YYYY-MM-DD to DD/MM/YYYY**

```
function convertDate(text) {
    const pattern =
        /^(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})$/;

    const result = pattern.exec(text);

    if (!result) {
        return "Invalid format";
    }

    const { year, month, day } = result.groups;

    return `${day}/${month}/${year}`;
}

console.log(convertDate("2026-12-03"));
// 03/12/2026
```

This validates the format, not whether the date exists. For example, `2026-99-99` still matches the pattern. Real date validation needs an additional calendar check.

### **Problem 4: Remove extra whitespace**

```
function normalizeWhitespace(text) {
    return text.trim().replace(/\s+/g, " ");
}

console.log(
    normalizeWhitespace("  Hello    JavaScript   World  ")
);

// Hello JavaScript World
```

### **Problem 5: Extract key-value pairs from a simple log line**

Input:

```
name=Ravi salary=50000 department=Frontend
```

Solution:

```
function extractFields(text) {
    const pattern = /(\w+)=([^\s]+)/g;

    const result = {};

    let match;

    while ((match = pattern.exec(text)) !== null) {
        const key = match[1];
        const value = match[2];

        result[key] = value;
    }

    return result;
}

console.log(
    extractFields(
        "name=Ravi salary=50000 department=Frontend"
    )
);
```

Output:

```
{
    name: "Ravi",
    salary: "50000",
    department: "Frontend"
}
```

This is suitable for the simple format shown. It does not support quoted values containing spaces or escaped delimiters.

## **Advanced Browser Performance Profiling**

You already studied browser rendering, reflow, repaint, JavaScript execution and performance optimization.

Now we'll focus on measuring performance, finding bottlenecks and diagnosing real production problems.

This is important for frontend engineers because writing code that looks correct does not guarantee a fast application.

## **What is browser performance profiling?**

Performance profiling means measuring how your application uses browser resources and identifying what makes it slow.

You should investigate four major areas:

1. JavaScript execution.
2. Rendering and layout.
3. Network loading.
4. Memory usage.

Consider an Employee Management System.

A user clicks the Employees page. The page takes four seconds to become usable.

Possible causes:

- A large JavaScript bundle.
- A slow API request.
- Expensive calculations.
- Too many DOM elements.
- Repeated layout calculations.
- Memory pressure.

Profiling helps identify the actual cause instead of guessing.

## **Chrome DevTools Performance panel**

Chrome DevTools provides a Performance panel for recording browser activity.

### **How to record a performance trace**

1. Open your application in Chrome.
2. Press F12.
3. Open the Performance tab.
4. Click Record.
5. Perform the action you want to investigate.
6. Stop recording.
7. Inspect the timeline and flame chart.

For example:

- Load the employee list.
- Search for an employee.
- Sort the employee table.
- Open an employee details page.

Record each action separately when possible. This makes the results easier to interpret.

### **What does the Performance panel show?**

| Section | What it shows            |
| ------- | ------------------------ |
| FPS     | Frame rate over time     |
| CPU     | Processor activity       |
| Network | Resource loading         |
| Main    | Main-thread activity     |
| Timings | Important browser events |
| Frames  | Rendering frames         |
| Memory  | Memory usage over time   |

The exact track names and layout depend on Chrome version and recording settings.

## **Understanding the flame chart**

A flame chart visualizes how long functions execute and how they call one another.

Suppose you see:

```
handleSearch()
    filterEmployees()
        normalizeName()
        normalizeName()
        normalizeName()
    renderResults()
```

The width of a function's block represents its time contribution within the recorded interval.

A wide block indicates that the function or its descendants consumed substantial time.

### **Self time vs total time**

Self time:

Time spent directly inside a function, excluding its child calls.

Total time:

Time spent inside a function, including its child calls.

Example:

```
function handleSearch() {
    filterEmployees();
}

function filterEmployees() {
    normalizeEmployees();
}

function normalizeEmployees() {
    // Expensive processing
}
```

Suppose the measured timings are:

| Function           | Self time | Total time |
| ------------------ | --------- | ---------- |
| handleSearch       | 2 ms      | 42 ms      |
| filterEmployees    | 5 ms      | 40 ms      |
| normalizeEmployees | 35 ms     | 35 ms      |

The biggest direct bottleneck is `normalizeEmployees()`.

Optimizing `handleSearch()` itself would not solve the main problem.

## **Main thread and long tasks**

The browser's main thread handles important work such as:

- JavaScript execution.
- DOM updates.
- Style calculation.
- Layout.
- Paint-related work.
- User interaction processing.

A long-running JavaScript task blocks other work on the main thread.

A task exceeding 50 milliseconds is classified as a long task by the browser performance model.

Consider:

```
function processEmployees() {
    const start = performance.now();

    while (performance.now() - start < 200) {
        // Simulate expensive synchronous work
    }
}

processEmployees();
```

This blocks the main thread for roughly 200 milliseconds.

During this time, the browser has less opportunity to respond to user input and render frames.

### **Why does 50 milliseconds matter?**

At 60 frames per second, one frame takes approximately:

1000/60 ~= 16.67 ms

At 120 frames per second:

1000/120} ~=8.33 ms

A 50 ms task spans roughly three 60 Hz frame intervals.

This is why long tasks often cause visible stuttering and delayed interactions.

### **Identify long tasks**

You can use `PerformanceObserver`.

```
const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
        console.log({
            name: entry.name,
            startTime: entry.startTime,
            duration: entry.duration
        });
    }
});

observer.observe({
    type: "longtask",
    buffered: true
});
```

Browser support for the Long Tasks API is not universal. Check support before depending on it.

Disconnect when you no longer need the observer:

```
observer.disconnect();
```

## **Measuring JavaScript execution time**

The Performance API provides high-resolution timing.

### **performance.now()**

```
const start = performance.now();

const employees = Array.from(
    { length: 100000 },
    (_, index) => ({
        id: index + 1,
        salary: 30000 + index
    })
);

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

`performance.now()` returns a high-resolution timestamp relative to the performance time origin.

It is better suited to measuring short durations than `Date.now()`.

### **performance.mark() and performance.measure()**

These methods help measure named operations.

```
performance.mark("search-start");

const results = employees.filter(
    employee => employee.salary > 50000
);

performance.mark("search-end");

performance.measure(
    "employee-search",
    "search-start",
    "search-end"
);

const measurements = performance.getEntriesByName(
    "employee-search"
);

console.log(measurements);
```

This is useful when measuring application workflows.

You can clear the marks and measurements after collecting them:

```
performance.clearMarks();
performance.clearMeasures();
```

## **Finding layout thrashing**

You already learned that layout thrashing happens when JavaScript repeatedly alternates between DOM writes and layout reads.

Consider:

```
const items = document.querySelectorAll(".employee");

items.forEach(item => {
    item.style.width = "200px";

    console.log(item.offsetWidth);
});
```

The browser might need to calculate layout repeatedly because:

1. JavaScript changes an element's width.
2. JavaScript requests its layout-dependent width.
3. The browser calculates layout.
4. The process repeats for other elements.

### **Better approach**

Separate DOM writes from layout reads.

```
const items = document.querySelectorAll(".employee");

items.forEach(item => {
    item.style.width = "200px";
});

items.forEach(item => {
    console.log(item.offsetWidth);
});
```

This reduces unnecessary repeated layout calculations.

It does not guarantee exactly one layout pass in every browser situation, but it avoids the repeated write-read pattern.

### **Layout-related properties**

Reading these properties might require current layout information:

- `offsetWidth`
- `offsetHeight`
- `clientWidth`
- `clientHeight`
- `scrollWidth`
- `getBoundingClientRect()`

Use them carefully when making frequent DOM changes.

## **Rendering performance and frame analysis**

A smooth animation needs the browser to produce frames consistently.

At 60 Hz, the target interval is approximately 16.67 ms per frame.

The rendering pipeline includes:

1. JavaScript.
2. Style calculation.
3. Layout.
4. Paint.
5. Compositing.

Not every frame requires all five stages.

### **Prefer transform and opacity for animations**

Less efficient example:

```
element.style.left = "100px";
element.style.width = "200px";
```

These properties often trigger layout and potentially paint.

A more suitable animation:

```
element.style.transform = "translateX(100px)";
element.style.opacity = "0.5";
```

Transform and opacity are often composited efficiently, although actual rendering behavior depends on the browser and page.

### **Use requestAnimationFrame()**

```
function animate() {
    element.style.transform = `translateX(${position}px)`;

    position += 2;

    if (position < 300) {
        requestAnimationFrame(animate);
    }
}

requestAnimationFrame(animate);
```

`requestAnimationFrame()` schedules visual updates before a browser repaint.

It is generally preferable to using `setInterval()` for animation.

## **Memory profiling with Chrome DevTools**

A page can become slower because it retains unnecessary objects and DOM nodes.

Open Chrome DevTools → Memory.

Important tools:

| Tool                         | Purpose                                        |
| ---------------------------- | ---------------------------------------------- |
| Heap Snapshot                | Inspect allocated objects                      |
| Allocation instrumentation   | Track allocations over time                    |
| Allocation sampling          | Identify functions responsible for allocations |
| Detached elements inspection | Find DOM nodes retained after removal          |

### **Shallow size vs retained size**

Shallow size:

Memory directly occupied by an object.

Retained size:

Memory that would become reclaimable if the object and the objects kept alive only through it became unreachable.

An object with a small shallow size might retain a large object graph.

### **Example: Memory leak**

```
const employees = [];

function addEmployee() {
    employees.push({
        name: "Ravi",
        details: new Array(10000).fill("Employee data")
    });
}
```

If `addEmployee()` runs repeatedly and the array never removes old entries, memory usage grows.

### **Another common leak: Event listeners**

```
function setup() {
    const employee = {
        name: "Ravi"
    };

    function handleClick() {
        console.log(employee.name);
    }

    document.addEventListener("click", handleClick);
}
```

If this function runs repeatedly, listeners remain registered.

They retain their associated function closures and referenced data.

A cleanup approach:

```
function setup() {
    const employee = {
        name: "Ravi"
    };

    function handleClick() {
        console.log(employee.name);
    }

    document.addEventListener("click", handleClick);

    return function cleanup() {
        document.removeEventListener("click", handleClick);
    };
}

const cleanup = setup();

// When the listener is no longer needed:
cleanup();
```

### **How to confirm a memory leak**

1. Take a heap snapshot.
2. Perform the same operation several times.
3. Take another snapshot.
4. Compare the snapshots.
5. Inspect objects that keep accumulating.
6. Check retaining paths to find what prevents garbage collection.

One snapshot alone does not prove a leak. Compare repeated measurements under similar conditions.

## **Network performance profiling**

The Network panel helps identify slow resources and requests.

Important columns:

- Name
- Status
- Type
- Initiator
- Size
- Time
- Waterfall

### **Understand request timing**

A network request can involve:

- Queueing and stalled time.
- DNS lookup.
- Connection setup.
- TLS negotiation.
- Request transmission.
- Waiting for the response.
- Receiving response data.

For example:

| Stage                | Duration |
| -------------------- | -------- |
| DNS                  | 20 ms    |
| Connection           | 40 ms    |
| Request sent         | 5 ms     |
| Waiting for response | 500 ms   |
| Download             | 35 ms    |
| Total                | 600 ms   |

In this example, waiting for the response takes most of the time.

The likely investigation target is the server, backend processing or network path, not frontend rendering.

### **Common network optimizations**

- Compress responses.
- Use appropriate caching.
- Reduce unnecessary requests.
- Avoid oversized images.
- Use lazy loading for off-screen images.
- Split large JavaScript bundles.
- Use HTTP/2 or HTTP/3 where supported.
- Avoid downloading resources the current page does not need.

## **Core Web Vitals**

Core Web Vitals are Google's user-experience metrics.

Three important metrics are:

**LCP**

Good: ≤ 2.5 s

Largest Contentful Paint

Measures when the largest relevant content element becomes visible.

**INP**

Good: ≤ 200 ms

Interaction to Next Paint

Measures interaction responsiveness across a page's lifetime.

**CLS**

Good: ≤ 0.1

Cumulative Layout Shift

Measures unexpected visual layout movement.

These are the good-performance thresholds at the 75th percentile of page visits, evaluated separately for mobile and desktop.

### **LCP: Largest Contentful Paint**

Suppose your page contains:

- A navigation bar.
- A heading.
- A large employee dashboard image.
- A table.

If the large dashboard image is the largest contentful element, its rendering might determine LCP.

Common causes of poor LCP:

- Slow server response.
- Large images.
- Render-blocking resources.
- Slow CSS or JavaScript loading.
- Client-side rendering delays.

Possible improvements:

- Optimize image size and format.
- Preload critical images when appropriate.
- Reduce render-blocking resources.
- Improve server response time.
- Prioritize important page content.

### **INP: Interaction to Next Paint**

Suppose a user clicks the Search button.

The application takes 600 ms to respond visually.

Possible causes:

- Expensive JavaScript.
- Large synchronous loops.
- Heavy event handlers.
- Expensive DOM updates.
- Too much rendering work.

Improve INP by:

- Reducing long tasks.
- Breaking up large computations.
- Moving suitable calculations to Web Workers.
- Reducing unnecessary component updates.
- Simplifying event handlers.

### **CLS: Cumulative Layout Shift**

Suppose an employee profile image loads without reserved dimensions.

The image appears later and pushes the employee details downward.

This causes unexpected layout movement.

Avoid it by reserving space:

```
<img
  src="/employee.jpg"
  width="200"
  height="200"
  alt="Employee"
/>
```

Or define an aspect ratio:

```
.employee-image {
    width: 100%;
    aspect-ratio: 1 / 1;
    object-fit: cover;
}
```

Other common CLS causes:

- Ads loading without reserved space.
- Dynamic content inserted above existing content.
- Web fonts changing text dimensions.
- Late-loading banners.

## **Lighthouse performance auditing**

Lighthouse audits a page and provides performance and quality information.

You can access it through:

1. Chrome DevTools.
2. Lighthouse tab.
3. Select the device category.
4. Select audit categories.
5. Run the audit.

Lighthouse reports:

- Performance.
- Accessibility.
- Best practices.
- SEO.
- Progressive Web App information where applicable.

### **Important distinction**

Lighthouse and Core Web Vitals are not the same thing.

Lighthouse provides a controlled lab audit.

Core Web Vitals measure real user experience in the field.

Lab results help reproduce and investigate problems. Field data shows how users experience your application across real devices and networks.

## **Resource loading and JavaScript bundle analysis**

A large JavaScript bundle delays page startup and increases download, parse, compile and execution work.

Consider:

```
import { format } from "some-large-library";
```

If the build includes much more code than the page needs, bundle size can increase.

Possible improvements:

- Tree shaking.
- Code splitting.
- Dynamic imports.
- Removing unused dependencies.
- Choosing smaller libraries.
- Loading route-specific code only when needed.

### **Dynamic import example**

```
async function openReports() {
    const reportsModule = await import("./reports.js");

    reportsModule.loadReports();
}
```

The module is loaded when the function runs, rather than being part of the initial static import path.

This is useful for features that users do not need immediately.

### **Analyze your Vite build**

In your Vue project:

```
npm run build
```

Inspect the generated `dist` directory and the build output.

For detailed bundle visualization, use a compatible Vite bundle analyzer plugin such as `rollup-plugin-visualizer`.

It helps identify:

- Large dependencies.
- Duplicate packages.
- Unexpectedly large modules.
- Opportunities for code splitting.

## **Real workplace debugging example**

Suppose your Employee Management System has 10,000 employees.

Users report:

"When I type in the search box, the page freezes."

A good debugging workflow:

Step 1. Reproduce the problem.

- Open the employee list.
- Type a search term.
- Observe the delay.

Step 2. Record the interaction.

- Open Performance.
- Start recording.
- Type into the search box.
- Stop recording.

Step 3. Inspect the main thread.

Suppose the recording shows:

```
input event
    searchEmployees()       180 ms
        normalizeNames()    110 ms
        filterEmployees()   60 ms
        renderResults()     10 ms
```

Step 4. Identify the bottleneck.

`normalizeNames()` repeatedly converts all employee names during every keystroke.

Step 5. Optimize.

Precompute normalized names when employee data loads.

```
const searchableEmployees = employees.map(employee => ({
    ...employee,
    normalizedName: employee.name.toLocaleLowerCase("en")
}));

function searchEmployees(query) {
    const normalizedQuery = query.toLocaleLowerCase("en");

    return searchableEmployees.filter(employee =>
        employee.normalizedName.includes(normalizedQuery)
    );
}
```

This reduces repeated string normalization.

If the list is large, consider debouncing input and rendering only visible rows through virtualization.

Step 6. Record again.

Compare the new trace with the original.

Do not assume the optimization worked until you measure it.

## **Additional performance tools and concepts**

### **PerformanceObserver**

You can observe several browser performance entry types.

```
const observer = new PerformanceObserver(list => {
    for (const entry of list.getEntries()) {
        console.log(entry.entryType, entry);
    }
});

observer.observe({
    type: "largest-contentful-paint",
    buffered: true
});
```

For LCP, INP and CLS measurement in production, Google's `web-vitals` library provides a convenient abstraction over the relevant browser APIs.

### **Resource Timing API**

```
const resources = performance.getEntriesByType("resource");

resources.forEach(resource => {
    console.log({
        name: resource.name,
        duration: resource.duration,
        transferSize: resource.transferSize
    });
});
```

This helps investigate resource-loading performance.

Note that cross-origin timing details are restricted unless the server provides appropriate `Timing-Allow-Origin` headers.

### **User Timing API**

Use `performance.mark()` and `performance.measure()` to measure important application operations.

Examples:

- Employee list initialization.
- Search execution.
- Report generation.
- Route loading.

### **Long Animation Frames API**

Modern browsers provide a Long Animation Frames API in supported environments. It can help diagnose slow rendering frames and their contributing scripts.

Check browser compatibility before using it in production monitoring.

## **Interview questions and answers**

Q1. What is browser performance profiling?

Answer:

It is the process of measuring JavaScript execution, rendering, network activity and memory usage to identify performance bottlenecks.

Q2. What is a flame chart?

Answer:

A flame chart visualizes function execution and call relationships over time. Its blocks help identify expensive functions and their execution hierarchy.

Q3. What is the difference between self time and total time?

Answer:

Self time measures time spent directly in a function. Total time includes the function and its child calls.

Q4. What is a long task?

Answer:

A task occupying the main thread for more than 50 milliseconds. It can delay user input and rendering.

Q5. What is layout thrashing?

Answer:

It occurs when JavaScript repeatedly alternates DOM writes and layout-dependent reads, forcing repeated layout calculations.

Q6. What is the difference between shallow size and retained size?

Answer:

Shallow size measures an object's direct memory usage. Retained size estimates the memory that becomes reclaimable when the object and objects retained only through it are no longer reachable.

Q7. What is LCP?

Answer:

Largest Contentful Paint measures when the largest relevant content element becomes visible.

Q8. What is INP?

Answer:

Interaction to Next Paint measures interaction responsiveness across a page's lifetime.

Q9. What is CLS?

Answer:

Cumulative Layout Shift measures unexpected visual movement of page content.

Q10. What is the difference between lab and field performance data?

Answer:

Lab data comes from controlled testing environments. Field data comes from real user experiences across actual devices, networks and conditions.

Q11. How would you investigate a slow API?

Answer:

Inspect the Network panel, examine request timing, compare waiting time with download time, inspect response size and investigate the server or network path when necessary.

Q12. How would you investigate a memory leak?

Answer:

Take heap snapshots, reproduce the operation repeatedly, compare snapshots, inspect growing objects and follow retaining paths to identify references preventing garbage collection.

Q13. Why use `performance.now()` instead of `Date.now()`?

Answer:

`performance.now()` provides a high-resolution timestamp relative to the performance time origin. It is suitable for measuring short durations.

Q14. How do you improve LCP?

Answer:

Improve server response time, optimize critical images, reduce render-blocking resources and prioritize above-the-fold content.

Q15. How do you improve INP?

Answer:

Reduce long tasks, optimize event handlers, break up expensive computations and minimize unnecessary DOM updates.

## **Practical coding problems**

### **Problem 1: Measure a function's execution time**

```
function measureExecution(callback) {
    const start = performance.now();

    const result = callback();

    const end = performance.now();

    return {
        result,
        duration: end - start
    };
}

const measurement = measureExecution(() => {
    return Array.from({ length: 100000 }, (_, i) => i * 2);
});

console.log(measurement.duration);
console.log(measurement.result.length);
```

Explanation:

1. Record the starting timestamp.
2. Execute the function.
3. Record the ending timestamp.
4. Calculate the elapsed time.
5. Return the result and duration.

This helper measures synchronous execution only. If the callback returns a Promise, it measures only the time needed to return that Promise, not the asynchronous operation.

### **Problem 2: Measure an asynchronous operation**

```
async function measureAsync(callback) {
    const start = performance.now();

    try {
        const result = await callback();

        return {
            result,
            duration: performance.now() - start
        };
    } catch (error) {
        console.error("Operation failed:", error);
        throw error;
    }
}

const measurement = await measureAsync(async () => {
    const response = await fetch("/api/employees");

    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    return response.json();
});

console.log(measurement.duration);
```

This measures the entire asynchronous operation, including the response and JSON parsing.

### **Problem 3: Observe resource loading**

```
function logResourcePerformance() {
    const resources = performance.getEntriesByType("resource");

    return resources.map(resource => ({
        name: resource.name,
        duration: Number(resource.duration.toFixed(2)),
        size: resource.transferSize
    }));
}

console.table(logResourcePerformance());
```

This provides a basic resource timing report. Cross-origin restrictions and caching affect the size information available.

## **JavaScript Engine Internals**

You write JavaScript code, but the browser or Node.js runtime needs an engine to execute it.

Understanding how the engine works helps you write efficient code, diagnose performance problems and answer advanced JavaScript interview questions.

We'll use Google's V8 engine as our main example. Chrome and Node.js use V8, although their surrounding runtime environments differ.

## **What is a JavaScript engine?**

A JavaScript engine is software that processes and executes JavaScript code.

Popular engines include:

| Engine         | Used in               |
| -------------- | --------------------- |
| V8             | Chrome, Node.js, Edge |
| SpiderMonkey   | Firefox               |
| JavaScriptCore | Safari                |
| Hermes         | React Native          |

The engine handles tasks such as:

- Parsing JavaScript.
- Checking syntax.
- Creating executable representations.
- Running code.
- Optimizing frequently executed code.
- Managing memory.
- Collecting unreachable objects.

A JavaScript engine is different from a JavaScript runtime.

An engine executes JavaScript. A runtime provides the surrounding environment and APIs.

For example:

**Browser JavaScript environment**

**Browser APIs**

DOM, Fetch, timers, Web APIs

**JavaScript Engine: V8**

Parsing, execution, optimization, memory management

Simplified relationship. Browser APIs and the engine work together through the browser runtime.

For example:

```
console.log("Hello");

setTimeout(() => {
    console.log("Done");
}, 1000);
```

- V8 executes the JavaScript.
- The browser provides the timer API.
- The event loop coordinates when the callback runs.

Node.js provides its own runtime APIs, including timers and filesystem access.

## **How JavaScript code gets executed**

Consider:

```
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
```

The engine processes the code through several stages.

1. **Source code**

   JavaScript written by the developer.
2. **Parsing**

   The engine analyzes syntax and creates an internal representation.
3. **Bytecode generation**

   V8's interpreter, Ignition, executes bytecode.
4. **Execution and profiling**

   The engine collects information about how code behaves.
5. **Optimization**

   Frequently executed code is optimized by TurboFan and other V8 optimization components.
6. **Deoptimization when needed**

   If assumptions become invalid, optimized code can fall back to a less specialized execution path.

Simplified V8 execution model. Modern V8 also uses additional components and optimization strategies.

Let's understand each stage.

## **Parsing and Abstract Syntax Trees**

Parsing means analyzing source code to understand its structure.

Example:

```
const salary = 50000;

const bonus = 10000;

const total = salary + bonus;
```

The parser identifies:

- Variable declarations.
- Identifiers.
- Numeric literals.
- Addition operation.
- Assignment operations.

It creates an internal structure called an Abstract Syntax Tree, or AST.

A simplified representation:

```
VariableDeclaration
    salary
    50000

VariableDeclaration
    bonus
    10000

VariableDeclaration
    total
    BinaryExpression
        salary
        +
        bonus
```

The AST represents the logical structure of the program, not the original source formatting.

The engine uses this structure in subsequent compilation stages.

### **Syntax error example**

```
function add(a, b) {
    return a + b
```

The closing brace is missing.

The parser detects the syntax problem before the function executes.

This is different from a runtime error.

## **Ignition: V8's interpreter**

V8 uses an interpreter called Ignition.

Ignition executes bytecode generated from JavaScript.

Bytecode is a lower-level instruction representation designed for execution by the engine.

For example:

```
const result = 10 + 20;
console.log(result);
```

The engine internally represents operations in executable instructions rather than repeatedly interpreting the original source text.

You do not normally see or write this bytecode.

### **Why use an interpreter?**

An interpreter allows code to begin executing without waiting for every function to be fully optimized.

This supports faster startup for many workloads.

However, frequently executed code might benefit from additional optimization.

## **JIT compilation**

JIT stands for Just-In-Time compilation.

It means compiling code during program execution.

JavaScript engines use runtime information to optimize code that executes frequently.

Consider:

```
function calculateTotal(a, b) {
    return a + b;
}

for (let i = 0; i < 100000; i++) {
    calculateTotal(10, 20);
}
```

The engine observes repeated calls.

It might learn that:

- `a` is usually a number.
- `b` is usually a number.
- The operation is usually numeric addition.

It can then optimize the frequently executed function using those observations.

### **Why is this useful?**

A JavaScript engine needs to support dynamic behavior.

The same function might receive different data types:

```
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
// 30

console.log(add("10", "20"));
// 1020
```

The `+` operator behaves differently depending on the operands.

An engine cannot always assume numeric addition.

Runtime observations help it specialize code for common cases while preserving JavaScript semantics.

## **Hot code and optimization**

Hot code is code that executes frequently or is otherwise identified as a good optimization candidate.

For example:

```
function square(number) {
    return number * number;
}

for (let i = 0; i < 100000; i++) {
    square(i);
}
```

The function receives many numeric inputs.

The engine might optimize it based on the observed types and behavior.

Important:

There is no universal rule saying a function gets optimized after exactly 10,000 calls.

Optimization decisions depend on the engine version, execution feedback, function complexity and runtime conditions.

## **TurboFan and optimizing compilation**

TurboFan is V8's optimizing compiler.

It uses information gathered during execution to produce optimized machine code.

Consider:

```
function multiply(a, b) {
    return a * b;
}

multiply(5, 10);
multiply(8, 12);
multiply(3, 4);
```

If the engine repeatedly observes numeric arguments, it might specialize the multiplication operation.

Potential benefits include:

- Fewer unnecessary type checks.
- More efficient machine instructions.
- Reduced function-call overhead through inlining.
- Better use of CPU registers.
- Removal of unnecessary operations.

V8's compiler architecture changes over time. Modern versions also use components such as Sparkplug and Maglev. Ignition and TurboFan remain important concepts, but the execution pipeline is more sophisticated than a simple interpreter-then-compiler sequence.

## **Deoptimization**

Optimization relies on assumptions.

If those assumptions become invalid, optimized code might no longer be safe to execute.

The engine then deoptimizes it.

Consider:

```
function calculate(value) {
    return value * 2;
}

for (let i = 0; i < 10000; i++) {
    calculate(i);
}

calculate("hello");
```

Initially, the engine repeatedly receives numbers.

Later, it receives a string.

The optimized numeric path might no longer apply. The engine needs to handle the new input correctly.

Deoptimization means returning to a more general execution path when an optimization assumption is invalidated.

Important:

JavaScript engines must preserve correct JavaScript behavior. Optimization never changes the language's required result.

## **Hidden Classes in V8**

This is one of the most important engine-interview topics.

JavaScript objects are dynamic. You can add, remove or modify properties.

```
const employee = {};

employee.name = "Ravi";
employee.salary = 50000;
employee.department = "Frontend";
```

How does V8 efficiently access these properties?

One technique involves internal structures called Maps, commonly discussed as hidden classes.

These Maps describe an object's structure, including its property layout.

They are not the same as JavaScript's `Map` collection.

### **Objects with the same property structure**

```
const employee1 = {
    name: "Ravi",
    salary: 50000
};

const employee2 = {
    name: "Ananya",
    salary: 60000
};
```

Both objects have the same property names added in the same order.

V8 can often give them compatible internal Maps.

That helps the engine access their properties efficiently.

### **Objects with different property orders**

```
const employee1 = {
    name: "Ravi",
    salary: 50000
};

const employee2 = {
    salary: 60000,
    name: "Ananya"
};
```

Their property initialization order differs.

They might have different internal Maps, even though their final property names are identical.

### **Practical recommendation**

Create objects with a consistent property structure.

```
function createEmployee(name, salary, department) {
    return {
        name,
        salary,
        department
    };
}

const employee1 = createEmployee(
    "Ravi",
    50000,
    "Frontend"
);

const employee2 = createEmployee(
    "Ananya",
    60000,
    "Backend"
);
```

This encourages consistent object shapes.

However, do not redesign an application solely to force hidden-class reuse without measuring a real performance problem.

## **Why adding properties later can affect optimization**

Consider:

```
const employee = {
    name: "Ravi"
};

employee.salary = 50000;
employee.department = "Frontend";
```

The object changes shape as properties are added.

Now compare:

```
const employee = {
    name: "Ravi",
    salary: 50000,
    department: "Frontend"
};
```

The second object begins with its full structure.

Consistent initialization often makes object layouts more predictable.

### **A common workplace example**

Suppose your application stores thousands of employee records.

Better structure:

```
const employees = [
    {
        name: "Ravi",
        salary: 50000,
        department: "Frontend"
    },
    {
        name: "Ananya",
        salary: 60000,
        department: "Backend"
    }
];
```

Avoid giving different objects different shapes without a reason.

```
const employees = [
    {
        name: "Ravi",
        salary: 50000
    },
    {
        name: "Ananya",
        department: "Backend",
        salary: 60000,
        location: "Hyderabad"
    }
];
```

Different shapes are not inherently wrong. They simply offer fewer opportunities for some shape-based optimizations.

## **Inline Caching**

Inline caching, or IC, helps the engine speed up repeated property access.

Consider:

```
function getSalary(employee) {
    return employee.salary;
}
```

The function repeatedly accesses `salary`.

The engine can collect information about the object shapes it encounters at this access site.

If it repeatedly sees compatible shapes, it can optimize property lookup.

### **Three common inline-cache states**

Monomorphic:

The access site sees one object shape.

```
getSalary({
    name: "Ravi",
    salary: 50000
});
```

Polymorphic:

The access site sees a small number of different shapes.

```
getSalary({
    name: "Ravi",
    salary: 50000
});

getSalary({
    name: "Ananya",
    salary: 60000
});
```

These objects might still have the same shape if their property structures match.

Megamorphic:

The access site sees many different shapes, making specialization less straightforward.

Important: These labels describe optimization behavior at an access site. They are not labels you assign to JavaScript objects.

### **Why does this matter?**

Consider:

```
function getSalary(employee) {
    return employee.salary;
}
```

This function is easier to optimize when it consistently receives objects with compatible shapes.

If it receives many unrelated object structures, property access optimization becomes more complicated.

## **Arrays and element kinds**

V8 also tracks array representations.

Consider:

```
const numbers = [10, 20, 30];
```

This array contains small integer values.

Now:

```
numbers.push("hello");
```

The array now contains mixed types.

V8 might need to use a more general element representation.

Consider a holey array:

```
const values = [10, 20, 30];

values[10] = 100;
```

Indices 3 through 9 are empty slots.

This creates a holey array.

### **Why does this matter?**

Dense arrays with predictable element types are often easier for engines to optimize.

Practical guidelines:

- Keep arrays consistent in their element types when possible.
- Avoid creating unnecessary holes.
- Avoid mixing unrelated data types in performance-sensitive numeric arrays.
- Do not assume every array operation becomes slow after a type change.

These are optimization opportunities, not strict coding rules.

## **Garbage collection inside the engine**

JavaScript manages memory automatically.

V8 uses garbage collection to reclaim memory occupied by objects that are no longer reachable.

You do not normally free objects manually.

### **Generational garbage collection**

A useful concept is the generational hypothesis.

It says many objects have short lifetimes, while some survive for much longer.

Engines use this observation to organize collection strategies.

A simplified V8 model:

**Young generation**

Newly allocated objects. Frequently collected because many objects become unreachable quickly.

Objects that survive collections can be promoted

**Old generation**

Longer-lived objects. Managed with different collection strategies.

V8 uses several garbage collection mechanisms, including:

- Scavenging for young-generation objects.
- Major mark-and-sweep and compaction work for older objects.
- Incremental and concurrent techniques to reduce pauses.

The exact strategy depends on the V8 version and runtime conditions.

### **Example**

```
function createEmployee() {
    const employee = {
        name: "Ravi",
        salary: 50000
    };

    return employee;
}

let data = createEmployee();

data = null;
```

If there are no other references to the employee object, it becomes eligible for garbage collection.

It is not necessarily collected immediately.

## **Stack and heap in engine execution**

You already learned about execution contexts and memory management.

Let's connect them to engine internals.

```
function calculate() {
    const salary = 50000;

    const employee = {
        name: "Ravi"
    };

    return employee.name + salary;
}

calculate();
```

Conceptually:

- Function calls create execution contexts.
- Local bindings are managed as part of execution.
- Objects are dynamically allocated and managed by the engine.
- References connect variables and objects.

A warning for interviews:

Do not claim every local variable always physically lives on a machine stack or every object always lives in one particular heap location.

Modern engines optimize storage. They might use registers, eliminate values, inline functions or represent values in other ways.

Stack and heap are useful conceptual models, not a guarantee of physical placement.

## **Escape analysis and scalar replacement**

Consider:

```
function calculateTotal() {
    const employee = {
        salary: 50000,
        bonus: 10000
    };

    return employee.salary + employee.bonus;
}
```

The object is created inside the function and does not escape.

An optimizing engine might determine that it does not need to allocate the object in its ordinary form.

It might replace the object's properties with individual values.

This is related to escape analysis and scalar replacement.

Potential benefits:

- Fewer allocations.
- Less garbage collection work.
- Faster execution.

But optimization is not guaranteed. It depends on the engine, code and runtime behavior.

## **JavaScript engine debugging**

You can inspect V8 behavior using Node.js.

First, check your Node version:

```
node -v
```

Node.js provides V8-related debugging flags, although available flags change across versions.

For example:

```
node --v8-options
```

This lists supported V8 flags.

Some V8 diagnostic flags expose optimization information. They are implementation-specific and should not be used as application dependencies.

### **Chrome DevTools**

For ordinary frontend development, prefer:

- Performance panel for execution and rendering bottlenecks.
- Memory panel for allocations and leaks.
- Coverage panel for unused JavaScript and CSS.
- Sources panel for breakpoints and call stacks.

Do not use internal V8 flags as a substitute for measuring real user experience.

## **Practical performance comparison**

Consider two ways to create employee objects.

Version A:

```
function createEmployeeA(name, salary) {
    const employee = {};

    employee.name = name;
    employee.salary = salary;

    return employee;
}
```

Version B:

```
function createEmployeeB(name, salary) {
    return {
        name,
        salary
    };
}
```

Both are valid JavaScript.

Version B communicates the intended object shape immediately.

For performance-sensitive code, consistent object structures are generally a good practice.

But do not claim Version B is always faster. Modern engines optimize both patterns in many situations.

Measure before changing production code.

## **Advanced interview questions with answers**

Q1. What is a JavaScript engine?

Answer:

A JavaScript engine parses, executes and optimizes JavaScript code. V8, SpiderMonkey and JavaScriptCore are examples.

Q2. What is the difference between a JavaScript engine and a runtime?

Answer:

The engine executes JavaScript. The runtime provides additional APIs and services such as timers, networking, filesystem access or DOM APIs.

Q3. What is JIT compilation?

Answer:

Just-In-Time compilation compiles code during execution. Engines use runtime information to optimize frequently executed code.

Q4. What is Ignition?

Answer:

Ignition is V8's interpreter. It executes bytecode generated from JavaScript source code.

Q5. What is TurboFan?

Answer:

TurboFan is V8's optimizing compiler. It uses runtime feedback to generate optimized machine code.

Q6. What is deoptimization?

Answer:

Deoptimization happens when optimized code's assumptions become invalid. The engine returns to a more general execution path while preserving correct behavior.

Q7. What are hidden classes?

Answer:

Hidden classes, commonly discussed as V8 Maps, describe object structures and help the engine optimize property access.

Q8. What is inline caching?

Answer:

Inline caching records information about property access behavior. It helps optimize repeated operations when object shapes are predictable.

Q9. What are monomorphic and polymorphic access sites?

Answer:

A monomorphic access site commonly sees one object shape. A polymorphic site sees a small number of shapes. A megamorphic site sees many shapes.

Q10. Why can inconsistent object structures affect performance?

Answer:

They can make property access specialization less effective because the engine encounters different object shapes.

Q11. What is generational garbage collection?

Answer:

It organizes objects according to their expected lifetime. Young objects are collected frequently, while longer-lived objects are managed in older generations.

Q12. What is escape analysis?

Answer:

It analyzes whether an object or value escapes its creation scope. The engine might optimize allocations when an object does not need to exist as a separate object.

Q13. Why should you avoid making assumptions about exact optimization thresholds?

Answer:

Optimization depends on engine version, runtime feedback, code structure and execution conditions. There is no universal fixed call count.

Q14. Does JavaScript compile to machine code?

Answer:

Modern JavaScript engines can compile frequently executed code to machine code. They also use interpreters and other execution components.

Q15. Is V8 used only in Chrome?

Answer:

No. Node.js and several other environments use V8.

## **Practical coding and reasoning problems**

### **Problem 1: Identify the object-shape difference**

Code:

```
const employee1 = {
    name: "Ravi",
    salary: 50000
};

const employee2 = {
    salary: 60000,
    name: "Ananya"
};
```

Question: Do these objects have the same property structure?

Answer:

They have the same final property names, but their properties were initialized in different orders.

V8 might assign them different internal Maps.

A consistent structure:

```
function createEmployee(name, salary) {
    return {
        name,
        salary
    };
}

const employee1 = createEmployee("Ravi", 50000);
const employee2 = createEmployee("Ananya", 60000);
```

### **Problem 2: Identify a possible deoptimization trigger**

```
function calculate(value) {
    return value * 2;
}

for (let i = 0; i < 10000; i++) {
    calculate(i);
}

calculate("hello");
```

Answer:

The function first receives numeric values, then receives a string.

The engine's numeric specialization might no longer apply.

It must preserve the correct JavaScript behavior for the string input.

### **Problem 3: Identify an array optimization concern**

```
const values = [10, 20, 30];

values[100] = 500;
values.push("hello");
```

Answer:

Two changes occur:

1. Assigning index 100 creates holes between existing elements and index 100.
2. Adding a string introduces mixed element types.

These changes might require a more general internal array representation.

### **Problem 4: Explain why this function might be optimized**

```
function calculateSquare(number) {
    return number * number;
}

for (let i = 0; i < 100000; i++) {
    calculateSquare(i);
}
```

Answer:

The function executes repeatedly with numeric inputs.

The engine might identify it as a hot function and specialize the multiplication operation.

The exact optimization decision is engine-dependent.
