### Oefenen met cleanen
```js
const data = require('./data.json');
const removeWhitespace = require('remove-whitespace');

console.log(data[1]['Wat is je favoriete soort huisdier?']); 

let alleData = data;
```


#### Veranderen van de zinnen naar woorden
Ik wilde als een van de eerste stappen graag de vragen transformeren naar duidelijke namen. Ik wist niet dat dit een hele grote uitdaging zou zijn. Ik heb eerst zelf lopen proberen maar liep toch al snel tegen wat problemen aan. Zoals je bijvoorbeeld hieronder kan zien, ben ik begonnen om de antwoorden uit huisdieren kolom naar allemaal kleine letters te veranderen. Vervolgens had ik een NPM pakketje gedownload die de spaties weghaald tussen zinnen. Vanuit daar wilde ik dan met .replace() de kolomnaam veranderen. 

```js
let onderwerpNaam = 'Wat is je favoriete soort huisdier?';

let toLowerCase = data.map(answers => answers[onderwerpNaam].toLowerCase());
// console.log(toLowerCase);

let lowerCaseData = removeWhitespace(onderwerpNaam);
// console.log(lowerCaseData);
let huisDierenData = lowerCaseData.replace(lowerCaseData, 'favoHuisdier');
// console.log(huisDierenData)```

```
Het probleem hiermee was is dat ik uiteindelijk wel 'favoHuisdier' terug kreeg in de console maar het was niet aangepast in de dataset. Ik had hier een kort stappenplan geschreven:
* loopen over de data
* de vraag eruit halen
* de vraag vervangen met camelcase naam
* de dataset moet terug komen met vervangende naam

Ik dacht dat ik moest beginnen met een for loop maar dit lukte niet. Daarom vroeg ik Robert om hulp. Hij kwam in ons supportgroepje om een heel stuk code te schrijven met een switch.

```js
// Loop over alle data en pak ieder individueel object.
alleData.forEach(singleData => {
  console.log('NIEUW OBJECT');

// Definieer de nieuwe key, maar geef er nog geen variable aan
  let new_key;

// Voor iedere key in het object, loop als een array
  Object.keys(singleData).forEach(singleQuestion => {
// singleQuestion is een array met alle object "keys"

// Afhankelijk van de key (singleQuestion, doe iets per verschillende vraag)
    switch (singleQuestion) {
      case 'Wat is je oogkleur?':
        new_key = 'oogkleur';
        break;
      case 'Wat is je favoriete soort huisdier?':
        new_key = 'huisdier';
        break;
      case 'Wat is je favoriete windrichting?':
        new_key = 'windrichting';
        break;
      case 'Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?':
        new_key = 'zinInTechTrack';
        break;
      case 'Kies zelf of je deze vraag beantwoord.':
        new_key = 'kiesAntwoord';
        break;
      case 'Wat is je favoriete datum?':
        new_key = 'datum';
        break;
      case 'Wat is je favoriete datum, maar nu in tekst!':
        new_key = 'datumTekst';
        break;
      case 'Wat is je favoriete zuivelproduct?':
        new_key = 'zuivelproduct';
        break;
      case 'Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)':
        new_key = 'kleurKledingstukken';
        break;
      case 'Op welke verdieping van het TTH studeer je het liefst?':
        new_key = 'verdieping';
        break;
      case 'Wat wil je worden als je groot bent?':
        new_key = 'laterGroot';
        break;
      case 'Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.':
        new_key = 'laterGroot8';
        break;
      case 'Kaas is ook een zoogdier?':
        new_key = 'kaasZoogdier';
        break;
      case 'Als je later een auto zou kopen, van welk merk zou deze dan zijn?':
        new_key = 'automerk';
        break;
      default:
        // Als ie niet bestaat, maak 'm dan undefined
        new_key = undefined;
        break;
    }
    if (new_key) {
      Object.defineProperty(
        singleData,
        new_key,
        Object.getOwnPropertyDescriptor(singleData, singleQuestion)
      );
      delete singleData[singleQuestion];
    }
  });
   console.log(singleData);
});
```

#### Hoofdletters verwijderen
```js
// proberen .toLowerCase in functie te zetten maar deze werkt maar voor 1 value en niet voor allen in de kolom

