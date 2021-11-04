Ik had een hele kolom an de survey data opgeschoond. Daarna was de bedoeling om ervoor te zorgen dat mijn code volgens de principes van Functional Programming geschreven werd, want niet al mijn functies waren bijvoorbeeld pure functions.

### Wat heb ik veranderd?

```js
const data = require('./data.json');

// functie aangemaakt die een promise geeft. Dit zorgt ervoor dat ik zometeen kan chainen
function parseData() {
    return new Promise((resolve, reject) => {
        let dataSet = data;
        resolve(dataSet);
    })
}
```
#### Functies ombouwen
Hieronder laat ik een paar voorbeelden zien hoe ik de functies veranderd heb;

Before
```js
function deleteUpperCase(string) {
    let newString = string.toLowerCase();
    return newString;
}

// -- begin for loop --
for (let i = 0; i < data.length; i++) {
    data[i].huisdier = deleteUpperCase(data[i].huisdier);
}
```

After
```js
// alles naar lowercase
function deleteUpperCase(string) {
    if (typeof string === 'string') {
        return string.toLowerCase();
    } else {
        return string
        }
}
```


```js
//Deze functie had ik zelf geschreven maar is niet te gebruiken zo om te kunnen chainen.
let huisdierData = [];

function cleanHuisdier() {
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
}

// met behulp van Robert en Nathan heb ik deze functie kunnen veranderen naar:

function cleanHuisdier(data) {
    data.forEach(obj => {
        if (obj['Wat is je favoriete soort huisdier?'].includes('Dachshund')) {
            obj['Wat is je favoriete soort huisdier?'] = 'Hond'

        } else if (obj['Wat is je favoriete soort huisdier?'].includes('Capricornis sumatraensis')) {
            obj['Wat is je favoriete soort huisdier?'] = 'Geit'

        } else if (obj['Wat is je favoriete soort huisdier?'].includes('of')) {
            obj['Wat is je favoriete soort huisdier?'] = 'Hamster';
        }


    })

    return data
}
```

### Chainen
Met het voorbeeld dat op github staat, heb ik het onderstaande kunnen doen. Ik liep eerst tegen een probleem aan want ik was in mijn `if statements` van mijn functies vergeten een `else return string` toe te voegen. Dit zorgde ervoor dat ik een 'undefined' terug kreeg bij de integer antwoorden.
```js

parseData()
    .then(data => {

        return data.map(obj => {
            Object.keys(obj).forEach(key => {
                obj[key] = deleteUpperCase(obj[key])
                obj[key] = ifEmptyToZero(obj[key])
                obj[key] = capitalizeFirstLetter(obj[key])
            })
            return obj;
        })

    })
    .then(data => {
        return cleanHuisdier(data);

    })
    .then(cleanData => {
        console.log(cleanData)
    }).catch(err => {
        console.log(err);
    })
```

### Bronnen
C. (z.d.-c). course-21-22/index.js at main · cmda-tt/course-21-22. GitHub. Geraadpleegd op 4 november 2021, van https://github.com/cmda-tt/course-21-22/blob/main/fp/examples/chaining-cleaning/index.js