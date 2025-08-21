# JavaScript Callbacks - The Ultimate Guide                                                                
## Roman Urdu mein Complete Callbacks Mastery                                                                                         



---

## Table of Contents
1.  [Introduction to Callbacks](#introduction-to-callbacks)
2.  [Basic Callback Concepts](#basic-callback-concepts)
3.  [Function Types in Callbacks](#function-types-in-callbacks)
4.  [Synchronous vs Asynchronous Callbacks](#synchronous-vs-asynchronous-callbacks)
5.  [Higher-Order Functions](#higher-order-functions)
6.  [Array Methods with Callbacks](#array-methods-with-callbacks)
7.  [Event Handling with Callbacks](#event-handling-with-callbacks)
8.  [Timer Functions](#timer-functions)
9.  [Callback Hell](#callback-hell)
10. [Error Handling in Callbacks](#error-handling-in-callbacks)
11. [Advanced Callback Patterns](#advanced-callback-patterns)
12. [Real-World Examples](#real-world-examples)
13. [Best Practices](#best-practices)
14. [Interview Questions](#interview-questions)
15. [Modern Alternatives](#modern-alternatives)

---



## Introduction to Callbacks

### Callback kya hai?

**Callback** ek function hai jo dusre function ke parameter ke roop mein pass kiya jata hai aur baad mein execute hota hai. Ye JavaScript mein asynchronous programming ka foundation hai.

**Simple Definition:** Callback matlab "baad mein call karna" - jab koi kaam complete ho jaye tab ye function call hota hai.

```javascript
// Basic callback example
function greetUser(name, callback) {
    console.log('Hello ' + name);
    callback(); // Callback function ko call kar rahe hain
}

function afterGreeting() {
    console.log('Greeting complete ho gaya!');
}

// Usage
greetUser('Ahmad', afterGreeting);
// Output:
// Hello Ahmad
// Greeting complete ho gaya!
```

### Callback kyon zaroori hai?

1. **Asynchronous Operations** - Network requests, file operations
2. **Event Handling** - User interactions, DOM events
3. **Reusable Code** - Same function different actions ke saath
4. **Flow Control** - Code execution ka sequence control karna

---

## Basic Callback Concepts

### 1. Function as First-Class Citizens

JavaScript mein functions first-class citizens hain, matlab:

```javascript
// Function ko variable mein store kar sakte hain
const myFunction = function() {
    console.log('Function stored in variable');
};

// Function ko parameter mein pass kar sakte hain
function executeCallback(callback) {
    callback();
}

// Function ko return kar sakte hain
function createFunction() {
    return function() {
        console.log('Returned function');
    };
}

// Examples
executeCallback(myFunction); // Function stored in variable

const newFunc = createFunction();
newFunc(); // Returned function
```

### 2. Anonymous Callbacks

**Anonymous Function:** Bina naam ke function jo directly pass kiya jata hai.

```javascript
// Named function callback
function namedCallback() {
    console.log('Named callback executed');
}

someFunction(namedCallback);

// Anonymous function callback
someFunction(function() {
    console.log('Anonymous callback executed');
});

// Arrow function callback (ES6)
someFunction(() => {
    console.log('Arrow function callback');
});
```

### 3. Basic Callback Examples

```javascript
// Example 1: Calculator with callback
function calculate(num1, num2, operation) {
    return operation(num1, num2);
}

function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

console.log(calculate(5, 3, add));      // 8
console.log(calculate(5, 3, multiply)); // 15

// Anonymous callback
console.log(calculate(10, 2, function(a, b) {
    return a - b;
})); // 8

// Arrow function callback
console.log(calculate(10, 2, (a, b) => a / b)); // 5
```

---

## Function Types in Callbacks

### 1. Regular Function Declaration

```javascript
// Function declaration
function processData(data, callback) {
    console.log('Processing:', data);
    callback(data.toUpperCase());
}

function handleResult(result) {
    console.log('Result:', result);
}

processData('hello world', handleResult);
// Output:
// Processing: hello world
// Result: HELLO WORLD
```

### 2. Function Expression

```javascript
// Function expression
const processData = function(data, callback) {
    setTimeout(() => {
        const result = data * 2;
        callback(result);
    }, 1000);
};

const handleResult = function(result) {
    console.log('Doubled result:', result);
};

processData(5, handleResult); // 1 second baad: Doubled result: 10
```

### 3. Arrow Functions

```javascript
// Arrow function callbacks
const numbers = [1, 2, 3, 4, 5];

// Traditional function
numbers.forEach(function(num) {
    console.log(num * 2);
});

// Arrow function
numbers.forEach(num => console.log(num * 2));

// Multi-line arrow function
numbers.forEach(num => {
    const doubled = num * 2;
    console.log(`${num} doubled is ${doubled}`);
});
```

---

## Synchronous vs Asynchronous Callbacks

### Synchronous Callbacks

**Explanation:** Ye callbacks immediately execute hote hain, code ka flow nahi rukta.

```javascript
// Synchronous callback example
const numbers = [1, 2, 3, 4, 5];

console.log('Start');

// forEach synchronous callback hai
numbers.forEach(num => {
    console.log('Number:', num);
});

console.log('End');

// Output order:
// Start
// Number: 1
// Number: 2 
// Number: 3
// Number: 4
// Number: 5
// End
```

### Asynchronous Callbacks

**Explanation:** Ye callbacks baad mein execute hote hain, code ka flow continue rehta hai.

```javascript
// Asynchronous callback example
console.log('Start');

setTimeout(() => {
    console.log('Async callback executed');
}, 1000);

console.log('End');

// Output order:
// Start
// End
// Async callback executed (1 second baad)
```

### Comparison Example

```javascript
function synchronousOperation(callback) {
    console.log('Sync operation start');
    callback('Sync result');
    console.log('Sync operation end');
}

function asynchronousOperation(callback) {
    console.log('Async operation start');
    setTimeout(() => {
        callback('Async result');
    }, 0);
    console.log('Async operation end');
}

console.log('=== Synchronous ===');
synchronousOperation(result => {
    console.log('Received:', result);
});

console.log('=== Asynchronous ===');
asynchronousOperation(result => {
    console.log('Received:', result);
});

console.log('=== After both calls ===');

// Output:
// === Synchronous ===
// Sync operation start
// Received: Sync result
// Sync operation end
// === Asynchronous ===
// Async operation start
// Async operation end
// === After both calls ===
// Received: Async result
```

---

## Higher-Order Functions

**Higher-Order Function:** Wo function jo dusre functions ko parameter mein leta hai ya function return karta hai.

### Basic Higher-Order Functions

```javascript
// Higher-order function example
function createMultiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

// Usage
const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5));  // 10
console.log(triple(4));  // 12

// One-liner arrow function version
const createMultiplier2 = factor => number => number * factor;

const quadruple = createMultiplier2(4);
console.log(quadruple(3)); // 12
```

### Function Composition

```javascript
// Function composition with callbacks
function compose(f, g) {
    return function(x) {
        return f(g(x));
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;

// Compose functions
const addOneAndDouble = compose(multiplyByTwo, addOne);

console.log(addOneAndDouble(3)); // (3 + 1) * 2 = 8

// Multiple function composition
function pipe(...functions) {
    return function(value) {
        return functions.reduce((result, func) => func(result), value);
    };
}

const processNumber = pipe(
    x => x + 1,      // Add 1
    x => x * 2,      // Multiply by 2
    x => x - 3       // Subtract 3
);

console.log(processNumber(5)); // ((5 + 1) * 2) - 3 = 9
```

### Practical Higher-Order Function

```javascript
// Debounce function - real-world example
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        // Clear previous timeout
        clearTimeout(timeoutId);
        
        // Set new timeout
        timeoutId = setTimeout(() => {
            func.apply(this, args);
        }, delay);
    };
}

// Usage with search functionality
function searchAPI(query) {
    console.log('Searching for:', query);
    // API call would go here
}

const debouncedSearch = debounce(searchAPI, 300);

// Simulate rapid typing - only last call will execute
debouncedSearch('a');
debouncedSearch('ab');
debouncedSearch('abc'); // Only this will execute after 300ms
```

---

## Array Methods with Callbacks

JavaScript arrays mein powerful methods hain jo callbacks use karte hain.

### 1. forEach() - Har Element Par Action

```javascript
const fruits = ['apple', 'banana', 'orange', 'mango'];

// Basic forEach
fruits.forEach(fruit => {
    console.log('Fruit:', fruit);
});

// With index
fruits.forEach((fruit, index) => {
    console.log(`${index + 1}. ${fruit}`);
});

// With array reference
fruits.forEach((fruit, index, array) => {
    console.log(`${fruit} (${index + 1} of ${array.length})`);
});

// Output:
// 1. apple
// 2. banana
// 3. orange
// 4. mango
```

### 2. map() - Transform Array

**Explanation:** Har element ko transform kar ke naya array banata hai.

```javascript
const numbers = [1, 2, 3, 4, 5];

// Double each number
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Transform to objects
const numberObjects = numbers.map(num => ({
    value: num,
    squared: num * num,
    even: num % 2 === 0
}));

console.log(numberObjects);
// [
//   { value: 1, squared: 1, even: false },
//   { value: 2, squared: 4, even: true },
//   ...
// ]

// String transformation
const names = ['ahmad', 'fatima', 'hassan'];
const capitalizedNames = names.map(name => 
    name.charAt(0).toUpperCase() + name.slice(1)
);
console.log(capitalizedNames); // ['Ahmad', 'Fatima', 'Hassan']
```

### 3. filter() - Array Filter Karna

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Even numbers filter
const evenNumbers = numbers.filter(num => num % 2 === 0);
console.log(evenNumbers); // [2, 4, 6, 8, 10]

// Greater than 5
const greaterThanFive = numbers.filter(num => num > 5);
console.log(greaterThanFive); // [6, 7, 8, 9, 10]

// Complex filtering
const users = [
    { name: 'Ahmad', age: 25, city: 'Karachi' },
    { name: 'Fatima', age: 30, city: 'Lahore' },
    { name: 'Hassan', age: 22, city: 'Karachi' },
    { name: 'Aisha', age: 28, city: 'Islamabad' }
];

const adultUsersFromKarachi = users.filter(user => 
    user.age >= 25 && user.city === 'Karachi'
);
console.log(adultUsersFromKarachi);
// [{ name: 'Ahmad', age: 25, city: 'Karachi' }]
```

### 4. reduce() - Array ko Single Value Mein Convert

```javascript
const numbers = [1, 2, 3, 4, 5];

// Sum of all numbers
const sum = numbers.reduce((accumulator, current) => {
    console.log(`Acc: ${accumulator}, Current: ${current}`);
    return accumulator + current;
}, 0);
console.log('Sum:', sum); // 15

// Find maximum
const max = numbers.reduce((max, current) => 
    current > max ? current : max
);
console.log('Max:', max); // 5

// Complex reduce - group by property
const transactions = [
    { type: 'income', amount: 1000 },
    { type: 'expense', amount: 200 },
    { type: 'income', amount: 1500 },
    { type: 'expense', amount: 300 },
];

const summary = transactions.reduce((acc, transaction) => {
    acc[transaction.type] = (acc[transaction.type] || 0) + transaction.amount;
    return acc;
}, {});

console.log(summary); 
// { income: 2500, expense: 500 }

// Count occurrences
const fruits = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const fruitCount = fruits.reduce((count, fruit) => {
    count[fruit] = (count[fruit] || 0) + 1;
    return count;
}, {});
console.log(fruitCount);
// { apple: 3, banana: 2, orange: 1 }
```

### 5. find() & findIndex()

```javascript
const users = [
    { id: 1, name: 'Ahmad', email: 'ahmad@email.com' },
    { id: 2, name: 'Fatima', email: 'fatima@email.com' },
    { id: 3, name: 'Hassan', email: 'hassan@email.com' }
];

// Find user by id
const user = users.find(user => user.id === 2);
console.log(user); // { id: 2, name: 'Fatima', email: 'fatima@email.com' }

// Find index
const userIndex = users.findIndex(user => user.name === 'Hassan');
console.log(userIndex); // 2

// Find with complex condition
const premiumUser = users.find(user => 
    user.email.includes('premium') || user.name === 'Ahmad'
);
console.log(premiumUser); // { id: 1, name: 'Ahmad', email: 'ahmad@email.com' }
```

### 6. some() & every()

```javascript
const numbers = [2, 4, 6, 8, 10];

// Check if some numbers are even
const hasEvenNumber = numbers.some(num => num % 2 === 0);
console.log(hasEvenNumber); // true

// Check if all numbers are even
const allEvenNumbers = numbers.every(num => num % 2 === 0);
console.log(allEvenNumbers); // true

const mixedNumbers = [1, 2, 3, 4, 5];
const hasOddNumber = mixedNumbers.some(num => num % 2 !== 0);
console.log(hasOddNumber); // true

const allOddNumbers = mixedNumbers.every(num => num % 2 !== 0);
console.log(allOddNumbers); // false

// Real-world example
const users = [
    { name: 'Ahmad', age: 25, verified: true },
    { name: 'Fatima', age: 17, verified: false },
    { name: 'Hassan', age: 30, verified: true }
];

const hasMinorUser = users.some(user => user.age < 18);
console.log('Has minor user:', hasMinorUser); // true

const allVerified = users.every(user => user.verified);
console.log('All verified:', allVerified); // false
```

---

## Event Handling with Callbacks

### 1. DOM Events

```javascript
// Button click event
const button = document.getElementById('myButton');

// Traditional function
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
    console.log('Event type:', event.type);
    console.log('Target:', event.target);
});

// Arrow function
button.addEventListener('click', (event) => {
    console.log('Arrow function click handler');
});

// Named function
function handleButtonClick(event) {
    console.log('Named function click handler');
    // Prevent default behavior if needed
    event.preventDefault();
}

button.addEventListener('click', handleButtonClick);

// Remove event listener
button.removeEventListener('click', handleButtonClick);
```

### 2. Input Events

```javascript
const inputField = document.getElementById('searchInput');

// Input event with debouncing
let debounceTimer;
inputField.addEventListener('input', function(event) {
    const query = event.target.value;
    
    // Clear previous timer
    clearTimeout(debounceTimer);
    
    // Set new timer
    debounceTimer = setTimeout(() => {
        console.log('Searching for:', query);
        // Perform search operation
        searchFunction(query);
    }, 300);
});

function searchFunction(query) {
    if (query.length > 2) {
        console.log(`API call for: ${query}`);
        // Make API call here
    }
}

// Form submission
const form = document.getElementById('myForm');
form.addEventListener('submit', function(event) {
    event.preventDefault(); // Form submit nahi hoga
    
    const formData = new FormData(event.target);
    const data = Object.fromEntries(formData.entries());
    
    console.log('Form data:', data);
    
    // Process form data
    processFormData(data, function(result) {
        console.log('Form processed:', result);
    });
});
```

### 3. Custom Events

```javascript
// Custom event creation and handling
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(eventName, callback) {
        if (!this.events[eventName]) {
            this.events[eventName] = [];
        }
        this.events[eventName].push(callback);
    }
    
    emit(eventName, data) {
        if (this.events[eventName]) {
            this.events[eventName].forEach(callback => {
                callback(data);
            });
        }
    }
    
    off(eventName, callback) {
        if (this.events[eventName]) {
            this.events[eventName] = this.events[eventName].filter(
                cb => cb !== callback
            );
        }
    }
}

// Usage
const emitter = new EventEmitter();

// Add event listeners
emitter.on('user-login', (userData) => {
    console.log('User logged in:', userData.name);
});

emitter.on('user-login', (userData) => {
    console.log('Logging activity for user:', userData.id);
});

// Emit event
emitter.emit('user-login', { id: 1, name: 'Ahmad' });

// Real-world example - Shopping Cart
class ShoppingCart {
    constructor() {
        this.items = [];
        this.eventEmitter = new EventEmitter();
    }
    
    addItem(item) {
        this.items.push(item);
        this.eventEmitter.emit('item-added', { item, cart: this.items });
    }
    
    removeItem(itemId) {
        this.items = this.items.filter(item => item.id !== itemId);
        this.eventEmitter.emit('item-removed', { itemId, cart: this.items });
    }
    
    on(event, callback) {
        this.eventEmitter.on(event, callback);
    }
}

const cart = new ShoppingCart();

cart.on('item-added', (data) => {
    console.log(`Item added: ${data.item.name}`);
    console.log(`Total items: ${data.cart.length}`);
});

cart.on('item-removed', (data) => {
    console.log(`Item removed with ID: ${data.itemId}`);
    console.log(`Remaining items: ${data.cart.length}`);
});

cart.addItem({ id: 1, name: 'Laptop', price: 50000 });
cart.addItem({ id: 2, name: 'Mouse', price: 1500 });
cart.removeItem(1);
```

---

## Timer Functions

### 1. setTimeout() - Ek Bar Execute Karna

```javascript
// Basic setTimeout
console.log('Start');

setTimeout(() => {
    console.log('This runs after 2 seconds');
}, 2000);

console.log('End');

// setTimeout with parameters
function greetUser(name, message) {
    console.log(`${message}, ${name}!`);
}

setTimeout(greetUser, 1000, 'Ahmad', 'Hello');

// Clearing timeout
const timeoutId = setTimeout(() => {
    console.log('This might not execute');
}, 3000);

// Cancel the timeout
clearTimeout(timeoutId);

// Practical example - Auto-logout
function startAutoLogout(minutes) {
    const milliseconds = minutes * 60 * 1000;
    
    const logoutTimer = setTimeout(() => {
        console.log('Auto-logout due to inactivity');
        // Perform logout
        performLogout();
    }, milliseconds);
    
    // Reset timer on user activity
    document.addEventListener('click', () => {
        clearTimeout(logoutTimer);
        console.log('User activity detected, resetting timer');
        startAutoLogout(minutes); // Restart timer
    });
    
    return logoutTimer;
}

function performLogout() {
    console.log('User logged out');
    // Logout logic here
}

// Start 5 minute auto-logout
startAutoLogout(5);
```

### 2. setInterval() - Repeatedly Execute Karna

```javascript
// Basic setInterval
let counter = 0;

const intervalId = setInterval(() => {
    counter++;
    console.log(`Counter: ${counter}`);
    
    // Stop after 5 iterations
    if (counter >= 5) {
        clearInterval(intervalId);
        console.log('Interval stopped');
    }
}, 1000);

// Digital Clock Example
function startDigitalClock() {
    const clockInterval = setInterval(() => {
        const now = new Date();
        const timeString = now.toLocaleTimeString();
        console.log(`Current Time: ${timeString}`);
        
        // Update DOM if element exists
        const clockElement = document.getElementById('digital-clock');
        if (clockElement) {
            clockElement.textContent = timeString;
        }
    }, 1000);
    
    return clockInterval;
}

// Progress Bar Example
function animateProgressBar(duration) {
    const startTime = Date.now();
    const intervalTime = 50; // Update every 50ms
    
    const progressInterval = setInterval(() => {
        const elapsed = Date.now() - startTime;
        const progress = Math.min((elapsed / duration) * 100, 100);
        
        console.log(`Progress: ${progress.toFixed(1)}%`);
        
        // Update progress bar
        const progressBar = document.getElementById('progress-bar');
        if (progressBar) {
            progressBar.style.width = `${progress}%`;
        }
        
        // Complete
        if (progress >= 100) {
            clearInterval(progressInterval);
            console.log('Progress complete!');
        }
    }, intervalTime);
    
    return progressInterval;
}

// Usage
const clockId = startDigitalClock();
const progressId = animateProgressBar(5000); // 5 second progress

// Stop after 10 seconds
setTimeout(() => {
    clearInterval(clockId);
    clearInterval(progressId);
}, 10000);
```

### 3. Advanced Timer Patterns

```javascript
// Recursive setTimeout (better than setInterval for some cases)
function recursiveTimeout(callback, interval, iterations = Infinity) {
    let count = 0;
    
    function execute() {
        if (count < iterations) {
            callback(count);
            count++;
            setTimeout(execute, interval);
        }
    }
    
    execute();
}

// Usage
recursiveTimeout((iteration) => {
    console.log(`Recursive execution #${iteration + 1}`);
}, 1000, 5);

// Throttle function using setTimeout
function throttle(func, limit) {
    let inThrottle;
    
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            
            setTimeout(() => {
                inThrottle = false;
            }, limit);
        }
    };
}

// Usage - scroll event throttling
const handleScroll = throttle(() => {
    console.log('Scroll event handled');
}, 100);

window.addEventListener('scroll', handleScroll);
```

---

## Callback Hell

**Callback Hell kya hai?**
Jab multiple nested callbacks use karte hain to code pyramid shape mein ban jata hai, jise padhna aur maintain karna mushkil ho jata hai.

### 1. Callback Hell Example

```javascript
// Callback Hell - Pyramid of Doom
function getUserData(userId, callback) {
    setTimeout(() => {
        console.log('User data fetched');
        callback(null, { id: userId, name: 'Ahmad' });
    }, 1000);
}

function getUserPosts(userId, callback) {
    setTimeout(() => {
        console.log('User posts fetched');
        callback(null, [{ id: 1, title: 'First Post' }]);
    }, 1000);
}

function getPostComments(postId, callback) {
    setTimeout(() => {
        console.log('Post comments fetched');
        callback(null, [{ id: 1, comment: 'Great post!' }]);
    }, 1000);
}

// Nested callbacks - Callback Hell!
getUserData(1, (err, user) => {
    if (err) {
        console.error('Error getting user:', err);
        return;
    }
    
    getUserPosts(user.id, (err, posts) => {
        if (err) {
            console.error('Error getting posts:', err);
            return;
        }
        
        getPostComments(posts[0].id, (err, comments) => {
            if (err) {
                console.error('Error getting comments:', err);
                return;
            }
            
            // Finally got all data
            console.log('Complete data:', {
                user,
                posts,
                comments
            });
        });
    });
});
```

### 2. Callback Hell Problems

1. **Readability** - Code padhna mushkil
2. **Maintainability** - Changes karna mushkil
3. **Error Handling** - Har level par error handling
4. **Debugging** - Debug karna complex
5. **Testing** - Unit testing mushkil

### 3. Solutions to Callback Hell

#### Solution 1: Named Functions

```javascript
// Break callbacks into named functions
function handleError(err, context) {
    console.error(`Error in ${context}:`, err);
}

function handleComments(user, posts) {
    return (err, comments) => {
        if (err) {
            handleError(err, 'getting comments');
            return;
        }
        
        console.log('Complete data:', {
            user,
            posts,
            comments
        });
    };
}

function handlePosts(user) {
    return (err, posts) => {
        if (err) {
            handleError(err, 'getting posts');
            return;
        }
        
        getPostComments(posts[0].id, handleComments(user, posts));
    };
}

function handleUser(err, user) {
    if (err) {
        handleError(err, 'getting user');
        return;
    }
    
    getUserPosts(user.id, handlePosts(user));
}

// Clean, readable code
getUserData(1, handleUser);
```

#### Solution 2: Modularization

```javascript
// Create a module for data operations
class DataService {
    getUserData(userId, callback) {
        setTimeout(() => {
            console.log('User data fetched');
            callback(null, { id: userId, name: 'Ahmad' });
        }, 1000);
    }
    
    getUserPosts(userId, callback) {
        setTimeout(() => {
            console.log('User posts fetched');
            callback(null, [{ id: 1, title: 'First Post' }]);
        }, 1000);
    }
    
    getPostComments(postId, callback) {
        setTimeout(() => {
            console.log('Post comments fetched');
            callback(null, [{ id: 1, comment: 'Great post!' }]);
        }, 1000);
    }
    
    getCompleteUserData(userId, callback) {
        this.getUserData(userId, (err, user) => {
            if (err) return callback(err);
            
            this.getUserPosts(user.id, (err, posts) => {
                if (err) return callback(err);
                
                this.getPostComments(posts[0].id, (err, comments) => {
                    if (err) return callback(err);
                    
                    callback(null, { user, posts, comments });
                });
            });
        });
    }
}

// Usage
const dataService = new DataService();
dataService.getCompleteUserData(1, (err, data) => {
    if (err) {
        console.error('Error:', err);
        return;
    }
    
    console.log('Complete data:', data);
});
```

#### Solution 3: Control Flow Libraries (Example Pattern)

```javascript
// Async control flow pattern
function series(tasks, callback) {
    let currentIndex = 0;
    const results = [];
    
    function runNext() {
        if (currentIndex >= tasks.length) {
            callback(null, results);
            return;
        }
        
        const currentTask = tasks[currentIndex];
        currentTask((err, result) => {
            if (err) {
                callback(err);
                return;
            }
            
            results.push(result);
            currentIndex++;
            runNext();
        });
    }
    
    runNext();
}

// Usage
const tasks = [
    (callback) => {
        getUserData(1, callback);
    },
    (callback) => {
        // Use previous result (simplified for demo)
        getUserPosts(1, callback);
    },
    (callback) => {
        getPostComments(1, callback);
    }
];

series(tasks, (err, results) => {
    if (err) {
        console.error('Series error:', err);
        return;
    }
    
    const [user, posts, comments] = results;
    console.log('All data:', { user, posts, comments });
});
```

---

## Error Handling in Callbacks

### 1. Standard Error-First Callback Pattern

Node.js mein standard pattern hai ke callback ka pehla parameter error hota hai.

```javascript
// Standard error-first callback
function readFile(filename, callback) {
    // Simulate file reading
    setTimeout(() => {
        if (filename === 'nonexistent.txt') {
            const error = new Error('File not found');
            callback(error, null); // Error first
        } else {
            const data = 'File content here';
            callback(null, data); // No error, data second
        }
    }, 1000);
}

// Usage
readFile('existing.txt', (err, data) => {
    if (err) {
        console.error('Error reading file:', err.message);
        return;
    }
    
    console.log('File data:', data);
});

readFile('nonexistent.txt', (err, data) => {
    if (err) {
        console.error('Expected error:', err.message);
        return;
    }
    
    console.log('File data:', data); // Won't execute
});
```

### 2. Custom Error Types

```javascript
// Custom error classes
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = 'ValidationError';
        this.field = field;
    }
}

class NetworkError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.name = 'NetworkError';
        this.statusCode = statusCode;
    }
}

// Function with custom error handling
function validateAndSaveUser(userData, callback) {
    // Validation
    if (!userData.email) {
        const error = new ValidationError('Email is required', 'email');
        return callback(error);
    }
    
    if (!userData.name) {
        const error = new ValidationError('Name is required', 'name');
        return callback(error);
    }
    
    // Simulate network operation
    setTimeout(() => {
        const success = Math.random() > 0.3; // 70% success rate
        
        if (!success) {
            const error = new NetworkError('Server not responding', 500);
            return callback(error);
        }
        
        const user = { id: Date.now(), ...userData };
        callback(null, user);
    }, 1000);
}

// Usage with error type handling
validateAndSaveUser({ email: 'test@email.com' }, (err, user) => {
    if (err) {
        if (err instanceof ValidationError) {
            console.error(`Validation Error in ${err.field}: ${err.message}`);
        } else if (err instanceof NetworkError) {
            console.error(`Network Error ${err.statusCode}: ${err.message}`);
        } else {
            console.error('Unknown Error:', err.message);
        }
        return;
    }
    
    console.log('User saved:', user);
});
```

### 3. Error Recovery Strategies

```javascript
// Retry mechanism with exponential backoff
function withRetry(operation, maxRetries = 3, baseDelay = 1000) {
    let attempt = 0;
    
    function executeWithRetry(callback) {
        attempt++;
        
        operation((err, result) => {
            if (err && attempt < maxRetries) {
                const delay = baseDelay * Math.pow(2, attempt - 1);
                console.log(`Attempt ${attempt} failed, retrying in ${delay}ms...`);
                
                setTimeout(() => {
                    executeWithRetry(callback);
                }, delay);
            } else {
                callback(err, result);
            }
        });
    }
    
    return executeWithRetry;
}

// Unreliable operation
function unreliableAPICall(callback) {
    setTimeout(() => {
        const success = Math.random() > 0.7; // 30% success rate
        
        if (success) {
            callback(null, { data: 'API response' });
        } else {
            callback(new Error('API call failed'));
        }
    }, 500);
}

// Usage with retry
const retryableAPICall = withRetry(unreliableAPICall, 3, 1000);

retryableAPICall((err, result) => {
    if (err) {
        console.error('Final error after all retries:', err.message);
    } else {
        console.log('Success:', result);
    }
});
```

---

## Advanced Callback Patterns

### 1. Parallel Execution

```javascript
// Execute callbacks in parallel
function parallel(tasks, callback) {
    const results = [];
    let completed = 0;
    let hasError = false;
    
    if (tasks.length === 0) {
        return callback(null, []);
    }
    
    tasks.forEach((task, index) => {
        task((err, result) => {
            if (hasError) return; // Don't process if already errored
            
            if (err) {
                hasError = true;
                callback(err);
                return;
            }
            
            results[index] = result; // Maintain order
            completed++;
            
            if (completed === tasks.length) {
                callback(null, results);
            }
        });
    });
}

// Example tasks
const parallelTasks = [
    (callback) => {
        setTimeout(() => callback(null, 'Task 1 result'), 1000);
    },
    (callback) => {
        setTimeout(() => callback(null, 'Task 2 result'), 500);
    },
    (callback) => {
        setTimeout(() => callback(null, 'Task 3 result'), 1500);
    }
];

parallel(parallelTasks, (err, results) => {
    if (err) {
        console.error('Parallel execution error:', err);
        return;
    }
    
    console.log('All tasks completed:', results);
});

// Parallel with limit (controlled concurrency)
function parallelLimit(tasks, limit, callback) {
    const results = [];
    let currentIndex = 0;
    let running = 0;
    let completed = 0;
    let hasError = false;
    
    if (tasks.length === 0) {
        return callback(null, []);
    }
    
    function startNext() {
        while (running < limit && currentIndex < tasks.length && !hasError) {
            const taskIndex = currentIndex;
            const task = tasks[taskIndex];
            currentIndex++;
            running++;
            
            task((err, result) => {
                running--;
                completed++;
                
                if (hasError) return;
                
                if (err) {
                    hasError = true;
                    callback(err);
                    return;
                }
                
                results[taskIndex] = result;
                
                if (completed === tasks.length) {
                    callback(null, results);
                } else {
                    startNext(); // Start next task
                }
            });
        }
    }
    
    startNext();
}

// Usage with limit
const heavyTasks = Array(10).fill(0).map((_, i) => {
    return (callback) => {
        console.log(`Starting task ${i + 1}`);
        setTimeout(() => {
            console.log(`Completed task ${i + 1}`);
            callback(null, `Result ${i + 1}`);
        }, 1000);
    };
});

parallelLimit(heavyTasks, 3, (err, results) => {
    if (err) {
        console.error('Limited parallel error:', err);
        return;
    }
    
    console.log('All heavy tasks completed');
});
```

### 2. Waterfall Pattern

```javascript
// Waterfall - pass result from one to next
function waterfall(tasks, callback) {
    let currentIndex = 0;
    
    function runNext(...args) {
        if (currentIndex >= tasks.length) {
            callback(null, ...args);
            return;
        }
        
        const currentTask = tasks[currentIndex];
        currentIndex++;
        
        // Add callback as last parameter
        const taskArgs = [...args, (err, ...results) => {
            if (err) {
                callback(err);
                return;
            }
            
            runNext(...results);
        }];
        
        currentTask.apply(null, taskArgs);
    }
    
    runNext();
}

// Example waterfall tasks
const waterfallTasks = [
    // First task - takes initial input
    (initialValue, callback) => {
        setTimeout(() => {
            const result = initialValue + 10;
            console.log(`First task: ${initialValue} + 10 = ${result}`);
            callback(null, result);
        }, 500);
    },
    
    // Second task - takes result from first
    (previousResult, callback) => {
        setTimeout(() => {
            const result = previousResult * 2;
            console.log(`Second task: ${previousResult} * 2 = ${result}`);
            callback(null, result, 'extra data');
        }, 500);
    },
    
    // Third task - takes results from second
    (number, extraData, callback) => {
        setTimeout(() => {
            const result = `Final: ${number} (${extraData})`;
            console.log(`Third task: ${result}`);
            callback(null, result);
        }, 500);
    }
];

// Start waterfall with initial value - need to modify to pass initial value
function startWaterfall(initialValue) {
    waterfall([
        (callback) => {
            // First task modified to accept initial value
            setTimeout(() => {
                const result = initialValue + 10;
                console.log(`First task: ${initialValue} + 10 = ${result}`);
                callback(null, result);
            }, 500);
        },
        (previousResult, callback) => {
            setTimeout(() => {
                const result = previousResult * 2;
                console.log(`Second task: ${previousResult} * 2 = ${result}`);
                callback(null, result, 'extra data');
            }, 500);
        },
        (number, extraData, callback) => {
            setTimeout(() => {
                const result = `Final: ${number} (${extraData})`;
                console.log(`Third task: ${result}`);
                callback(null, result);
            }, 500);
        }
    ], (err, finalResult) => {
        if (err) {
            console.error('Waterfall error:', err);
            return;
        }
        
        console.log('Waterfall complete:', finalResult);
    });
}

// Start with initial value 5
startWaterfall(5);
```

### 3. Queue Pattern

```javascript
// Callback queue implementation
class CallbackQueue {
    constructor(concurrency = 1) {
        this.concurrency = concurrency;
        this.running = 0;
        this.queue = [];
    }
    
    add(task, callback) {
        this.queue.push({ task, callback });
        this.process();
    }
    
    process() {
        if (this.running >= this.concurrency || this.queue.length === 0) {
            return;
        }
        
        const { task, callback } = this.queue.shift();
        this.running++;
        
        task((err, result) => {
            this.running--;
            
            // Call the original callback
            if (callback) {
                callback(err, result);
            }
            
            // Process next task
            this.process();
        });
    }
    
    drain(callback) {
        if (this.queue.length === 0 && this.running === 0) {
            callback();
        } else {
            // Check again after some time
            setTimeout(() => this.drain(callback), 10);
        }
    }
}

// Usage
const queue = new CallbackQueue(2); // Concurrency of 2

// Add tasks to queue
for (let i = 1; i <= 5; i++) {
    queue.add(
        (callback) => {
            console.log(`Starting task ${i}`);
            setTimeout(() => {
                console.log(`Completed task ${i}`);
                callback(null, `Result ${i}`);
            }, 1000 + Math.random() * 1000);
        },
        (err, result) => {
            if (err) {
                console.error(`Task error:`, err);
            } else {
                console.log(`Task finished with:`, result);
            }
        }
    );
}

// Wait for all tasks to complete
queue.drain(() => {
    console.log('All tasks in queue completed!');
});
```

---

## Real-World Examples

### 1. File Processing System

```javascript
// Simulated file operations (for demonstration)
const fs = {
    readFile: (path, options, callback) => {
        setTimeout(() => {
            if (path === 'error.txt') {
                callback(new Error('File not found'));
            } else {
                callback(null, `Content of ${path}`);
            }
        }, Math.random() * 1000);
    },
    
    writeFile: (path, data, callback) => {
        setTimeout(() => {
            if (Math.random() > 0.1) { // 90% success rate
                callback(null);
            } else {
                callback(new Error('Write failed'));
            }
        }, Math.random() * 500);
    },
    
    stat: (path, callback) => {
        setTimeout(() => {
            callback(null, {
                size: Math.floor(Math.random() * 10000),
                isFile: () => true,
                isDirectory: () => false,
                mtime: new Date()
            });
        }, 100);
    }
};

// File processing with callbacks
class FileProcessor {
    constructor() {
        this.processors = new Map();
    }
    
    // Register file processor
    registerProcessor(extension, processor) {
        this.processors.set(extension, processor);
    }
    
    // Process single file
    processFile(filePath, callback) {
        const ext = filePath.split('.').pop();
        const processor = this.processors.get(ext);
        
        if (!processor) {
            return callback(new Error(`No processor found for .${ext} files`));
        }
        
        console.log(`Processing ${filePath}...`);
        processor(filePath, callback);
    }
    
    // Process multiple files
    processFiles(filePaths, callback) {
        const results = [];
        let completed = 0;
        let hasError = false;
        
        if (filePaths.length === 0) {
            return callback(null, []);
        }
        
        filePaths.forEach((filePath, index) => {
            this.processFile(filePath, (err, result) => {
                if (hasError) return;
                
                completed++;
                
                if (err) {
                    hasError = true;
                    return callback(err);
                }
                
                results[index] = result;
                
                if (completed === filePaths.length) {
                    callback(null, results);
                }
            });
        });
    }
}

// File processors
function processTextFile(filePath, callback) {
    fs.readFile(filePath, 'utf8', (err, content) => {
        if (err) {
            return callback(err);
        }
        
        // Process text file
        const wordCount = content.split(/\s+/).length;
        const lineCount = content.split('\n').length;
        
        callback(null, {
            filePath,
            type: 'text',
            wordCount,
            lineCount,
            size: content.length
        });
    });
}

function processImageFile(filePath, callback) {
    fs.stat(filePath, (err, stats) => {
        if (err) {
            return callback(err);
        }
        
        // Simulate image processing
        setTimeout(() => {
            callback(null, {
                filePath,
                type: 'image',
                size: stats.size,
                lastModified: stats.mtime
            });
        }, 100);
    });
}

// Usage
const processor = new FileProcessor();
processor.registerProcessor('txt', processTextFile);
processor.registerProcessor('md', processTextFile);
processor.registerProcessor('jpg', processImageFile);
processor.registerProcessor('png', processImageFile);

const filesToProcess = [
    'document1.txt',
    'document2.md',
    'image1.jpg',
    'image2.png'
];

processor.processFiles(filesToProcess, (err, results) => {
    if (err) {
        console.error('Processing error:', err);
        return;
    }
    
    console.log('Processing complete!');
    console.log(`Processed ${results.length} files`);
    
    const summary = results.reduce((acc, result) => {
        acc[result.type] = (acc[result.type] || 0) + 1;
        return acc;
    }, {});
    
    console.log('Summary:', summary);
});
```

### 2. HTTP Request Manager with Callbacks

```javascript
// HTTP Request Manager with retry and caching
class HTTPRequestManager {
    constructor(options = {}) {
        this.maxRetries = options.maxRetries || 3;
        this.retryDelay = options.retryDelay || 1000;
        this.cache = new Map();
        this.cacheExpiry = options.cacheExpiry || 5 * 60 * 1000; // 5 minutes
    }
    
    request(url, options = {}, callback) {
        // Check cache first
        const cacheKey = this.getCacheKey(url, options);
        const cached = this.cache.get(cacheKey);
        
        if (cached && Date.now() - cached.timestamp < this.cacheExpiry) {
            console.log('Cache hit for:', url);
            return setTimeout(() => callback(null, cached.data), 0);
        }
        
        this.makeRequest(url, options, 0, (err, data) => {
            if (err) {
                callback(err);
                return;
            }
            
            // Cache successful responses
            this.cache.set(cacheKey, {
                data,
                timestamp: Date.now()
            });
            
            callback(null, data);
        });
    }
    
    makeRequest(url, options, attempt, callback) {
        console.log(`Making request to ${url} (attempt ${attempt + 1})`);
        
        // Simulate HTTP request
        setTimeout(() => {
            const success = Math.random() > 0.3; // 70% success rate
            
            if (!success && attempt < this.maxRetries) {
                console.log(`Request failed, retrying in ${this.retryDelay}ms...`);
                setTimeout(() => {
                    this.makeRequest(url, options, attempt + 1, callback);
                }, this.retryDelay);
                return;
            }
            
            if (!success) {
                callback(new Error(`Request failed after ${this.maxRetries + 1} attempts`));
                return;
            }
            
            // Simulate response
            const data = {
                url,
                timestamp: Date.now(),
                data: `Response from ${url}`,
                status: 200
            };
            
            callback(null, data);
        }, 500 + Math.random() * 1000);
    }
    
    getCacheKey(url, options) {
        return `${url}-${JSON.stringify(options)}`;
    }
    
    // Batch requests
    batchRequest(requests, callback) {
        const results = [];
        let completed = 0;
        let hasError = false;
        
        if (requests.length === 0) {
            return callback(null, []);
        }
        
        requests.forEach((request, index) => {
            this.request(request.url, request.options || {}, (err, data) => {
                if (hasError) return;
                
                if (err) {
                    hasError = true;
                    callback(err);
                    return;
                }
                
                results[index] = { ...request, response: data };
                completed++;
                
                if (completed === requests.length) {
                    callback(null, results);
                }
            });
        });
    }
}

// Usage
const requestManager = new HTTPRequestManager({
    maxRetries: 2,
    retryDelay: 1000,
    cacheExpiry: 10000 // 10 seconds for demo
});

// Single request
requestManager.request('https://api.example.com/users', {}, (err, data) => {
    if (err) {
        console.error('Request error:', err.message);
        return;
    }
    
    console.log('Single request success:', data);
});

// Batch requests
const batchRequests = [
    { url: 'https://api.example.com/users' },
    { url: 'https://api.example.com/posts' },
    { url: 'https://api.example.com/comments' }
];

requestManager.batchRequest(batchRequests, (err, results) => {
    if (err) {
        console.error('Batch request error:', err.message);
        return;
    }
    
    console.log('Batch requests complete:');
    results.forEach(result => {
        console.log(`- ${result.url}: Success`);
    });
});
```

---

## Best Practices

### 1. Naming Conventions

```javascript
//  Good naming
function fetchUserData(userId, onComplete) {
    // Implementation
}

function processPayment(amount, onSuccess, onError) {
    // Implementation
}

// L Bad naming
function getData(id, cb) {
    // Implementation
}

function doStuff(x, y, z) {
    // Implementation
}

//  Descriptive callback names
function validateEmail(email, onValidationComplete) {
    setTimeout(() => {
        const isValid = email.includes('@');
        onValidationComplete(isValid ? null : new Error('Invalid email'), isValid);
    }, 100);
}

// Usage is clear
validateEmail('test@example.com', (error, isValid) => {
    if (error) {
        console.error('Validation error:', error.message);
        return;
    }
    
    console.log('Email is valid:', isValid);
});
```

### 2. Error Handling Standards

```javascript
//  Consistent error-first pattern
function readUserProfile(userId, callback) {
    if (!userId) {
        return callback(new Error('User ID is required'));
    }
    
    // Async operation
    setTimeout(() => {
        try {
            const user = { id: userId, name: 'Ahmad' };
            callback(null, user); // Success: error is null
        } catch (error) {
            callback(error); // Error: pass the error
        }
    }, 100);
}

//  Always check for errors first
readUserProfile(123, (err, user) => {
    if (err) {
        console.error('Error:', err.message);
        return; // Early return on error
    }
    
    // Success handling
    console.log('User:', user);
});

//  Custom error types for better handling
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = 'ValidationError';
        this.field = field;
    }
}

function validateUserData(userData, callback) {
    if (!userData.email) {
        return callback(new ValidationError('Email is required', 'email'));
    }
    
    if (!userData.name) {
        return callback(new ValidationError('Name is required', 'name'));
    }
    
    callback(null, userData);
}
```

### 3. Performance Best Practices

```javascript
//  Avoid creating functions in loops
const users = [1, 2, 3, 4, 5];

// L Bad: creates new function for each iteration
users.forEach(userId => {
    fetchUserData(userId, function(err, user) { // New function each time
        if (err) {
            console.error('Error:', err);
            return;
        }
        console.log('User:', user);
    });
});

//  Good: reuse function
function handleUserData(err, user) {
    if (err) {
        console.error('Error:', err);
        return;
    }
    console.log('User:', user);
}

users.forEach(userId => {
    fetchUserData(userId, handleUserData);
});

//  Debounce expensive callbacks
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId);
        
        timeoutId = setTimeout(() => {
            func.apply(this, args);
        }, delay);
    };
}

// Usage for search
const debouncedSearch = debounce((query) => {
    console.log('Searching for:', query);
    // Expensive API call
}, 300);

//  Throttle scroll events
function throttle(func, limit) {
    let inThrottle;
    
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            
            setTimeout(() => {
                inThrottle = false;
            }, limit);
        }
    };
}

