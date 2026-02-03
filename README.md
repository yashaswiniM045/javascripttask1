

---

##  SECTION A: Technical Questions

### 1. Difference between `var`, `let`, and `const`

| Feature          | var             | let          | const        |
| ---------------- | --------------- | ------------ | ------------ |
| Scope            | Function-scoped | Block-scoped | Block-scoped |
| Redeclaration    | Allowed         | Not allowed  | Not allowed  |
| Reinitialization | Allowed         | Allowed      | Not allowed  |

---

### 2. Which keyword allows redeclaration and why?

**`var`** allows redeclaration because it was designed before block scope existed in JavaScript, resulting in less strict scoping rules.

---

### 3. Which keyword allows reinitialization?

* `var`
* `let`

---

### 4. Which keyword does not allow redeclaration and reinitialization?

**`const`** — it must be initialized once and cannot be changed afterward.

---

### 5. Why should `const` be used for fixed values?

Because it:

* Prevents accidental reassignment
* Makes code safer and more predictable
* Improves readability and clearly shows intent

---

### 6. What error occurs when redeclaring a `let` variable?

**Error:**

```
SyntaxError: Identifier has already been declared
```

**Reason:** `let` does not allow redeclaration in the same scope.

---

### 7. What error occurs when reassigning a `const` variable?

**Error:**

```
TypeError: Assignment to constant variable
```

**Reason:** `const` variables cannot be reassigned after initialization.

---

### 8. Which keyword is preferred in modern JavaScript and why?

**`const`** is preferred because it enforces immutability and reduces bugs.
Use **`let`** only when reassignment is required.

---

### 9. Can `const` be declared without initialization? Explain.

❌ No.

```js
const x; // Error
```

**Reason:** `const` must be initialized at the time of declaration.

---

### 10. When should `var` be avoided?

Avoid `var` because:

* It ignores block scope
* It can cause unexpected bugs due to hoisting
* Modern alternatives (`let`, `const`) are safer

---

## 💻 SECTION B: Code-Based Questions

### 11. Predict the output

```js
var a = 10;
a = 20;
var a = 30;
console.log(a);
```

**Output:** `30`
**Reason:** `var` allows both redeclaration and reinitialization.

---

### 12. Predict the output

```js
let b = 5;
b = 15;
console.log(b);
```

**Output:** `15`
**Reason:** `let` allows reinitialization but not redeclaration.

---

### 13. Identify the error

```js
let x = 10;
let x = 20;
```

**Error:**

```
SyntaxError: Identifier 'x' has already been declared
```

**Reason:** `let` cannot be redeclared in the same scope.

---

### 14. Identify the error

```js
const y = 50;
y = 100;
```

**Error:**

```
TypeError: Assignment to constant variable
```

**Reason:** `const` values cannot be reassigned.

---

### 15. Program using `var` to show redeclaration

```js
var num = 1;
var num = 2;

console.log(num); // 2
```

---

### 16. Program using `let` to show reinitialization

```js
let count = 5;
count = 10;

console.log(count); // 10
```

---

### 17. Program using `const` and explanation

```js
const PI = 3.14;
// PI = 3.1415; // Error

console.log(PI);
```

**Explanation:** `const` prevents reassignment, so the value cannot be changed.

---

### 18. Convert `var` to `let` where applicable

```js
// Before
var age = 25;

// After
let age = 25;
```

---

### 19. Convert `var` to `const` where applicable

```js
// Before
var country = "India";

// After
const country = "India";
```

---

### 20. Own examples for `var`, `let`, and `const`

```js
// var example
var city = "Delhi";
var city = "Mumbai";

// let example
let score = 50;
score = 80;

// const example
const MAX_USERS = 100;
```

---
