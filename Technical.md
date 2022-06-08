**PENDING CONTENT**

 - src/[App.js](#app.js)
 - src/[Layers/index.js](#layers)

## App.js
Line:25 `const { Map, DynamicData, StaticData, LayerControlOptions } = Config` is bringing in the map specific objects after smushing with our default Configuration.ts file. Then passing them to the `Leaflet.map('map', ...`.

Line:26 `const mapRef = useRef()` is a [React import](https://reactjs.org/docs/hooks-reference.html#useref) which gives us the mutable ( changeable ) object of this... when we set the `.current` to a Leaflet Map, on line: 36.

Line 27: **Gets Layers as collection of Leaflet.FeatureGroup** - `const DynamicLayerGroup = DynamicData == undefined ? [] : DynamicData.reduce(...` This is about map "Layers". Using [JS Reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce). The reduce function takes an initial object and adds to it from an array, creating one object with keys that match the "keys" specified in the "Layer" ( DynamicData Array in a Map Config ).

Line 35: **Loads Leaflet Map** - `useEffect(() => { mapRef.Current - Leaflet.map(... })` is a [React import](https://reactjs.org/docs/hooks-effect.html) that passes a function for React to remember to run after rendering. This is where we use the previously declared mapRef to create the Leaflet Map based on our map specific config.

Line 54: **Reloads WFS Layers only for current zoom & location** - Another "useEffect" as above, but this time it's only running when the "mapRef" is changed in some way... it runs only on "WFS" layers, if they have been specified in a map Config. We should be using "WMS" layers going forward, so this function will potentially become unused.

Line 63: **Collection of functions that are called after the Leaflet Map has loaded, from useEffect() on line:35** - See "Layers" & "Controls" for what they do.

Line 73: `if (Map.HasMapClickFunction) { ...` runs another "useEffect", although I'm not 100% it's clearly something to do with clicking a map.

Line 90: `const onMapLoadZoomToLocation = async () => {` takes any "lat" & "lng" parameters in the url and sets the map view to this.

Line 98: Another "useEffect" to do with map loading and zooming to a location.

Line 110: Another "useEffect" that handles "WMS" Layers for popup information. Only runs on "WMS" Layers.

Line 117: Another "useEffect" that I think handles "WFS" popups, but I don't find it easy to read...

Line 149: Function taking a Lat & Lng from the above "WFS" popup handler

Line 157: Another "useEffect" that adds event listener of "popuphandler" for above "WFS" stuff... 

Line 163: `useLayoutEffect(() => { ...` is a [React import](https://reactjs.org/docs/hooks-reference.html#uselayouteffect) that waits for the Design System JavaScript to be loaded and then init() any Accordions.  The Layer Controls "box" uses Accordions for group hide/show effect..

Line 175: returns the `<div id="map" />` that the Leaflet.map('map', { ... ), from line 36, binds to by referencing the element id.


## Layers

Layers has 3 functions.

Line 4: **WMS - Popup**`const layersFeatureInfoPopup = async (e, layersWithPopup, map) => { ...` which is the new function for the newer "WMS" layers. Called from App.js line: 110. A classic for loop ( For IE support ), which loops through the layers and fetches information if the layer is visible ( line 20: `await getFeatureInfo(e.containerPoint, layer, bbox, x, y)` see Helpers for more detail ).  There is a potential for enhancement to this functionality to provide feedback to the user if they click near a feature, or if layers are there but "invisible" by either zoom or toggled off in the Layer Controls.

Line 47: `const setDynamicLayers = (DynamicData, DynamicLayerGroup, map) => { ...` which as the name suggests sets the layers to be used on the map. This is called from App.js line:63 ( group of functions for Layers & Controls ) & from line: 35 which creates the map. A classic for loop ( For IE support & readability ) which loops through the DynamicData ( Array of Layers from Map Config ), pulls the Leaflet.Layergroup layer from object that was the reduced array... checks if it's visible, checks if it's WMS ( as these layers are handled differently ), then loads the layer with current bbox dimensions, and adds it to the map, if visible by default ( which means it will be visible the first time it's loaded ), then visible from the Layers Control "box" being toggled off/on.

Line 69: `const reloadDynamicWFSLayers = (wfsLayers, DynamicLayerGroup, map) => { ...` Is only for the older "WFS" layers. This is called from App.js line: 54, the "useEffect" that filters for WFS layers only and runs this reload on 'moveend'.  Classic for loop, again for IEs sake, if it's visible swaps the layer for one that matches the current bbox dimensions ( line: 76 `swapLayers(layerGroup, layer.url, map.getBounds().toBBoxString(), layer.layerOptions)` see Helpers for more detail. ). 
