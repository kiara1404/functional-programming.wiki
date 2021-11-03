Een promise is letterlijk een belofte in javascript. Je definieert wat je belooft en wat er gebeurd wanneer dit uitgevoerd wordt. 
Het voordeel hiervan is dat wanneer je iets uitvoert wat lang(er) kan duren, de rest van de code gewoon verder uitgevoert kan worden in plaats van dat het op die handeling zou moeten wachten.

```javascript 
let p = new Promise((resolve, reject) => { //definieer de promise
    let a = 1 + 1;
    if(a == 2) {
        resolve('Succes!'); // wanneer de promise klopt
    }
    else {
        reject('Failed'); // wanneer de promise niet klopt
    }
})

p.then((message) => {
    console.log('This is in the then ' + message) // then is gekoppeld aan resolve
});
p.catch((message) => {
    console.log('This is in the catch ' + message) // catch is gekoppeld aan reject
})
```
### Bron    
JavaScript Promises In 10 Minutes. (2019, 17 januari). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=DHvZLI7Db8E
