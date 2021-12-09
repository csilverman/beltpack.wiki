This is a guide to the stuff I use frequently.

# Generating helper classes

Use the `helper-classes` mixin. 

```
$colors: (
  'red': #f00,
  'yellow': #ff0,
  'blue': #00f,
);

@include helper-classes($colors, 'background', (prefix: 'bg'));
```