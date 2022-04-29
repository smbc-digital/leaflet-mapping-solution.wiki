## Introduction ( *in process of re-writing this section* )

The Layers on a map are "controlled" or "toggled" on/off within the "Layers Controls Extension" within the solution. This is the box in the top right that opens up to show you some checkboxes and layer names, or groups of layers within.

There are always the default/base layers 

Layers are opted in to the Controls "box" by default. You can opt out by setting the flag `displayInOverlay: false` on each 

## Contents
* [Keys](#Keys)

## Keys

By default the mapping application generates default keys. These are taken from the styles within Styles/index.js the configuration e.g.


This will generate a svg colour key of:

```xml
<svg width="18" height="18"><title>Greenspace</title><rect x="2" y="2" width="14" height="14" style="stroke:; stroke-width: 3px; fill:"></rect></svg>
```

If there is a point to layer in the configuration it will generate a circle

```
<svg width="18" height="18"><title>Key: Council Owned Buildings</title><circle cx="9" cy="9" r="6" style="stroke:; stroke-width: 3px; fill:;"></circle></svg>
```

## Custom Keys