function deleteUpperCase(string) {
  let newString = string.toLowerCase();
  return newString;
}

let result1 = deleteUpperCase(data[0]['huisdier']);
//console.log(result1);
```

Ik probeerde deze onderstaande code in een functie maar ik wist niet precies hoe. 
```js
let toLowerCase = data.map(answers => answers[onderwerpNaam].toLowerCase());
// console.log(toLowerCase);
```

Ik had aan Robert gevraagd hoe ik dit het beste zou aanpakken en hij zei dat wanneer je onderstaand code gebruikt, je het beste een for loop kan gebruiken.
```js
// proberen .toLowerCase in functie te zetten maar deze werkt maar voor 1 value en niet voor allen in de kolom

function deleteUpperCase(string) {
  let newString = string.toLowerCase();
  return newString;
}

let result1 = deleteUpperCase(data[0]['huisdier']);
//console.log(result1);
// -- begin for loop --
for (let i = 0; i < data.length; i++) {
  data[i].huisdier = deleteUpperCase(data[i].huisdier);
}

console.log('VANAF HIER');
console.log(data);
```




#### Data in één kolom vervangen
```js
function cleanHuisdier() {
  let huisdierData = [];
  toLowerCase.forEach(newData => {
    if (newData.includes('dachshund')) {
      newData = 'hond';
      huisdierData.push(newData);
    }
    if (newData.startsWith('capricornis sumatraensis')) {
      newData = 'geit';
      huisdierData.push(newData);
    }
    if (newData.includes('hamster')) {
      newData = 'hamster';
      huisdierData.push(newData);
    } else {
      huisdierData.push(newData);
    }
  });

  console.log(huisdierData);
  console.log(huisdierData.length);
}
cleanHuisdier();
```
Enige probleem is dat de lengte van de array voordat ik de functie 'cleanHuisdier()' uitvoer op 34 komt en erna op 36. Er zit ook twee keer 'geit' in nu terwijl die echt maar één keer moet voorkomen... Ik heb aan Robert gevraagd waarom dit gebeurde en het was al snel duidelijk. Doordat ik meerdere `if statements` gebruikte in plaats van `else if`. Dus de statements kon aan meerdere voldoen en werd daardoor meerdere keren in de nieuwe array gepusht.

```js
function cleanHuisdier() {
  let huisdierData = [];
  toLowerCase.forEach(newData => {
    if (newData.includes('dachshund')) {
      newData = 'hond';
      huisdierData.push(newData);
    } else if (newData.includes('capricornis sumatraensis')) {
      newData = 'geit';
      huisdierData.push(newData);
    } else if (newData.includes('of')) {
      newData = 'hamster';
      huisdierData.push(newData);
    } else {
      huisdierData.push(newData);
    }
    
  });

  console.log(huisdierData);
  console.log(huisdierData.length);
}
cleanHuisdier();
```
Ik wil nu dat elke eerste letter van de antwoorden een hoofdletter wordt. Ik ben begonnen met het uitproberen hoe dit voor één antwoord zou werken.
```js
console.log(huisdierData[0].charAt(0).toUpperCase() + huisdierData[0].substring(1))
```

Op basis van de for loop waarbij Robert eerder gehopen had, heb ik nu een functie geschreven waarvan de antwoorden van de kolom huisdier, allemaal met een hoofdletter starten.

```js
function capitalizeFirstLetter(string) {

  let newString = string.charAt(0).toUpperCase() + string.substring(1);
  return newString;
}

for (let i = 0; i < data.length; i++) {
  huisdierData[i] = capitalizeFirstLetter(huisdierData[i])
  
}

console.log(huisdierData)
```