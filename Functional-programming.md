Om goed gebruik te kunnen maken van Funcional Programming is het handig om eerst te weten wat het precies is;

Functional Programming is een manier van programmeren waarbij functionaliteit voorop staat. Hieronder zal ik de `core principles` van FP toelichten:
### Pure and impure functions
Je spreekt van een `pure function` wanneer er geen onnodige code in een functie staat, zoals bijvoorbeeld een tussenstap waar een `console.log(value)` getoond wordt of het manipuleren van een variabel buiten de functie. Bij een pure function zullen die niet zijn. De voorbeelden hieronder zijn van https://www.sitepoint.com/what-is-functional-programming/

#### Impure
```js
let number = 2;

function squareNumber() {
  number = number * number; // impure action: manipulating variable outside function
  console.log(number); // impure action: console log-ing values
  return number;
}

squareNumber();
```

#### Pure
```js
function squareNumber(number) {
  return number * number;
}

squareNumber(2);
```

Je ziet dus door `pure functions` toe te passen, de code automatisch een stuk korter is. Pure functions maken meestal ook geen gebruik van variabelen buiten hun eigen scope. Global scope variabelen en het aanpassen ervan zorgt ervoor dat je code onvoorspelbaar maakt.

### Immutability
Immutability betekent letterlijk onveranderlijk. Dit komt aan bod wanneer je met data structuren werkt. Het houdt in dat je jouw data niet direct moet aanpassen. Wanneer je bepaalde methodes zoals splice() of pop() gebruikt, wordt de array direct aangepast. Wanneer je volgens FP werkt, is het de standaard om eerst een nieuwe array aan te maken en dan die methodes toe te passen.

#### Directe aanpassing
```js
const myArr = [1, 2, 3];
myArr.pop();
// [1, 2]
```

#### Kopieren van array en dan aanpassen
```js
let myArr = [1, 2, 3];
let myNewArr = myArr.slice(0, 2);
// [1, 2]
console.log(myArr);
```

### First-class functions
First class functions houdt in dat je de functies kan gebruiken zoals elk andere waarde. Je kan functies opslaan in variabelen of gebruiken als een argument in een andere functie:

```js
function sayHello() {
   return "Hello, ";
}
function greeting(helloMessage, name) {
  console.log(helloMessage() + name);
}
// Pass `sayHello` as an argument to `greeting` function
greeting(sayHello, "JavaScript!");
// Hello, JavaScript!
```
### Higher order functions
Higher order functions doen een van de twee dingen; ze nemen een andere functie als een parameter of ze returnen een functie. Er zijn veel ingebouwde higer order functies in JavaScript zoals map() en filter(). Meer informatie hierover kan je [hier](https://github.com/kiara1404/functional-programming/wiki/Map()-en-Filter()-in-JavaScript) lezen. 


### Bronnen

C. (z.d.-a). course-21-22/fp/examples/functional-patterns at main · cmda-tt/course-21-22. GitHub. Geraadpleegd op 4 november 2021, van https://github.com/cmda-tt/course-21-22/tree/main/fp/examples/functional-patterns     
     
C. (z.d.-b). course-21-22/fp/examples/functional-patterns at main · cmda-tt/course-21-22. GitHub. Geraadpleegd op 4 november 2021, van https://github.com/cmda-tt/course-21-22/tree/main/fp/examples/functional-patterns     
     
First-class Function - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 8 oktober). MDN Web Docs. Geraadpleegd op 4 november 2021, van https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function     