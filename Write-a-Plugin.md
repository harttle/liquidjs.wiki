A number of tags and filters can be encapsulated into a **plugin**, which will be typically installed via npm.
This article provides information about how to create and use a plugin

## A Simple Plugin

We'll make a plugin to upper case every letter of the input,
save the following snippet to `upup.js`:

```javascript
/**
 * Inside the plugin function, `this` refers to the Liquid instance.
 *
 * @param Liquid: provides facilities to implement tags and filters.
 */
module.exports = function (Liquid) {
    this.registerFilter('upup', x => x.toUpperCase());
}
```

## Introduce a Plugin

Simply pass the plugin function into the `.plugin()` method:

```javascript
const engine = new Liquid()

engine.plugin(require('./upup.js'));
engine
    .parseAndRender('{{ "foo" | upup }}')
    .then(console.log)  // outputs "FOO"
```

## Plugin List

See <https://github.com/harttle/liquidjs>.