const handleScroll = throttle(() => {
    console.log('Scroll event handled');
}, 100);

window.addEventListener('scroll', handleScroll);

//  Batch operations
function batchProcess(items, processor, batchSize = 5) {
    const results = [];
    let currentIndex = 0;
    
    function processBatch(callback) {
        const batch = items.slice(currentIndex, currentIndex + batchSize);
        
        if (batch.length === 0) {
            return callback(null, results);
        }
        
        let completed = 0;
        
        batch.forEach(item => {
            processor(item, (err, result) => {
                if (err) {
                    console.warn('Item processing error:', err.message);
                } else {
                    results.push(result);
                }
                
                completed++;
                
                if (completed === batch.length) {
                    currentIndex += batchSize;
                    
                    // Process next batch with small delay
                    setTimeout(() => processBatch(callback), 10);
                }
            });
        });
    }
    
    return processBatch;
}

// Usage
const largeDataSet = Array(100).fill(0).map((_, i) => ({ id: i, value: Math.random() }));

const batchProcessor = batchProcess(
    largeDataSet,
    (item, callback) => {
        // Simulate processing
        setTimeout(() => {
            callback(null, { ...item, processed: true });
        }, 10);
    },
    10 // Process 10 items at a time
);

batchProcessor((err, results) => {
    console.log(`Batch processing complete: ${results.length} items processed`);
});
```

---

## Interview Questions

### Beginner Level

**Q1: Callback function kya hai? Example de kar explain karein.**

**Answer:**
Callback ek function hai jo dusre function ke parameter mein pass kiya jata hai aur baad mein execute hota hai.

```javascript
function greetUser(name, callback) {
    console.log('Hello ' + name);
    callback();
}

