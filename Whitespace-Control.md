Like Shopify/liquid, liquidjs provides whitespace control via `-` markups and engine options.

## via Markups

By default, all tags and output markups lines will generate a CR,
and whitespace if there's an indentation. 
For example:

```liquid
{%  author = "harttle" %}
{{ author }}
```

Outputs:

```

harttle
```

You can include hyphens in your tag syntax (`{{-`, `-}}`, `{%-`, `-%}`) to
strip whitespace from left or right. For example:

```liquid
{% assign author = "harttle" -%}
{{ author }}
```

Outputs:

```
harttle
```

> In this case, the `-%}` strips the whitespace from the right side of the `assign` tag.

## via Options

To enable whitespace control without spreading changes, use these options:

* `trim_tag_left`
* `trim_tag_right`
* `trim_value_right`
* `trim_value_right`

[liquidjs][liquidjs] will **NOT** trim any whitespace by default, i.e. above options all default to `false`.
For details of these options, see the [README](https://github.com/harttle/liquidjs).

## Greedy Mode

In greedy mode (enabled by the [greedy option][liquidjs]),
all consecutive whitespace chars (including `\n`) will be trimmed.

Greedy mode is enabled by default to be compliant with [shopify/liquid][shopify/liquid].
And here is the [test](https://github.com/harttle/liquidjs/blob/master/test/whitespace-control.js)

[shopify/liquid]: https://github.com/Shopify/liquid
[liquidjs]: https://github.com/harttle/liquidjs