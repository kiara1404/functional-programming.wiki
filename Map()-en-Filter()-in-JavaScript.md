Omdat het alweer een tijd geleden was dat ik de map en filer functies gebruikt had in JavaScript, heb ik nog mijn technische onderzoek van mijn oude repo van vorig jaar bekeken, daarom heb ik al die informatie ook nog een keer hier neergezet.

Map() en filter() zijn ingebouwde higher order functions in JavaScript ES6.      
Ik heb de [video's van Fun Fun Functions](https://www.youtube.com/watch?v=BMUiFMZr7vk&t=184s) gekeken hierover en de code overgenomen zodat ik er zelf een beetje mee kon 'spelen', op deze manier snap ik precies wat elke regel code doet.      

### **Filter**
Op w3school wordt de filter methode uitgelegd als: 
> The filter() method creates an array filled with all array elements that pass a test (provided as a function).    

Dit houdt in dat de filter methode verwacht dat de callback functie een 'true' or 'false' waarde meegeeft om te bepalen of deze meegenomen moet worden in de nieuwe array.

```javascript
let isCat = function(animal){ 
    return animal.species === 'cat';
}; // functie checkt of er katten in de array zitten.

let cats = animals.filter(isCat); // wanneer er katten zijn, worden deze in een nieuwe array gestopt
console.log(cats) 
```


### **Map**
MDN definieert de map methode op deze manier:
> The map() method creates a new array populated with the results of calling a provided function on every element in the calling array.

Dit houdt in dat de map methode over elk item in de array gaat, daar de meegegeven functie uitvoert en deze in een nieuwe array zet.

```javascript
let names =  animals.map(function(animal) {
    return animal.name + ' is a very good' + animal.species
})
console.log(names)

```


### Bronnen
Array.prototype.map(). (2020, 8 oktober). Geraadpleegd op 26 oktober 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map    

Fun Fun Function. (2015a, 21 juni). Higher-order functions - Part 1 of Functional Programming in JavaScript [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=BMUiFMZr7vk&t=184s    

Fun Fun Function. (2015b, 28 juni). Map - Part 2 of Functional Programming in JavaScript [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=bCqtb-Z5YGQ&t=243s    

JavaScript Array map() Method. (z.d.). Geraadpleegd op 26 oktober 2020, van https://www.w3schools.com/jsref/jsref_map.asp