function afterGreeting() {
    console.log('Greeting complete!');
}

greetUser('Ahmad', afterGreeting);
// Output:
// Hello Ahmad  
// Greeting complete!
```

**Q2: Synchronous aur Asynchronous callbacks mein kya farq hai?**

**Answer:**
- **Synchronous:** Immediately execute hote hain, code ka flow rukta nahi
- **Asynchronous:** Baad mein execute hote hain, code continue rehta hai

```javascript
// Synchronous callback
[1, 2, 3].forEach(num => console.log(num)); // Immediately executes

// Asynchronous callback  
setTimeout(() => console.log('Async'), 1000); // Executes after delay
```

**Q3: Array.map() aur Array.forEach() mein difference?**

**Answer:**
- `forEach()` sirf iteration karta hai, kuch return nahi karta
- `map()` naya array banata hai transformed values ke saath

```javascript
const numbers = [1, 2, 3];

// forEach - no return value
numbers.forEach(n => console.log(n * 2));

// map - returns new array
const doubled = numbers.map(n => n * 2); // [2, 4, 6]
```

### Intermediate Level

**Q4: Callback hell kya hai aur iska solution kya hai?**

**Answer:**
Nested callbacks ki wajah se code pyramid shape mein ban jata hai. Solutions:

1. Named functions use karein
2. Promises use karein  
3. Async/await use karein

```javascript
// Callback hell
getData(id, (err, data) => {
    getMoreData(data.id, (err, moreData) => {
        getEvenMoreData(moreData.id, (err, evenMoreData) => {
            // Deep nesting!
        });
    });
});

