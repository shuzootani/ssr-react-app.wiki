## Prefetch

```html
< link rel="prefetch" href="/path/to/static/css" />
```

## Preload

```html
// with fallback using onload
<link rel="preload" as="style" href="${assets.client.css}" onload="this.rel='stylesheet'">
```