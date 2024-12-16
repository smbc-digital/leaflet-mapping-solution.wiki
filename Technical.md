

 - src/[App.js](#app.js)
 - src/[Layers/index.js](#layers)
 - src/[Controls/index.js](#controls)
 - src/[Helpers/index.js](#helpers)
 - src/[Extensions/](#extensions)
    - src/Extensions/[Controls/index.js](#layers-controls)
    - src/Extensions/[Search/index.js](#search)



## App.js
**Line:25** `const { Map, DynamicData, StaticData, LayerControlOptions } = Config` is bringing in the map specific objects after smushing with our default Configuration.ts file. Then passing them to the `Leaflet.map('map', ...` on line 35.

**Line:26** `const mapRef = useRef()` is a [React import](https://reactjs.org/docs/hooks-reference.html#useref) which gives us the mutable ( changeable ) object of this... when we set the `.current` to a Leaflet Map, on line: 36.

**Line:27** **Gets Layers as collection of Leaflet.FeatureGroup** - `const DynamicLayerGroup = DynamicData == undefined ? [] : DynamicData.reduce(...` This is about map "Layers". Using [JS Reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce). The reduce function takes an initial object and adds to it from an array, creating one object with keys that match the "keys" specified in the "Layer" ( DynamicData Array in a Map Config ).

**Line:35** **Loads Leaflet Map** - `useEffect(() => { mapRef.Current - Leaflet.map(... })` is a [React import](https://reactjs.org/docs/hooks-effect.html) that passes a function for React to remember to run after rendering. This is where we use the previously declared mapRef to create the Leaflet Map based on our map specific config.

**Line:54** **Reloads WFS Layers only for current zoom & location** - Another "useEffect" as above, but this time it's only running when the "mapRef" is changed in some way... it runs only on "WFS" layers, if they have been specified in a map Config. We should be using "WMS" layers going forward, so this function will potentially become unused.

**Line:63** **Collection of functions that are called after the Leaflet Map has loaded, from useEffect() on line:35** - See "Layers" & "Controls" for what they do.

**Line:73** `if (Map.HasMapClickFunction) { ...` runs another "useEffect", although I'm not 100% it's clearly something to do with clicking a map.

**Line:90** `const onMapLoadZoomToLocation = async () => {` takes any "lat" & "lng" parameters in the url and sets the map view to this.

**Line:98** Another "useEffect" to do with map loading and zooming to a location.

**Line:110** Another "useEffect" that handles "WMS" Layers for popup information. Only runs on "WMS" Layers.

**Line:117** Another "useEffect" that I think handles "WFS" popups, but I don't find it easy to read...

**Line:149** Function taking a Lat & Lng from the above "WFS" popup handler

**Line:157** Another "useEffect" that adds event listener of "popuphandler" for above "WFS" stuff... 

**Line:163** `useLayoutEffect(() => { ...` is a [React import](https://reactjs.org/docs/hooks-reference.html#uselayouteffect) that waits for the Design System JavaScript to be loaded and then init() any Accordions.  The Layer Controls "box" uses Accordions for group hide/show effect..

**Line:175** returns the `<div id="map" />` that the Leaflet.map('map', { ... ), from line 36, binds to by referencing the element id.

[Back to top](#)



## Layers

Layers has 3 functions.

**Line:4** **WMS - Popup** `layersFeatureInfoPopup = async (e, layersWithPopup, map) => { ...` which is the new function for the newer "WMS" layers. Called from App.js line: 110. A classic for loop ( For IE support ), which loops through the layers and fetches information if the layer is visible ( line 20: `await getFeatureInfo(e.containerPoint, layer, bbox, x, y)` see [Helpers](#helpers) for more detail ).  There is a potential for enhancement to this functionality to provide feedback to the user if they click near a feature, or if layers are there but "invisible" by either zoom or toggled off in the Layer Controls.

**Line:47** `setDynamicLayers = (DynamicData, DynamicLayerGroup, map) => { ...` which as the name suggests sets the layers to be used on the map. This is called **once** "on init/re-load" from App.js line:63 ( group of functions for Layers & Controls ) & from line: 35 which creates the map. A classic for loop ( For IE support & readability ) which loops through the DynamicData ( Array of Layers from Map Config ), pulls the Leaflet.Layergroup layer from the object that was the reduced array... checks if it's visible, checks if it's WMS ( as these layers are handled differently ), then loads the layer with current bbox dimensions, and adds it to the map, if visible by default ( which means it will be visible the first time it's loaded ), and from then on it's visibility is controlled from the Layers Control "box" in the top right corner of the map.

**Line:69** `reloadDynamicWFSLayers = (wfsLayers, DynamicLayerGroup, map) => { ...` Is only for the older "WFS" layers. This is called from App.js line: 54, the "useEffect" that filters for WFS layers only and runs this reload on 'moveend'.  Classic for loop, again for IEs sake, if it's visible swaps the layer for one that matches the current bbox dimensions ( line: 76 `swapLayers(layerGroup, layer.url, map.getBounds().toBBoxString(), layer.layerOptions)` see [Helpers](#helpers) for more detail. ), which essentially reloads the layer data when the map is scrolled or zoomed.

[Back to top](#)


## Controls

**Line:8** `AddLayerControlsLayers` is called from `setLayerControls` on line 112. This creates `controlLayers` object from the tile layers from src/Tiles/index.js.

**Line:16** `AddLayerControlsOverlays` is called from `setLayerControls` on line 112. This creates an `overlays` object. Classic for loop, which skips over any layers that has set the `displayInOverlay` to false (true by default). It then either groups layers or adds a single layer key value. The key being either the group "name", or the individual layer key. The value being the Leaflet.LayerGroup form of the layer taken from App.js line 27, or if it's adding the layer to a "group" another key-value for this individual layer. We end up ( if any ) with one JavaScript object of key values.

**Line:41** `SearchControlOverlay` is called from App.js line 63 ( group of functions `SetUpControls` ), which is initially called from App.js line 36 which is the initialisation of the map. This function adds the src/Extensions/[Search/index.js](#search) extension ( see below for details ) to the map, through the Leaflet "[.addControl](https://leafletjs.com/reference.html#map-methods-for-layers-and-controls)". This function also adds an event listener for when a map is embedded in a form, to stop the search "enter" key press from submitting that page.

**Line:53** `setLocateControl` is called from App.js as above. Which adds the "your location" functionality to the controls, if enabled ( by default ) in the map config.

**Line:68** `setFullscreenControl` is called from App.js as above. Which adds "full screen" functionality to the controls.

**Line:76** `addKeyGraphicsToOverlays` is called if "keyGraphic" is true in the LayerControlOptions from the map specific config ( false by default ). It filters for layers that are displayed in the overlay, and loops through them. If it's a "WMS" layer, it adds an img tag with the GetLegendGraphic call which fetches a png from GeoServer ( this also uses a [Helper](#helpers) function called `toLegendOptions` which passes extra parameters to configure the call ). If it's a "WFS" layer, then we call another [Helper](#helpers) function `keyByType` ( see below for more detail ). When we have the key/legend, for either layer we add the extra field into the "overlays" object being passed to the Layers Control Extension.

**Line:112** `setLayerControls` is called from App.js line 63 ( group of functions `SetUpControls` ), which is initially called from App.js line 36 which is the initialisation of the map. Which first creates the Tile layers, and then creates the "overlays" object, see above, then adds key graphics, and finally passes those to the `groupedLayers` which is the [Layers Controls Extension](#layers-controls) ( see below for details on this extension ).

**Line:122** `setStaticLayers` is called from App.js line 63 ( group of functions `SetUpControls` ), which is initially called from App.js line 36 which is the initialisation of the map. This takes any StaticData ( array of layers ) from the map specific config, which also adds the boundary.geojson if `displayBoundary` is true ( true by default ), and adds these layers, if any, to the map. ( This should probably be moved to the Layers/index.js ).

**Line:144** `setZoomControls` is called from App.js line 63 ( group of functions `SetUpControls` ), which is initially called from App.js line 36 which is the initialisation of the map. This adds "zoom" functionality to the Controls aspect of the map, with a "+" & "-" button to press, and sets the text.


[Back to top](#)



## Helpers

**Line:4** `_popUp` ( was trying to see if using a precursor "_" underscore would help to identify a JavaScript private method ) is a convenience function if you don't want to supply the HTML for a popup, as was previously required. Enables a popup to specified within a map layer layerOptions as a JavaScript object. But, it can also handle the previous way of passing the popup as a function which renders HTML. eg.
```
layerOptions: {
  layers: 'planning:airport_public_safety_zone',
  popup: {
    icon: 'fa fa-plane',
    body: {
      'Policy': 'policy'
    }
  }
}
```

**Line:25** `toLegendOptions` which is called from within Controls `addKeyGraphicsToOverlays` function, on line 97. This is for "WMS" layers only and just smushes the default GetLegendgraphics options with an configuration passed from within map specific layer layerOptions. This feature is still being worked on, so there may be more work to do within here... including possibly moving it out to Configuration.ts where all our other smushing takes place.

**Line:57 ** `getFeatureInfo` is a "WMS" specific function called from Layers/index.js `layersFeatureInfoPopup` function, which itself is called from within App.js line 113 "on click". This helper function actually makes the call to GeoServer and passes back any feature information transformed through the "_popUp" function above.

**Line:90** `swapLayers` is called from Layers line:77 `reloadDynamicWFSLayers` which is called from App.js line:54, which sets a "moveend" event listener to the map if there are any WFS layers. This function fetches the data for the same layer, but a new bbox dimensions... once it receives that new data, it clears off the old layer ( old bbox dimensions ), and adds the new layer.

**Line:99** `loadLayer` is called from Layers line:62 within `setDynamicLayers`. It just does a fetch for the data and when it gets it, adds it to the layerGroup ( which is what we set as one layer ).

**Line:105** `fetchData` is called from Controls line:128 within `setStaticLayers`. It does the same as the above really.

**Line:111** `fetchWithTimeout` is called from the above `fetchData`. It runs a race between a fetch request and a rejected promise after a certain time. Whichever resolves first is what is returned.

**Line:120** `fetchAddressData` is called from the [Extensions Search](#search) "function to fill _recordsCache, passed searching text by first param and callback in second"

**Line:131** `getQueryStringParams` is called from App.js, to pretty much do what is says. Although it could be replaced by [URLSearchParams(queryString)](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams).


**_A lot of the below helper functions are already becoming obsolete as they only work on WFS layers_**

**Line:144** `cssToSVG` hopefully does what it says. Designed to be used within the 'keys/legend' functionality for WFS layers, taking the style for the layer, to build into an svg format. Very similar style declarations, as you can see.

**Line:161** `svgSquare` returns an SVG square with applied style.

**Line:165** `svgCircle` returns an SVG circle with applied style.

**Line:169** `svgPolyline` returns an SVG polyline with applied style. Points can be passed to create any polyline you need ( default is a diagnol line - bottom left to top right ).

**Line:182** `svgArray` returns an array of the above SVG "types". This is used more when there are multiple features on a layer with different styles to distinguish themselves.

**Line:192** `svgByType` is a switch statement with calls the required SVG function call from those listed above. Default keys are either circles or squares.

**Line:208** `keyByType` is a switch statement which builds a "key" object for the Extensions Layers Control to render in the box. This key object has a graphic to use ( either an SVG or PNG ), and an alignment to follow.

[Back to top](#)



## Extensions
 - [Layers Controls](#layers-controls)
 - [Search](#search)

### Layers Controls
This is a class that extends Leaflet.Control. It basically constructs the "Layers Control Box" you see in the top right corner of the map ( although even that is configurable ), that expands when you click it and shows you what layers are on the map. This extension method was created so we could create groups of layers, and control them, and now also add keys/legends to allow the layers to be more easily recognisable from layer name to map. I'll highlight the functions that have had most work done on them.

**Line:11-16** default options object.. this actually also specified in our Configuration.ts and smushed any map specific configuration into it.

**Line:18** "init" - creates clear variables to construct a new one.

**Line:28** classic for loop which loops through the base layers ( what was created from Layers/index.js line:8 `AddLayerControlsLayers`, taken from Tiles )

**Line:32** then checks if there's any overlays to add, and does another for loop through them. The "overlays" itself is an object, which has keys and values, based on the DynamcData ( Array of layers ) from the map specific config... we set this in Layers/index.js line:16. The first if check `overlays[layer]._layers` will tell me if this Leaflet.Layergroup has layers, if so add them to the controls box. If not, it will be a group of layers. The third parameter is the group name `_addLayer: function (layer, name, group, overlay)` from line:124.

**Line:97** `_initLayout` creates the box and sets it to expanded or closed, based on the options passed.

**Line:124** `_addLayer` creates a _layer object and pushes that to the array we initialised on line:18. Does that for a group, if there is one... finally sets the zIndex if specified.

**Line:203** ( the big one ) `_addOverlay` Displays the layers in the box. It takes the layer from the overlay object we created way back in Controls/index.js line:16, and constructs some HTML to best represent that layer, or group. Mostly creates a label and input, but will also create a group div if required and either a span or div for the key/legend depending on the alignment. Also attaches a listener for clicking, to trigger the removal/addition of the selected layer on the map.

**Line:270** `_addBaseLayer` does the same as the above, but makes radio buttons for the base layers. What you see as the OS Light, Outdoor, 3D.

**Line:294** `_onGroupInputClick` is the handler attached to a group from the `_addOverlay` on line:203, if the map config has it turned on. eg.
```
LayerControlOptions: { groupCheckboxes: true },
```

**Line:328** `_onInputClick` is the handler attached to a layer from the `_addOverlay` on line:203.  Checks it it's radio ( base layers ) or checkbox ( overlays - array of layers from the map config ), and decides whether it needs to be turned on or turned off. Additional "Group Checkbox" behaviour handling is if all layers in a group are turned off, it will deselect the group input.

[Back to top](#)

### Search
This is a class that extends Leaflet.Control. It basically constructs the "Search Bar" you see in the top middle of the map ( although even that is configurable ). This extension method was created so we could use our Stockport address from our database... I'm not sure on this Extension method as I haven't really had much to do with it. 

## Searching API.OS.UK
The search box submission is taken and used as a search term to the following url in helpers.js

**https://api.os.uk/search/places/v1/find?query=${rawSearchTerm}&fq=local_custodian_code:4235&fq=CLASSIFICATION_CODE:R* CLASSIFICATION_CODE:R* CLASSIFICATION_CODE:C*&key=b8uAAAo0AA8nPPCO37NG0GPKw7g8w53G&dataset=LPI&output_srs=EPSG:4326**

rawSearchTerm being what they typed. (This used to be sanitized by removing the spaces. We don't do that now)

`const fetchAddressData = (rawSearchTerm, callResponse) => {
  fetch("https://api.os.uk/search/places/v1/find?query=${rawSearchTerm}&fq=local_custodian_code:4235&fq=CLASSIFICATION_CODE:R* CLASSIFICATION_CODE:R* CLASSIFICATION_CODE:C*&key=b8uAAAo0AA8nPPCO37NG0GPKw7g8w53G&dataset=LPI&output_srs=EPSG:4326")
  .then(res => res.json()) 
  .then(response => {
    console.log(response) 
    const sortedResults = response.results
    .filter(item => item.LPI.MATCH >= 0.3)
    .sort((a, b) => {
      if (b.LPI.MATCH !== a.LPI.MATCH) {
        return b.LPI.MATCH - a.LPI.MATCH
      }

      if (a.LPI.PAO_START_NUMBER !== b.LPI.PAO_START_NUMBER) {
        return a.LPI.PAO_START_NUMBER - b.LPI.PAO_START_NUMBER
      }

      return a.LPI.sao_start_number - b.LPI.sao_start_number
    })
      .map(item => {

        const address = item.LPI.ADDRESS.replace(/\r\n/g, ', ').trim()
        const latlng = [item.LPI.LAT, item.LPI.LNG]
        return { loc: latlng, title: address } 
      })
    
    callResponse(sortedResults)
  })
  .catch(error => {
    console.error('An error occurred on the search lookup:', error)
  })
}`

It is then filtered and sorted based on the LPI.MATCH response and then the PAO_START_NUMBER and SAO_START_NUMBER . 

[Back to top](#)