// Solution: Named functions
function handleFinalData(err, evenMoreData) {
    // Handle final data
}

function handleMoreData(err, moreData) {
    if (err) return console.error(err);
    getEvenMoreData(moreData.id, handleFinalData);
}

function handleData(err, data) {
    if (err) return console.error(err);
    getMoreData(data.id, handleMoreData);
}

getData(id, handleData);
```

**Q5: Error-first callback pattern kya hai?**

**Answer:**
Node.js mein standard pattern hai ke callback ka pehla parameter error hota hai.

```javascript
function readData(filename, callback) {
    if (filename === 'invalid') {
        callback(new Error('File not found'), null);
    } else {
        callback(null, 'File content');
    }
}

// Usage
readData('file.txt', (err, data) => {
    if (err) {
        console.error('Error:', err.message);
        return;
    }
    
    console.log('Data:', data);
});
```

**Q6: Higher-order functions kya hain?**

**Answer:**
Functions jo dusre functions ko parameter mein lete hain ya return karte hain.

```javascript
// Higher-order function
function createMultiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const double = createMultiplier(2);
console.log(double(5)); // 10

// Array methods are also higher-order functions
const numbers = [1, 2, 3, 4];
const evens = numbers.filter(n => n % 2 === 0); // [2, 4]
```

### Advanced Level

**Q7: Debouncing aur Throttling implement karein callbacks ke saath.**

**Answer:**

```javascript
// Debouncing - last call execute hota hai
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId);
        
        timeoutId = setTimeout(() => {
            func.apply(this, args);
        }, delay);
    };
}

