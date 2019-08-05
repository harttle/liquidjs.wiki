Render a template string with a context:

```javascript
var Liquid = require('liquidjs');
var engine = new Liquid();

engine
    .parseAndRender('{{name | capitalize}}', {name: 'alice'})
    .then(console.log);     // outputs 'Alice'
```

Parsed template can be cached:

```javascript
// cache the parsed tpl
var tpl = engine.parse('{{name | capitalize}}');

engine
    // render the cached tpl with a scope
    .render(tpl, {name: 'alice'})
    .then(console.log);     // outputs 'Alice'
```

