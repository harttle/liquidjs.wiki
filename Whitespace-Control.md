Like other variants of Liquid, liquidjs supports whitespace control markups.
In addition, you can change the default behaviors during construction.

## via Markups

By default, all tags and output markups lines will generate a CR,
and whitespace if there's an indentation. 
For example:

```liquid
{% assign author = "harttle" %}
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

[liquidjs][liquidjs] will **NOT** trim any whitespace by default.
By specifying `options.trim_left` or `options.trim_right`, 
you can change this default behavior. 

Note that the `trim_right` and `trim_left` only change the behavior of `{{ }}` and `{% %}`,
which means `{{-` (or `{%-`) will always trim whitespace from the left, 
and `-}}` (or `-%}`) will always trim whitespace from the right regardless of the `trim_left` and `trim_right` options.

For details of these options, see: <https://github.com/harttle/liquidjs>

[liquidjs]: https://github.com/harttle/liquidjs