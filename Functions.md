# prop($property, $values...)
`prop()` generates a set of media queries for a given CSS property and series of values. Any property can be specified, but I'd typically use this on fluid type, to adjust the size or line-height at different screen sizes.

* `$property`: a CSS property: `font-size`, `line-height', etc.
* `$values...`: an unlimited series of values. The order should correspond to the order in which breakpoints are specified in a map. See below. 

### Expectations

`prop()` needs to have the breakpoints defined as a map, as follows.

```
$breakpoints: (
	"small": 30em,
	"medium": 50em,
	"large": 70em
);
```

### Usage

p {
  `@include prop("font-size", 1.1em, 1.8em, 7em);`
}

### Output

```
@media screen and (min-width: 30em) {
  p {
    font-size: 1.1em;
  }
}
@media screen and (min-width: 50em) {
  p {
    font-size: 1.8em;
  }
}
@media screen and (min-width: 70em) {
  p {
    font-size: 7em;
  }
}
```


# font-face()
`font-face($name, $directory: null, $weight: null, $style: null, $exts: otf woff2 woff)`

`font-face()` generates a `@font-face` definition for a given font. Call it for each font file you want to include.

**Note** This is a little complicated, and I'm not fully documenting it at this time. I might rewrite it to take a map instead of a list of parameters, so you can specify what you want and not worry about the order, or putting in `null` for the parameters you didn't specify.

### Expectations

* `font-face()` expects that all fonts will be in the assets folder: `/assets/fonts/font.ttf`. In some cases, like if you're using a family, fonts might be in their own directory: `/assets/fonts/font-family/font.ttf`.

### Parameters

* `name` - The name of the specific font file.
* `directory` - Optional. 