// Throttling - fixed interval par execute hota hai
function throttle(func, limit) {
    let inThrottle;
    
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            
            setTimeout(() => {
                inThrottle = false;
            }, limit);
        }
    };
}

// Usage
const debouncedSearch = debounce(query => {
    console.log('Searching:', query);
}, 300);

const throttledScroll = throttle(() => {
    console.log('Scroll handled');
}, 100);
```

**Q8: Parallel aur Series execution implement karein.**

**Answer:**

```javascript
// Parallel execution
function parallel(tasks, callback) {
    const results = [];
    let completed = 0;
    
    if (tasks.length === 0) {
        return callback(null, []);
    }
    
    tasks.forEach((task, index) => {
        task((err, result) => {
            if (err) {
                return callback(err);
            }
            
            results[index] = result;
            completed++;
            
            if (completed === tasks.length) {
                callback(null, results);
            }
        });
    });
}

// Series execution  
function series(tasks, callback) {
    const results = [];
    let currentIndex = 0;
    
    function runNext() {
        if (currentIndex >= tasks.length) {
            return callback(null, results);
        }
        
        const currentTask = tasks[currentIndex];
        currentTask((err, result) => {
            if (err) {
                return callback(err);
            }
            
            results.push(result);
            currentIndex++;
            runNext();
        });
    }
    
    runNext();
}
```

**Q9: Memory leaks kaise avoid karein callbacks mein?**

**Answer:**

```javascript
// L Memory leak example
function createLeakyFunction() {
    const largeData = new Array(1000000).fill('data');
    
    return function(callback) {
        // largeData is captured in closure
        setTimeout(() => {
            callback(largeData[0]); // Only using first element
        }, 1000);
    };
}

