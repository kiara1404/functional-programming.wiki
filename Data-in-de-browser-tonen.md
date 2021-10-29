Ik heb een express server gemaakt en render de clean data met EJS.

```js
const express = require('express');
const app = express();
const port = 1996;

function server() {
  console.log('The server is running succesfully!');
}
// console.log(data[1]['Wat is je favoriete soort huisdier?']);

function index(req, res) {
  res.render('index', { data: huisdierData });
}
```

