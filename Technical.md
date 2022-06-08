**PENDING CONTENT**

 - [App.js](#app.js)

## App.js
Line:25 `const { Map, DynamicData, StaticData, LayerControlOptions } = Config` is bringing in the map specific objects after smushing with our default Configuration.ts file. Then passing them to the `Leaflet.map('map', ...`.

Line:26 `const mapRef = useRef()` is a [React import](https://reactjs.org/docs/hooks-reference.html#useref) which gives us the mutable ( changeable ) object of this... when we set the `.current` to a Leaflet Map, on line: 36.

Line 27: **Gets Layers as collection of Leaflet.FeatureGroup** - `const DynamicLayerGroup = DynamicData == undefined ? [] : DynamicData.reduce(...` This is about map "Layers". Using [JS Reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce). The reduce function takes an initial object and adds to it from an array, creating one object with keys that match the "keys" specified in the "Layer" ( DynamicData Array in a Map Config ).

Line 35: **Loads Leaflet Map** - `useEffect(() => { mapRef.Current - Leaflet.map(... })` is a [React import](https://reactjs.org/docs/hooks-effect.html) that passes a function for React to remember to run after rendering. This is where we use the previously declared mapRef to create the Leaflet Map based on our map specific config.

Line 54: **Reloads WFS Layers only for current zoom & location** - Another "useEffect" as above, but this time it's only running when the "mapRef" is changed in some way... it runs only on "WFS" layers, if they have been specified in a map Config. We should be using "WMS" layers going forward, so this function will potentially become unused.

Line 63: **Collection of functions that are called after the Leaflet Map has loaded, from useEffect() on line:35**
