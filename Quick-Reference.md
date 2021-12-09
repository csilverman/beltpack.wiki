This is a guide to the stuff I use frequently.

# Generating helper classes

Use the `helper-classes` mixin in `_utils.scss`. 

```
$colors: (
  'red': #f00,
  'yellow': #ff0,
  'blue': #00f,
);

@include helper-classes($colors, 'background', (prefix: 'bg'));
```

If certain values should only be available above a certain breakpoint, specify multiple values:

```
$colors: (
  'red': (#f00, #ff0),
  'yellow': #ff0,
  'blue': #00f,
);
```
