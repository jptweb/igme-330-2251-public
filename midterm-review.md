# IGME 330 Midterm Review Guide

## JavaScript Fundamentals

### Variables and Data Types

**Primitive vs Reference Types**
- Primitives (strings, numbers, booleans) are immutable and copied by value
- Reference types (objects, arrays) are copied by reference
- When you assign a reference type to another variable, both point to the same object

**Falsy Values in JavaScript**
Remember the complete list:
- `false`
- `0` and `-0`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

Note: `"false"` (string) and `[]` (empty array) are **truthy**!

**Type Coercion**
- `==` performs type coercion: `"1" == 1` is `true`
- `===` checks type AND value: `"1" === 1` is `false`
- `null === undefined` is `false`, but `null == undefined` is `true`

### Functions

**Function Declarations vs Expressions**
```javascript
// Function Declaration
function doubleIt(num) {
  return num * 2;
}

// Arrow Function (Expression)
const doubleIt = (num) => num * 2;
```

**Pure Functions**
- Same input always produces same output
- No side effects (doesn't modify external state)
- Doesn't depend on external state

**Default Parameters**
```javascript
function greet(name = "Guest") {
  return `Hello, ${name}`;
}
```

**Arrow Function Syntax**
```javascript
// Implied return (no curly braces)
const add = (a, b) => a + b;

// Explicit return (with curly braces)
const add = (a, b) => {
  return a + b;
};
```

**Understanding `undefined` Returns**
- If a function doesn't have a return statement, it returns `undefined`
- If you call a function with missing parameters, those parameters are `undefined`
- `undefined * 2` results in `NaN` (Not a Number)

**Variable Scope**
- Variables declared inside a function are local to that function
- Accessing them outside will cause a ReferenceError

## Objects and Arrays

### Object Manipulation

**Creating and Accessing Objects**
```javascript
const wizard = {
  name: "Gandalf",
  power: "Magic",
  "full name": "Gandalf the Grey"
};

// Dot notation
wizard.name // "Gandalf"

// Bracket notation (required for multi-word properties)
wizard["full name"] // "Gandalf the Grey"
wizard["power"] // "Magic"
```

**Object.seal() vs Object.freeze()**
- `Object.seal()`: Prevents adding/removing properties, but allows modifying existing ones
- `Object.freeze()`: Makes object completely immutable (no changes at all)

### Array Methods

**Common Array Operations**
```javascript
const arr = ["red", "green", "blue"];

arr.push("magenta"); // Adds to end
arr[3]; // Access by index (0-based)

// Arrays are reference types
const b = arr;
b.push("yellow"); // Modifies both arr and b
```

**Array Destructuring**
```javascript
const scores = [100, 200, 300];
const [score1, score2] = scores;
// score1 = 100, score2 = 200
```

**Const with Arrays**
- `const` prevents reassignment of the variable
- It does NOT prevent modification of array contents
```javascript
const a = ["red"];
a.push("blue"); // ✓ Works
a = ["yellow"]; // ✗ Error! Can't reassign
```

## ES6 Classes

**Class Basics**
```javascript
class Wizard {
  constructor(name, power) {
    this.name = name;
    this.power = power;
  }
  
  cast() {
    console.log(`${this.name} casts ${this.power}!`);
  }
}

const gandalf = new Wizard("Gandalf", "Magic");
```

**Inheritance**
```javascript
class DarkWizard extends Wizard {
  constructor(name, power, evilLevel) {
    super(name, power); // Call parent constructor
    this.evilLevel = evilLevel;
  }
}
```

**Key Concepts**
- Classes are templates for creating objects
- Use `new` keyword to instantiate
- `extends` creates a subclass
- `super()` calls the parent constructor

## ES6 Modules

**Module Characteristics**
- Automatically use strict mode
- Variables are scoped to the module (not global)
- Don't need to wait for `window.onload`
- Support `import` and `export`

**Example**
```javascript
// utils.js
export function doubleIt(num) {
  return num * 2;
}

// main.js
import { doubleIt } from './utils.js';
```

## Event Handling

**Event Handler Assignment**
```javascript
// Correct - assigns the function reference
button.onclick = init;
button.addEventListener("click", init);

// WRONG - calls the function immediately and assigns return value
button.onclick = init(); // assigns undefined if no return!
```

**Key Points**
- Pass function reference (no parentheses)
- Using `()` calls the function immediately
- Event handlers receive an event object as parameter
- Can use both `.onclick` property and `.addEventListener()`

## Canvas API

### Drawing Basics

**Drawing Context**
```javascript
const canvas = document.querySelector('canvas');
const ctx = canvas.getContext('2d');
```

**Drawing Shapes**
```javascript
// Rectangle (convenience method)
ctx.fillStyle = 'green';
ctx.fillRect(200, 50, 100, 100);

// Rectangle (path method)
ctx.fillStyle = 'green';
ctx.beginPath();
ctx.rect(200, 50, 100, 100);
ctx.fill();

// Circle (arc)
ctx.beginPath();
ctx.arc(100, 100, 50, 0, Math.PI * 2); // Full circle
ctx.stroke();
```

**Important Notes**
- Angles in Canvas use radians, not degrees
- Full circle = `Math.PI * 2` (or `2 * Math.PI`)
- `ctx.fillRect()` is a convenience method that doesn't need `beginPath()`
- When using paths, don't need `closePath()` before `fill()` or `stroke()`

### Transformations

**Transformation Methods**
```javascript
ctx.translate(x, y);  // Move origin
ctx.rotate(angle);    // Rotate (radians)
ctx.scale(x, y);      // Scale
```

**State Stack (save/restore)**
```javascript
ctx.save();           // Save current state
ctx.translate(50, 50);
ctx.rotate(Math.PI / 4);
// ... draw something ...
ctx.restore();        // Restore to saved state
```

**Key Concepts**
- Transformations affect the coordinate system, not existing drawings
- `save()` pushes current state onto a stack
- `restore()` pops state from the stack
- Useful for temporary transformations without affecting future drawings
- `ctx.restore()` does NOT reset to initial state, only to last `save()`

## Web Audio API

**Audio Node Types**
- **AnalyserNode**: Returns frequency data arrays for visualization
- **BiquadFilterNode**: Adds bass/treble effects
- **GainNode**: Controls volume
- **DelayNode**: Adds delay effect
- **DestinationNode**: Final output (speakers)
- **SourceNode**: Audio input

**Basic Audio Graph**
```javascript
source → [effect nodes] → destination
```

## JSON

**What is JSON?**
- JavaScript Object Notation
- Lightweight data interchange format
- Human-readable text format
- Used for storing and exchanging structured data

**JSON vs JavaScript Objects**
- JSON keys must be strings (in quotes)
- JSON doesn't support functions
- Use `JSON.parse()` to convert JSON string to object
- Use `JSON.stringify()` to convert object to JSON string

## CSS Media Queries

**Responsive Design**
```css
@media screen and (min-width: 600px) {
  body { background-color: lightblue; }
}

@media screen and (min-width: 900px) {
  body { background-color: lightgreen; }
}
```

**How Media Queries Work**
- Applied dynamically as window resizes
- `min-width: 600px` means "600px or wider"
- Later rules override earlier ones when both conditions are true
- No page refresh needed

## Study Tips

1. **Practice writing code by hand** - You may need to write code without an IDE
2. **Understand the "why"** - Don't just memorize, understand the concepts
3. **Test edge cases** - What happens with `undefined`, `null`, empty arrays?
4. **Know the difference** - `==` vs `===`, `const` vs `let`, seal vs freeze
5. **Canvas coordinates** - Remember that (0,0) is top-left, angles are in radians
6. **Reference vs Value** - Strings vs Arrays/Objects behave differently
7. **Function references** - `myFunc` vs `myFunc()` - know when to use each

## Common Pitfalls

- ❌ Using `=` in conditionals instead of `==` or `===`
- ❌ Forgetting that arrays are 0-indexed
- ❌ Calling functions with `()` when assigning to event handlers
- ❌ Thinking `const` makes arrays immutable
- ❌ Using degrees instead of radians for Canvas rotation/arcs
- ❌ Forgetting that transformations don't affect already-drawn content
- ❌ Assuming empty array `[]` or string `"false"` are falsy

## Practice Problems

Try writing these from scratch:

1. An arrow function that takes an array and returns a new array with all values doubled
2. A class hierarchy: Vehicle → Car → ElectricCar
3. Draw a smiley face on canvas using arcs and paths
4. Create an object, seal it, and test what you can/cannot modify
5. Write code that uses array destructuring to swap two variables