//  Avoid memory leaks
function createEfficientFunction() {
    const largeData = new Array(1000000).fill('data');
    const firstElement = largeData[0]; // Extract needed data
    
    return function(callback) {
        setTimeout(() => {
            callback(firstElement); // Use extracted data
        }, 1000);
    };
}

//  Cleanup event listeners
function setupEventListeners() {
    const handler = (event) => {
        console.log('Event:', event.type);
    };
    
    document.addEventListener('click', handler);
    
    // Return cleanup function
    return () => {
        document.removeEventListener('click', handler);
    };
}

const cleanup = setupEventListeners();
// Later: cleanup(); to remove listener
```

**Q10: Custom event emitter implement karein.**

**Answer:**

```javascript
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(eventName, callback) {
        if (!this.events[eventName]) {
            this.events[eventName] = [];
        }
        this.events[eventName].push(callback);
        
        // Return unsubscribe function
        return () => {
            this.off(eventName, callback);
        };
    }
    
    emit(eventName, ...args) {
        if (this.events[eventName]) {
            this.events[eventName].forEach(callback => {
                try {
                    callback.apply(this, args);
                } catch (error) {
                    console.error('Event callback error:', error);
                }
            });
        }
    }
    
    off(eventName, callback) {
        if (this.events[eventName]) {
            this.events[eventName] = this.events[eventName].filter(
                cb => cb !== callback
            );
        }
    }
    
    once(eventName, callback) {
        const onceCallback = (...args) => {
            this.off(eventName, onceCallback);
            callback.apply(this, args);
        };
        
        this.on(eventName, onceCallback);
    }
}

