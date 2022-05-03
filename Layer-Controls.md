## Introduction
The Layers on a map are "controlled" or "toggled" on/off within the ["Layers Controls Extension"](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Extensions/Controls/index.js) within the solution. This displays the box in the top right that opens up to show you some checkboxes and layer names, or groups of layers within. This extends [Leaflet.Control.Layers](https://leafletjs.com/reference.html#control-layers).

The default configuration being passed to this extension is set in the app [Configuration](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Configuration.ts).ts file:
```
const defaultLayerControlOptions = {
  collapsed: true, // Initial state of the controls box
  position: 'topright', //  Possible values are 'topleft', 'topright', 'bottomleft' or 'bottomright'.
  autoZIndex: true, // Will assign zIndexes in increasing order to the layers so the order is preserved
  groupCheckboxes: false, // Allows for all layers in a group to be toggled on/off with one input/checkbox
  keyGraphic: false // Custom function to add keys to the title of layers within the control box
}
```


## Content
* [Opting Out](#opting-out)
* [Group Checkboxes](#group-checkboxes)
* [Keys](#Keys)
    * [Opt in](#opt-in)
    * [Opt Out](#opt-out)
    * [Default Style](#default-style)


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
If "opted in" ( see below ) to use "keys" this will call the addKeyGraphicsToOverlays method within the [Controls](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Controls/index.js) of the app.

This will, in turn, decide what the key is to use based on the layerOptions object of the layer. This happens in the [Helpers](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Helpers/index.js) keyByType method. Currently there are only four cases possible for this to determine what key to display.

Keys are determined from the style added to the map layer. Often, this style is an imported object from the "./Styles" folder within the map folder.  However, sometimes, the style can be a function, based on some feature within the layer.  It would be overly complicated to assess what features exist within a complete map layer, and render keys based on that, so the decision was taken to create simple objects to specify what key to use, when the style for the layer is in fact a function.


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

### Opt Out
Even if the full map configuration has opted in to use "keys" on most of it's layers, you can individually opt each layer out of using "keys", if you would like. eg.
```
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  LayerControlOptions: { keyGraphic: true },
  DynamicData: [
    {
      key: "My New Layer",
      url: "https://my.geoserver.location?queryForSpecificMap",
      layerOptions: {
        key: false,
        style: 'and other things, see other sections for "how to" '
      }
    }
  ]
}
```

### Default Style
If the layer has an object for it's style, then the default style will be a square, if the layer has a layerOptions.pointToLayer funtion, it will be a circle. eg.

**Square**
```
export default {
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  DynamicData: [
    {
      key: "My New Layer",
      url: "https://my.geoserver.location?queryForSpecificMap",
      layerOptions: {
        style: layer_style_object
      }
    }
  ]
}
```

**Circle**
```
export default {
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  DynamicData: [
    {
      key: "My New Layer",
      url: "https://my.geoserver.location?queryForSpecificMap",
      layerOptions: {
        style: layer_style_object,
        pointToLayer: (_, latlng) => {
          return Leaflet.circlemarker(latlng)
        }
      }
    }
  ]
}
```



