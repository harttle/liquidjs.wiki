Welcome to the liquidjs wiki! Liquidjs is a shopify compatible Liquid template engine in pure JavaScript. The purpose of this repo is to provide a standard Liquid implementation for the JavaScript community.

## Get Started

Install via npm:

```bash
npm install --save liquidjs
```

```javascript
var { Liquid } = require('liquidjs');
var engine = new Liquid();

engine
    .parseAndRender('{{name | capitalize}}', {name: 'alice'})
    .then(console.log);     // outputs 'Alice'
```

Or include the UMD build, a live demo is available on jsfiddle: <https://jsfiddle.net/x43eb0z6/>. You may need a [Promise polyfill][pp] for Node.js &lt; 4 and ES5 browsers like [IE and Android UC][caniuse-promises].

```html
<script src="//unpkg.com/liquidjs/dist/liquid.min.js"></script>     <!--for production-->
<script src="//unpkg.com/liquidjs/dist/liquid.js"></script>         <!--for development-->
```

Also available from CLI:

```bash
echo '{{"hello" | capitalize}}' | npx liquidjs
```

If you pass a path to a JSON file or a JSON string as the first argument, it will be used as the context for your template.

```bash
echo 'Hello, {{ name }}.' | npx liquidjs '{"name": "Snake"}'
```

## More Demos

There's [a live demo][jsfiddle] on JSFiddle, and a list of demo projects in [the demo/ directory][demo-dir]

* [JSFiddle][jsfiddle]
* [Demo for Node.js](/harttle/liquidjs/blob/master/demo/nodejs/)
* [Demo in TypeScript](/harttle/liquidjs/blob/master/demo/typescript/)
* [Demo for Browser Usage](/harttle/liquidjs/blob/master/demo/browser/)
* [Demo for Express.js Usage](/harttle/liquidjs/blob/master/demo/express/)
* [Demo for ReactJS Usage](/harttle/liquidjs/blob/master/demo/reactjs/)

## Documentation

The tutorial contains a list of articles for advanced use cases, performance optimization and extending liquidjs.

* [Render a Template File](/harttle/liquidjs/wiki/Render-a-File)
* [Caching](/harttle/liquidjs/wiki/Caching)
* [Use with Express.js](/harttle/liquidjs/wiki/Use-with-Expressjs)
* [Partials and Layouts](/harttle/liquidjs/wiki/Partials-and-Layouts)
* [Whitespace Control](/harttle/liquidjs/wiki/Whitespace-Control)
* [Register Filters/Tags](/harttle/liquidjs/wiki/Register-Filters-Tags)
* [Plugins](/harttle/liquidjs/wiki/Plugins)

The [API Reference](https://harttle.github.io/liquidjs/classes/_liquid_.liquid.html) provides detailed descriptions for classes, methods and properties.

* [Options](https://harttle.github.io/liquidjs/interfaces/_liquid_options_.liquidoptions.html)
* [Builtin Filters](/harttle/liquidjs/wiki/Builtin-Filters)
* [Builtin Tags](/harttle/liquidjs/wiki/Builtin-Tags)
* [Operators](/harttle/liquidjs/wiki/Operators)
* [Truthy and Falsy](/harttle/liquidjs/wiki/Truthy-and-Falsy)

[jsfiddle]: https://jsfiddle.net/x43eb0z6/
[demo-dir]: https://github.com/harttle/liquidjs/tree/master/demo
[pp]: https://github.com/taylorhakes/promise-polyfill
[caniuse-promises]: http://caniuse.com/#feat=promises