// Usage
const emitter = new EventEmitter();

// Subscribe to event
const unsubscribe = emitter.on('data', (data) => {
    console.log('Received:', data);
});

// Emit event
emitter.emit('data', { message: 'Hello World' });

// One-time subscription
emitter.once('ready', () => {
    console.log('System is ready!');
});

// Unsubscribe
unsubscribe();
```

### Expert Level Questions

**Q11: Callback-based function ko Promise mein convert kaise karein?**

**Answer:**

```javascript
// Utility function to promisify callbacks
function promisify(callbackFunction) {
    return function(...args) {
        return new Promise((resolve, reject) => {
            callbackFunction(...args, (err, result) => {
                if (err) {
                    reject(err);
                } else {
                    resolve(result);
                }
            });
        });
    };
}

// Original callback function
function readFile(filename, callback) {
    setTimeout(() => {
        if (filename === 'error.txt') {
            callback(new Error('File not found'));
        } else {
            callback(null, `Content of ${filename}`);
        }
    }, 100);
}

// Convert to Promise
const readFilePromise = promisify(readFile);

// Usage
readFilePromise('test.txt')
    .then(content => console.log(content))
    .catch(err => console.error(err));

// Or with async/await
async function example() {
    try {
        const content = await readFilePromise('test.txt');
        console.log(content);
    } catch (err) {
        console.error(err);
    }
}
```

**Q12: Complex async flow control implement karein.**

**Answer:**

```javascript
// Advanced async flow control
class AsyncFlow {
    static waterfall(tasks, callback) {
        let currentIndex = 0;
        
        function runNext(...args) {
            if (currentIndex >= tasks.length) {
                return callback(null, ...args);
            }
            
            const currentTask = tasks[currentIndex];
            currentIndex++;
            
            const taskArgs = [...args, (err, ...results) => {
                if (err) {
                    return callback(err);
                }
                runNext(...results);
            }];
            
            currentTask.apply(null, taskArgs);
        }
        
        runNext();
    }
    
