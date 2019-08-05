LiquidJS is compatible to the [express template engines](https://expressjs.com/en/resources/template-engines.html):

```javascript
// register liquid engine
app.engine('liquid', engine.express()); 
app.set('views', './views');            // specify the views directory
app.set('view engine', 'liquid');       // set liquid to default
```

[`views`][express-views] variable in express.js will also be respected
for partial (includes and layouts) look up.

[express-views]: http://expressjs.com/en/guide/using-template-engines.html
