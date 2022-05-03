The Leaflet Mapping Solution is a client-side application, built in React.js, which sits between a [GeoServer](https://geoserver.org/) and [Leaflet.js](https://leafletjs.com/index.html). It consists of a base solution to render a map, which can be configured. Each map is a "config" folder stored in the [Configuration](https://github.com/smbc-digital/leaflet-mapping-solution/tree/master/Configuration) folder, within the repository, which gets bundled through WebPack and deployed to each individual map's S3 bucket through GitHub Actions.

- See [README.md](https://github.com/smbc-digital/leaflet-mapping-solution#readme) for how to use/launch locally

## Contents
- [Create a Map](#create-a-map)
- [Add Style](#add-style)
- [Add Popup](#add-popup)
- [Open map at Lat/Lng](#open-map-at-specific-latitudelongitude)


## Create a map
1) Add ./Configuration/**example-map** folder to the solution _( where **example-map** is the name of your new map that will resolve to that url )_
2) Add ./Configuration/example-map/**index.js** file to that map folder. As a minimum map, the index.js file must have a default JavaScript object being exported. eg.

```
export default {
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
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
Read more at:
- [Default map configuration values](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/Map-Configuration-(-default-values-))
- [Example map configuration file](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/Map-Configuration-(-examples-))



## Add Style
1) Add ./Configuration/example-map/**Styles** folder to the solution in your example-map folder
2) Add ./Configuration/example-map/Styles/**index.js** file to the Styles folder
3) Typically you would define a `const variable_name_for_layer_style = { }` object with css key-value pairs, and then at the bottom of the file add an export statement. eg.
```
const variable_name_for_layer_style = {
  color: '#000000',
  weight: 2,
  opacity: 1,
  fillColor: '#08519c',
  fillOpacity: 0.25
}
```

```
export {
  variable_name_for_layer_style
}
```

This can then be imported into you map configuration file 'index.js', and used in the layerOptions.style property. eg.

```
import { variable_name_for_layer_style } from "./Styles";
```

```
{
  key: "Title of Layer",
  url: "https://my.website.co.uk/geoserver...",
  layerOptions: {
    style: variable_name_for_layer_style
  }
}
```

### Style as a function
The style object we wrote before could be a function, taking in some information from the feature within a layer, and thus determining a different style set, or individual property.
eg.

```
function getColor_byFeatureType(type) {
  switch  (type) {
    case 'FeatureType01':
      return '#8dd3c7';
    case 'FeatureType02':
      return '#80b1d3';
  }
}

function variable_name_for_layer_style(feature) {
  return {
    color: getColor_byFeatureType(feature.properties.type),
    weight: 2,
    opacity: 1,
    fillColor: getColor_byFeatureType(feature.properties.type),
    fillOpacity: 0.25
  }
}
```

```
export {
  variable_name_for_layer_style
}
```

Then when we use this in the map configuration file as before. This will pick up the information for the layer based on the feature.properties that are 
returned from the call to the GeoServer.

```
import { variable_name_for_layer_style } from "./Styles";
```

```
{
  key: "Title of Layer",
  url: "https://my.website.co.uk/geoserver...",
  layerOptions: {
    style: variable_name_for_layer_style
  }
}
```


## Add Popup
Very similar to how the "Styles" is working.  Based on the Leaflet "onEachFeature" function which allows us to pass a function to the layer, based on the features within.
1) Add ./Configuration/example-map/**Popups** folder to the solution in your example-map folder
2) Add ./Configuration/example-map/Popups/**index.js** file to the Popups folder
3) Add `const feature_name_popup = (feature, layer) => { }` which will be a function binding a smbc-styled popup to the layer. eg.
```
const feature_name_popup= (feature, layer) => {
  const content = `<div class="smbc-map__item">
    <div class="smbc-map__item__header__block">
      <i class="fas fa-{layer-symbol} smbc-map__item__header__block__icon" aria-hidden="true"></i>
      <span class="smbc-map__item__header__block__title">Title of popup for this Layer</span>
    </div>
    <div class="smbc-map__item__body">
      <p>Key 01: ${feature.properties.value01}</p>
      <p>Key 02: ${feature.properties.value02}</p>
    </div>
  </div>`
 
  layer.bindPopup(content)
 }
```

```
export {
  feature_name_popup
}
```

This can then be imported into you map configuration file 'index.js', and used in the layerOptions.style property. eg.

```
import { feature_name_popup} from "./Popups";
```

```
{
  key: "Title of Layer",
  url: "https://my.website.co.uk/geoserver...",
  layerOptions: {
    onEachFeature: feature_name_popup
  }
}
```


## Open map at specific latitude/longitude
If you provide a `lat/lng` as a query parameter, the map will load at those coordinates.
```
https://maps.stockport.gov.uk/example-map?lat=53.391&lng=-2.125
```