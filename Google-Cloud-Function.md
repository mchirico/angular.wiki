### Google Cloud Function

## index.js
```javascript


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
var heroFn = function helloFn(req, res) {
    res.status(200)
        .send(heroes);
};


exports.getHeroes = (req, res) => {
    var corsFn = cors();
    corsFn(req, res, function() {
        heroFn(req, res);
    });

};


```

## package.json
```javascript
{
  "dependencies": {
    "cors": "^2.8.4"
  }
}
```
## upload.sh
```bash
#!/bin/bash
gcloud beta functions deploy getHeroes --trigger-http

```

### Work With Live Example
[See this stackblitz](https://stackblitz.com/edit/angular-hero-mchirico)
