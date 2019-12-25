## prop()
`prop()` generates a set of media queries for a given property and series of breakpoints.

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

`@include prop("font-size", 1.1em, 1.8em, 7em);`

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