    static parallelLimit(tasks, limit, callback) {
        const results = [];
        let currentIndex = 0;
        let running = 0;
        let completed = 0;
        let hasError = false;
        
        function startNext() {
            while (running < limit && currentIndex < tasks.length && !hasError) {
                const taskIndex = currentIndex;
                const task = tasks[taskIndex];
                currentIndex++;
                running++;
                
                task((err, result) => {
                    running--;
                    completed++;
                    
                    if (hasError) return;
                    
                    if (err) {
                        hasError = true;
                        return callback(err);
                    }
                    
                    results[taskIndex] = result;
                    
                    if (completed === tasks.length) {
                        callback(null, results);
                    } else {
                        startNext();
                    }
                });
            }
        }
        
        if (tasks.length === 0) {
            return callback(null, []);
        }
        
        startNext();
    }
    
    static retry(task, options, callback) {
        if (typeof options === 'function') {
            callback = options;
            options = {};
        }
        
        const maxRetries = options.retries || 3;
        const delay = options.delay || 1000;
        let attempt = 0;
        
        function tryTask() {
            attempt++;
            
            task((err, result) => {
                if (err && attempt < maxRetries) {
                    console.log(`Attempt ${attempt} failed, retrying in ${delay}ms...`);
                    setTimeout(tryTask, delay);
                } else {
                    callback(err, result);
                }
            });
        }
        
        tryTask();
    }
}

// Usage examples
const tasks = [
    (callback) => {
        setTimeout(() => callback(null, 'First result'), 100);
    },
    (previousResult, callback) => {
        setTimeout(() => callback(null, previousResult + ' + Second'), 100);
    },
    (previousResult, callback) => {
        setTimeout(() => callback(null, previousResult + ' + Third'), 100);
    }
];

AsyncFlow.waterfall(tasks, (err, finalResult) => {
    console.log('Waterfall result:', finalResult);
    // Output: "First result + Second + Third"
});

// Retry pattern
const unreliableTask = (callback) => {
    const success = Math.random() > 0.7;
    setTimeout(() => {
        if (success) {
            callback(null, 'Success!');
        } else {
            callback(new Error('Task failed'));
        }
    }, 500);
};

AsyncFlow.retry(unreliableTask, { retries: 5, delay: 1000 }, (err, result) => {
    if (err) {
        console.log('Task failed after all retries');
    } else {
        console.log('Task succeeded:', result);
    }
});
```

---

## Modern Alternatives

### 1. Promises vs Callbacks

```javascript
// Callback style
function fetchUserData(userId, callback) {
    setTimeout(() => {
        if (userId === 'invalid') {
            callback(new Error('Invalid user ID'));
        } else {
            callback(null, { id: userId, name: 'Ahmad' });
        }
    }, 1000);
}

// Usage with callback
fetchUserData('123', (err, user) => {
    if (err) {
        console.error('Error:', err.message);
        return;
    }
    console.log('User:', user);
});

// Promise style
function fetchUserDataPromise(userId) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (userId === 'invalid') {
                reject(new Error('Invalid user ID'));
            } else {
                resolve({ id: userId, name: 'Ahmad' });
            }
        }, 1000);
    });
}

// Usage with Promise
fetchUserDataPromise('123')
    .then(user => {
        console.log('User:', user);
    })
    .catch(err => {
        console.error('Error:', err.message);
    });

// Async/await style
async function getUserData() {
    try {
        const user = await fetchUserDataPromise('123');
        console.log('User:', user);
    } catch (err) {
        console.error('Error:', err.message);
    }
}

getUserData();
```

### 2. Converting Callbacks to Promises

```javascript
// Universal promisify function
function promisify(fn) {
    return function(...args) {
        return new Promise((resolve, reject) => {
            fn(...args, (err, result) => {
                if (err) {
                    reject(err);
                } else {
                    resolve(result);
                }
            });
        });
    };
}

// Node.js style callback function
function readFileCallback(filename, encoding, callback) {
    setTimeout(() => {
        if (filename === 'nonexistent.txt') {
            callback(new Error('File not found'));
        } else {
            callback(null, `Content of ${filename} in ${encoding}`);
        }
    }, 500);
}

// Convert to Promise
const readFilePromise = promisify(readFileCallback);

// Usage
async function readMultipleFiles() {
    try {
        const [file1, file2, file3] = await Promise.all([
            readFilePromise('file1.txt', 'utf8'),
            readFilePromise('file2.txt', 'utf8'),
            readFilePromise('file3.txt', 'utf8')
        ]);
        
        console.log('All files read:', { file1, file2, file3 });
    } catch (err) {
        console.error('Error reading files:', err.message);
    }
}

readMultipleFiles();
```

---

## Summary - Khalas!

**JavaScript Callbacks ke Key Points:**

### =% **Essential Concepts**
1. **Definition**: Function jo dusre function mein parameter ke roop mein pass hota hai
2. **Types**: Synchronous aur Asynchronous callbacks
3. **Error Handling**: Error-first callback pattern (Node.js standard)
4. **Higher-Order Functions**: Functions jo callbacks use karte hain

### =� **Advanced Patterns**
1. **Callback Hell Solutions**: Named functions, Promises, async/await
2. **Control Flow**: Series, Parallel, Waterfall, Queue patterns
3. **Error Recovery**: Retry mechanisms, Circuit breakers
4. **Performance**: Debouncing, Throttling, Memoization

### P **Best Practices**
1. **Always handle errors first** in callbacks
2. **Use descriptive names** for callback parameters
3. **Avoid deep nesting** - use named functions
4. **Clean up resources** to prevent memory leaks
5. **Test callbacks thoroughly** with mock functions

### <� **Modern Alternatives**
1. **Promises** - Better error handling aur chaining
2. **Async/Await** - Synchronous-looking asynchronous code
3. **Observables** - Stream-based reactive programming

### =� **Real-World Applications**
- **Event Handling** - DOM events, custom events
- **API Calls** - HTTP requests with callbacks
- **File Operations** - Reading, writing, processing files
- **Timer Functions** - setTimeout, setInterval
- **Array Operations** - map, filter, reduce, forEach

### =' **Interview Preparation**
- Understand callback hell aur uske solutions
- Practice error handling patterns
- Learn control flow implementations
- Know performance optimization techniques
- Understand modern alternatives

**Callbacks JavaScript mein fundamental concept hai. Modern development mein Promises aur async/await prefer kiye jate hain, lekin callbacks ko samajhna zaroori hai kyunke:**
- Legacy code mein extensively use hoti hain
- Event-driven programming mein essential hain  
- Lower-level operations mein still relevant hain
- Interview questions mein frequently aati hain

**Practice karte rahiye aur real projects mein implement kariye!**

---

**Happy Coding with Callbacks! <�**