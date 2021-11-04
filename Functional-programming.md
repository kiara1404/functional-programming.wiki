Om goed gebruik te kunnen maken van Funcional Programming is het handig om eerst te weten wat het precies is;

Functional Programming is een manier van programmeren waarbij functionaliteit voorop staat. Hieronder zal ik de `core principles` van FP toelichten:
### Pure and impure functions
Je spreekt van een `pure function` wanneer er geen onnodige code in een functie staat, zoals bijvoorbeeld een tussenstap waar een `console.log(value)` getoond wordt of het manipuleren van een variabel buiten de functie. Bij een pure function zullen die niet zijn. De voorbeelden hieronder zijn van https://www.sitepoint.com/what-is-functional-programming/

### Impure
```js
let number = 2;

function squareNumber() {
  number = number * number; // impure action: manipulating variable outside function
  console.log(number); // impure action: console log-ing values
  return number;
}

squareNumber();
```

### Pure
```js
function squareNumber(number) {
  return number * number;
}

squareNumber(2);
```

Je ziet dus door `pure functions` toe te passen, de code automatisch een stuk korter is.
### Immutability
### First-class functions
### Higher order functions


### Bronnen

https://github.com/cmda-tt/course-21-22/tree/main/fp/examples/functional-patterns