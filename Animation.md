## Animations
Documentation for anims go here


## Utilities

### anim-onload()

`anim-onload()` lets you define animations that happen on load in a more reliable, organized way.

#### Expectations
- Pages should have a hardcoded `no-js` class on the HTML tag
- There should be a JS loader that applies a `page-is-loaded` class to the HTML tag after everything has loaded

#### Example

```
$start: (
  opacity: 0,
  transform: translateX(-1em),
);
$end: (
  opacity: 1,
  transform: translateX(0),
);
$anim-props: (
  animation-duration: 1s,
  animation-fill-mode: forward,
);
$settings: (
  root-selector: '.home',
);

.page-title {
  @include anim-onload(fade-in, $start, $end, $anim-props, $settings);
}
```