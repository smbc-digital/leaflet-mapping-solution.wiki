The Leaflet Mapping Solution is a client-side application, built in React.js, which sits between a [GeoServer](https://geoserver.org/) and [Leaflet.js](https://leafletjs.com/index.html). It consists of a base solution to render a map, which can be configured. Each map is a "config" folder stored in the [Configuration](https://github.com/smbc-digital/leaflet-mapping-solution/tree/master/Configuration) folder, within the repository, which gets bundled through WebPack and deployed to each individual map's S3 bucket through GitHub Actions.

- See [README.md](https://github.com/smbc-digital/leaflet-mapping-solution#readme) for how to use/launch locally
- See [Technical Section](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/Technical) for a deeper dive into the codebase

## Contents
- [Create a Map](#create-a-map)
    - [WMS](#wms)
        - [Add Popup](#add-popups-wms)
    - [WFS](#wfs)
        - [Add Style](#add-style)
        - [Add Popup](#add-popups-wfs)
- [Open map at Lat/Lng](#open-map-at-specific-latitudelongitude)


## Create a map
There are two kinds of maps supported by this application, which are base on two GeoServer services. The first is [WMS](#wms), which is a standard map service providing images that overlay a map, that comes with it's own style. The second is [WFS](#wfs) which retrieves a data set, and can expose more communication api's with GeoServer, if enabled. This data set of features is applied to the map, and styled from a ./Style/index.js file in the map folder.

### WMS
1) **Add Folder**: ./Configuration/**example-map** to the solution _( where **example-map** is the name of your new map that will resolve to that url )_
2) **Add File:** ./Configuration/example-map/**index.js** to that folder. _( A minimum map must have a default JavaScript object being exported. eg. )_
    * `export default { Map: {}, DynamicData: [], ... }` see [Map Config](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/Map-Configuration-(-default-values-)) for more map config values.

WMS Maps require the `url:` property to be set as `'wms'`, and some `layers: 'layer_one,layer_two'`, comma separated, but **at least one** layer by name, set within the `layerOptions:` object.
eg.
```
export default {
  Map: { },
  Tiles: { Token: '3G26OzBg7XRROryDwG1o1CZRmIx66ulo' },
  LayerControlOptions: { keyGraphic: true },
  DynamicData: 
  [
    {
      key: 'Planning Applications',
      url: 'wms',
      layerOptions: {
        layers: 'con29:planning_applications_con29'
      }
  ]
}
```


#### Add Popups WMS
There are two options for adding a popup to your layer.

**Option 1.**
  * Add ./Configuration/example-map/**Popups** folder to the solution in your example-map folder
  * Add ./Configuration/example-map/Popups/**index.js** file to the Popups folder
  * Add `const feature_name_popup = (properties) => { return <div>{popup -stuff}<\div>}` which will be a function binding a smbc-styled popup to the layer. eg.

```
const feature_name_popup = (properties) => {
  return `<div class="smbc-map__item">
    <div class="smbc-map__item__header__block">
      <i class="fas fa-{layer-symbol} smbc-map__item__header__block__icon" aria-hidden="true"></i>
      <span class="smbc-map__item__header__block__title">Title of popup for this Layer</span>
    </div>
    <div class="smbc-map__item__body">
      <p>Key 01: ${properties.value01}</p>
      <p>Key 02: ${properties.value02}</p>
    </div>
  </div>`
 }
```

```
export {
  feature_name_popup
}
```

This can then be imported into you map configuration file 'index.js', and used in the layerOptions.popup property. eg.

```
import { feature_name_popup} from "./Popups";
```

```
{
  key: "Title of Layer",
  url: "https://my.website.co.uk/geoserver...",
  layerOptions: {
    popup: feature_name_popup
  }
}
```


**Option 2.**
You can pass an object directly into the layerOptions popup.  This needs a icon ( currently using fa fa-{icon-name} ), and a body object, which will resolve as above to a key & value; the value being taken from the returned feature info. The only benefit is perhaps visibility for maps without too many layers.
eg.
```
{
  key: "Title of Layer",
  url: "https://my.website.co.uk/geoserver...",
  layerOptions: {
    popup: {
      icon: 'fa fa-building',
      body: {
        'Planning Application No.': 'refval',
        'Address': 'address',
        'App Type': 'application_type',
        'Proposal': 'proposal',
        'Decision': 'decision',
        'Decision Date': 'decision_date'
      }
    }
  }
}
```


### WFS
1) Add ./Configuration/**example-map** folder to the solution ( where **example-map** is the name of your new map that will resolve to that url )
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



#### Add Style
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

#### Style as a function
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


#### Add Popups WFS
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
import { feature_name_popup } from "./Popups";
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
https://maps.stockport.gov.uk/contact-centre/index.html?lat=53.39178523054496&lng=-2.1250825827672775
```


## Tech notes
npm install

npm run start

issues? got to chrome and remove "localhost" from 

chrome://net-internals/#hsts

"Delete domain security policies"

you may also need to run

export NODE_OPTIONS=--openssl-legacy-provider

if it's erroring on the run.... before npm run start


change the default map being shown in in the webpack.dev.config.js  path to const solution = '[name the map]'


