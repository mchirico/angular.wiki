### Google Cloud Function

## index.js
```javascript

const uuid = require('uuid');
var cors = require('cors');
const heroes = [
      { id: 11, name: 'Mr. Nice' },
      { id: 12, name: 'Narco' },
      { id: 13, name: 'Bombasto' },
      { id: 14, name: 'Celeritas' },
      { id: 15, name: 'Magneta' },
      { id: 16, name: 'RubberMan' },
      { id: 17, name: 'Dynama' },
      { id: 18, name: 'Dr IQ' },
      { id: 19, name: 'Magma' },
      { id: 20, name: 'Tornado' }
];

// my function
var helloFn = function helloFn(req, res) {
    res.status(200)
        .send(heroes);
};


// Return a newly generated UUID in the HTTP response.
exports.getHeroes = (req, res) => {
    var corsFn = cors();
    corsFn(req, res, function() {
        helloFn(req, res);
    });

};



```

## package.json
```javascript
{
  "dependencies": {
    "cors": "^2.8.4",
    "uuid": "^3.2.1"
  }
}
```
## upload.sh
```bash
#!/bin/bash
gcloud beta functions deploy getHeros --trigger-http
```
