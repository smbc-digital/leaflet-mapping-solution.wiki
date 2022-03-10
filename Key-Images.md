## Default keys

By default the mapping application generates default keys. These are taken from the styles with in the configuration e.g.

```JavaScript
const greenbeltStyle = {
    color: '#b3de69',
    weight: 2,
    opacity: 0,
    fillColor: '#b3de69',
    fillOpacity: 0.25
}

```

This wiil generate a svg color key of 
```xml
<svg width="18" height="18"><title>Key: ${layer.k</title><rect x="2" y="2" width="14" height="14" style="stroke:${borderColor}; stroke-width: 3px; fill:${fillColor};" /></svg>
```



## Custom Keys


## Sub Keys