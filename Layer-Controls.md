## Introduction
The Layers on a map are "controlled" or "toggled" on/off within the ["Layers Controls Extension"](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Extensions/Controls/index.js) within the solution. This displays the box in the top right that opens up to show you some checkboxes and layer names, or groups of layers within. This extends [Leaflet.Control.Layers](https://leafletjs.com/reference.html#control-layers).

The default configuration being passed to this extension is set in the app [Configuration](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Configuration.ts).ts file:
```
const defaultLayerControlOptions = {
  collapsed: true, // Initial state of the controls box
  position: 'topright', //  Possible values are 'topleft', 'topright', 'bottomleft' or 'bottomright'.
  autoZIndex: true, // If true this will assign zIndexes in increasing order to all of the layers so that the order is preserved
  groupCheckboxes: false, // Custom function within 'our' extension which allows for all layers in a group to be toggled on/off with one input/checkbox
  keyGraphic: false // Custom function to add keys to the title of layers within the control box
}
```


## Contents
* [Opting Out](#opting-out)
* [Group Checkboxes](#group-checkboxes)
* [Keys](#Keys)
    * [Opt in](#opt-in)


## Opting Out
Layers are opted in to the Controls "box" by default. You can opt out by setting the flag **`displayInOverlay: false`** on each layer you don't want to be under 'user' control. The layer will then be visible or not based on any layer settings you may use for it's layerOptions.minZoom || layeroptions.maxZoom. eg.

```
{
  key: "Title of Layer",
  url: "https://my.website.co.uk/geoserver...",
  displayInOverlay: false,
  layerOptions: {
    minZoom: 19,
    maxZoon: 19,
    style: variable_name_for_layer_style
  }
}
```
The above layer will only be visible when the map hits the zoom level of 19.




## Group Checkboxes
This boolean flag would add another input at the end of the group title within the Layers Control box.  This would allow all the layers within a group to be toggled on/off from a single "click". Could for maps, that use groups, that have a lot of layers. eg.
```
export default {
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  LayerControlOptions: { groupCheckboxes: true },
  DynamicData: [
    {
      key: "My New Layer",
      group: "Group One"
      url: "https://my.geoserver.location?queryForSpecificMap",
      layerOptions: {
        style: 'and other things, see other sections for "how to" '
      }
    },
    ...etc.
  ]
}
```


## Keys

By default the mapping application generates default keys. These are taken from the styles within Styles/index.js the configuration e.g.

### Opt in
Specify a flag within **`LayerControlOptions: { keyGraphic: true }`** to allow the application to build default keys ( images/svg's to the left of your layer name ). eg.
```
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  LayerControlOptions: { keyGraphic: true },
  DynamicData: [
    {
      key: "My New Layer",
      url: "https://my.geoserver.location?queryForSpecificMap",
      layerOptions: {
        style: 'and other things, see other sections for "how to" '
      }
    }
  ]
}
```


This will generate a svg colour key of:

```xml
<svg width="18" height="18"><title>Greenspace</title><rect x="2" y="2" width="14" height="14" style="stroke:; stroke-width: 3px; fill:"></rect></svg>
```

If there is a point to layer in the configuration it will generate a circle

```
<svg width="18" height="18"><title>Key: Council Owned Buildings</title><circle cx="9" cy="9" r="6" style="stroke:; stroke-width: 3px; fill:;"></circle></svg>
```

## Custom Keys

