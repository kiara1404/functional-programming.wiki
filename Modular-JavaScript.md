### chainen.js

```js
// Je moet een `require` doen om je module te linken
const utilities = require('./modules/util.js')

//vervolgens kan je met onderstaande notatie de functies aanroepen die in je util.js staan
utilities.deleteUpperCase(obj[key])

```

### util.js
Ik heb mijn functies in dit bestand gezet. Het enige wat ik daarna nog moest doen was ervoor zorgen dat ik de functies kon aanspreken in mijn chainen.js. Dit heb ik met `exports` gedaan
```js
exports.deleteUpperCase = deleteUpperCase
exports.ifEmptyToZero = ifEmptyToZero
exports.capitalizeFirstLetter = capitalizeFirstLetter
exports.cleanHuisdier = cleanHuisdier

```