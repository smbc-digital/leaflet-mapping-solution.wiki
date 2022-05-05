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
* [Visibility](#visible-by-default)
* [Group Checkboxes](#group-checkboxes)
* [Keys](#Keys)
    * [Opt in](#opt-in)
    * [Opt Out](#opt-out)
    * [Default Style](#default-style)
    * [Polyline](#polyline)
    * [Array or List](#array)
    * [Custom SVG](#svg)
    * [CSS to SVG Style](#css-to-svg-style)


## Opting Out
Layers are opted in to the Controls "box" by default. You can opt out by setting the flag **`displayInOverlay: false`** on each layer you don't want to be under 'user' control. The layer will then be visible or not based on any layer settings you may use for it's layerOptions.minZoom || layeroptions.maxZoom. eg. *This layer will only be visible when the map hits the zoom level of 19.*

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


## Visible By Default
The "visibility" for a layer is always set to true by default, meaning the graphics for the layer will be displayed on the map.  When using a layer within the layers control box, you could set a flag to **`visibleByDefault: false`** if you would like this particular layer to be toggled off when the map loads.  The user could then select this layer in the layer control box to toggle it on. eg.
```
export default {
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  DynamicData: [
    {
      key: "My New Layer",
      url: "https://my.geoserver.location?queryForSpecificMap",
      visibleByDefault: false,
      layerOptions: {
        style: style_object_for_layer
      }
    }
  ]
}
```


## Group Checkboxes
This boolean flag would add another input at the end of the group title within the Layers Control box.  This would allow all the layers within a group to be toggled on/off from a single "click". Good for maps, that use groups, that have a lot of layers. To "opt in" add **`groupCheckboxes: true`** to inside your **`LayerControlOptions:`** object for the map configuration. eg.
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

This will, in turn, decide what the key is to use based on the **`layerOptions:`** object of the layer. This happens in the [Helpers](https://github.com/smbc-digital/leaflet-mapping-solution/blob/master/src/Helpers/index.js) keyByType method. Currently there are only four cases possible for this to determine what key to display.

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
Even if the full map configuration has opted in to use "keys" on most of it's layers, you can individually opt each layer out of using "keys" by setting the `layerOptions:` object to have **`key: false`** property. eg.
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

**Square** - *because the style is an object, and there is no "pointToLayer" defined.*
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

**Circle** - *because the style is an object, and there is a "pointToLayer" defined.*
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


### Polyline
All these SVGs are displayed in an 18x18 square view. By default this line is from the left bottom corner to the top right ( 2 points = '0 18, 18 0' ), but you can pass other coordinates. Sometimes you may have a single feature on the layer that would be better represented by a line. eg. *( This would show a line from bottom left to top right. If not, this would be showing a square, by default. )*
```
{
  key: "My New Layer",
  url: "https://my.geoserver.location?queryForSpecificMap",
  layerOptions: {
    style: layer_style_object,
    key: {
      type: 'pline' // or 'polyline'
    }
  }
}
```

You can add to this polyline by specifying points, instead of the default. eg.
```
{
  key: "My New Layer",
  url: "https://my.geoserver.location?queryForSpecificMap",
  layerOptions: {
    style: layer_style_object,
    key: {
      type: 'pline',
      points: '0 0, 2 7, 5 3, 7 12, 18 12'
    }
  }
}
```


### Array
Sometimes, when the style is not an object mostly, the style is a function because there could be multiple features within this layer, each with their own individual style.  In this circumstance it would be more advisable to use a "list" or "array" of keys.  These will, by default, show underneath the layer name. They would pick up the default square or circle from the default, or you could pass in a different "type".

**example 1:** *The above layerOptions would display a "table" underneath the layer title with three squares that don't have a border.*
```
{
  key: "My New Layer",
  url: "https://my.geoserver.location?queryForSpecificMap",
  layerOptions: {
    style: layer_style_function,
    key: {
      type: 'array',
      graphic: [
        { text: 'Feature One', style: 'fill:#ffff00;fill-opacity:0.5;' },
        { text: 'Feature Two', style: 'fill:#ffaf5f;fill-opacity:0.5;' },
        { text: 'Feature Three', style: 'fill:#15ebf6;fill-opacity:0.5;' }
      ]
    }
  }
}

```


**example 2:** *The above layerOptions would display a "table" underneath the layer title with three lines.*
*Remember that a polyline can have a custom set of coordinates/points being passed.*
```
{
  key: "My New Layer",
  url: "https://my.geoserver.location?queryForSpecificMap",
  layerOptions: {
    style: layer_style_function,
    key: {
      type: 'array',
      graphic: [
        { type: 'pline', text: 'Feature One', style: 'fill:none;stroke:#ffff99;stroke-width:4;' },
        { type: 'pline', text: 'Feature Two', style: 'fill:none;stroke:#6a3d9a;stroke-width:4;' },
        { type: 'pline', points: '0 0, 2 7, 5 3, 7 12, 18 12', text: 'Feature Three', style: 'fill:none;stroke:#e31a1c;stroke-width:4;' }
      ]
    }
  }
}

```

**example 3:** *The above layerOptions would display a "table" underneath the layer title with two circles that do have a border.*
```
{
  key: "My New Layer",
  url: "https://my.geoserver.location?queryForSpecificMap",
  layerOptions: {
    style: layer_style_function,
    pointToLayer: (_, latlng) => {
      return Leaflet.circlemarker(latlng)
    },
    key: {
      type: 'array',
      graphic: [
        { text: 'Feature One', style: 'fill:#ffff00;stroke:black;stroke-width:1' },
        { text: 'Feature Two', style: 'fill:#15ebf6;stroke:black;stroke-width:1' }
      ]
    }
  }
}

```


### SVG
You can pass a key.type as "svg", and supply any custom graphic, such as a star or triangle... built from an SVG path. eg.
```
{
  key: "My New Layer",
  url: "https://my.geoserver.location?queryForSpecificMap",
  layerOptions: {
    style: layer_style_object,
    key: {
      type: 'svg',
      graphic: '<path d="M18 0 L0 9 L18 18 Z" style="fill:#15ebf6;stroke:#ffff99;stroke-width:4;" />'
    }
  }
}
```

### CSS to SVG Style
The style to use for the inline SVG style is a fairly straightforward translation from the CSS style used to style the layer itself. There is a method that translates style objects to an svg inline style "string".
```
  var inlineStyle = ''

  inlineStyle += style.fillColor ? `fill:${style.fillColor};`: ''
  inlineStyle += style.fillOpacity >= 0 ? `fill-opacity:${style.fillOpacity};`: ''

  inlineStyle += style.color ? `stroke:${style.color};`: ''
  inlineStyle += style.weight ? `stroke-width:${style.weight};`: ''
  inlineStyle += style.opacity >= 0 ? `stroke-opacity:${style.opacity};`: ''

  inlineStyle += style.dashArray ? `stroke-dasharray:${style.dashArray};`: ''
  inlineStyle += style.dashOffset ? `stroke-dashoffset:${style.dashOffset};`: ''

  return inlineStyle
```
An SVG element can have style property set within.  This would/should mirror the style from the layer's style object.

|  CSS   | SVG  | Translates to  |
|--------|------|----------------|
| color  |stroke|  Border around edge of polygon or line colour if it's a line/path/polyline |
| weight |stroke-width| Width of that border or thickness of the line |
|opacity |stroke-opacity| Opacity of that border or line |
| dashArray | stroke-dasharray | If the border or line needs a "dash" effect |
| fillColor | fill | Fill Colour |
| fillOpacity  | fill-opacity | Opacity of the fill colour of solid shapes |

**example 1:** *for a standard square - Style Object from ./Styles*
```
{
  color: '#33a02c',
  weight: 1,
  opacity: 0.25,
  fillColor: '#33a02c',
  fillOpacity: 0.25
}
```
*Translates to;*
`<rect style="fill:#33a02c;fill-opacity:0.25;stroke:#33a02c;stroke-width:1;stroke-opacity:0.25;" />`


**example 2:** *( for a normal square that would look better as a dashed line ) - Style Object from ./Styles*
```
{
  color: '#006d2c',
  weight: 4,
  opacity: 1, // Full colour, so not needed.
  fillColor: '#fec44f', // As the opacity is set to 0, we can use "fill:none;" for our svg
  fillOpacity: 0, // If this opacity is 0, it basically means "invisible".
  dashArray: '7,7,7', // Could be just one number as they're all the same. Also, scaled better perhaps.. possible area for improvement.
  dashOffset: '0' // Basically saying no offset, so not needed in the SVG style.
}
```
*Translates to;*
`<polyline style="fill:none;stroke:#006d2c;stroke-width:4;stroke-dasharray:7;" />`

