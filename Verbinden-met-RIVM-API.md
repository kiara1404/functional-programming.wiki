```js
// fetch zit niet in node dus je moet installeren
const fetch = require('cross-fetch')
const endpoint = 'https://dataderden.cbs.nl/ODataApi/OData/50080NED'

async function getData(url) {
  const response = await fetch(url)
  const data = await response.json()
  return data;
}
// ik had zelf alleen 'console.log(getData(endpoint) gedaan en kreeg toen <pending> in mijn terminal. Toen heeft Nathan mij geholpen met deze funtie:
console.log(getData(endpoint).then(response => {
  return console.log(response)
}))

```

Nu kreeg ik het volgende in mijn terminal. Ik snapte hier helemaal niks van dus ik probeerde alle linkjes uit. Toen in de link met `untypedDataSet` probeerde, leek het al een wat duidelijkere dataset. Het vervolg hiervan kan je [hier](https://github.com/kiara1404/functional-programming/wiki/Dataset-verkennen) lezen.

```json
{
  'odata.metadata': 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/$metadata',
  value: [
    {
      name: 'TableInfos',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/TableInfos'
    },
    {
      name: 'UntypedDataSet',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/UntypedDataSet'
    },
    {
      name: 'TypedDataSet',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/TypedDataSet'
    },
    {
      name: 'DataProperties',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/DataProperties'
    },
    {
      name: 'CategoryGroups',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/CategoryGroups'
    },
    {
      name: 'Persoonskenmerken',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/Persoonskenmerken'
    },
    {
      name: 'Perioden',
      url: 'https://dataderden.cbs.nl/ODataApi/OData/50080NED/Perioden'
    }
  ]
}
```