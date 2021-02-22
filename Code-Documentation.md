### Overview of Standards
- indentation: 4 spaces
- line width: 100 max
- syntax: camel case (e.g. `functionName` not `function_name`)
- variables:
  - `let` is preferred over `var`
  - use `const` for global variables (generally for hard-coded values) and capitalize (e.g. `const SEC_PER_MIN = 60`)
  - can use single character variables, `i, k, j` in loops only
 
### Code Standards
*Note the spacing between characters and placement of curly braces*. <br/>
**Loops:**
```javascript
for (int i = 0; i < len; i++) {
    // do something
}
```

**Functions:**
```javascript
const helloWorld = () => {
    // do something
}
```

**Conditionals:**
```javascript
if (var == 0) {
    // do something
} else {
   // do other thing
}
```

### Code Commenting
```javascript
/**
 * Add two numbers together
 * @param  {Number} num1 The first number
 * @param  {Number} num2 The second number
 * @return {Number}      The total of the two numbers
 */
var addTwoNumbers = function (num1, num2) {
	return num1 + num2;
};
```