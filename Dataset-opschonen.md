Ik heb eerst naar de dataset gekeken en hieronder op een rijtje gezet wat er allemaal veranderd moet worden om clean data te krijgen.

### Wat moet er allemaal opgeschoond worden?
* vragen inkorten, van hele zinnen naar camelcase woorden.
* Meerdere antwoorden waar maar één gevraagd wordt --> dit moet naar een enkel antwoord
`"hond of hamster"`
* Spelling overal hetzelfde wanneer hetzelfde antwoord gegeven wordt `Front-ender`, `Front-end Developer` of `Frontend Developer`
* overal hoofd- of kleine letters
* waar cijfers gevraagd worden allemaal nummerieke waardes van maken `2e verdieping`, `2e` of `2` moet naar hetzelfde format
* favoriete datum in tekst moet allemaal naar hetzelfde format. Sommigen hebben niet de juiste format gebruikt `Kerst` wordt `vijventwintig december tweeduizend eenentwintig`
* Nutteloze vraag eruit filteren: `Kaas is ook een zoogdier?`
* lege plek vervangen > n.v.t.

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