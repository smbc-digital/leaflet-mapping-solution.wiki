## Default Configuration values

### Map Object - Must exist in the config even if no values are set

```
Map: {}
```

|  Property | Type  |  Required  | Default Value  | Description  |
|--------------------------|-------|-------|----------------|--------------|
|  Latitude |    float   |  ❌| 53.3915 |  The latitude co-ordinate the map is centred on for first load |
|  Longitude |    float   |  ❌| -2.125143 |  The longitude co-ordinate the map is centred on for first load |
|  StartingZoom |    int     |  ❌| 12 |  The zoom level of the map on first load (only values between 12 and 20 will be applied) |
|  EnableLocateControl |    bool     |  ❌| true |  Allow the user to find their current location on the map |
|  Class |    string     |  ❌| govuk-grid-column-full smbc-map__container |  Stockport Design System classes for use with the map **These should only be overridden if the map should not use Design System styling eg. currently DTS Frontend maps can only use styleguideV2** |
|  DisplayOS1250 |    bool     |  ❌| true |  Toggles the Ordnance Survey 1250 dynamic map layer |
|  OS1250MinZoom |    int     |  ❌| 19 |  The minimum zoom level for the Ordnance Survey 1250 dynamic map layer only |
|  DisplayBoundary |    bool     |  ❌| true |  Toggles the Stockport boundary static layer  |
|  EmbeddedInForm |    bool     |  ❌| false |  Specifies if the map is embedded within a form, This will capture the enter key on the search preventing the form from submitting  |
|  OnMapClick |    function    |  ❌ | undefined |  Specifies a function to run when a user clicks on the map. You are given access to the event and MapRef via the first/second paramter OnMapClick: async (mapRef, event) => ()  |
|  MapClickMinZoom |    int     |  ❌| 0 |  The minimum zoom level where map clicks are allowed. This is used in combination with the OnMapClick function above.  |
|  OnMapLoad |    function     |  ❌ | undefined |  Specifies a function to run when the map it initally loaded. You are given access to the MapRef via the first paramter OnMapLoad: async (mapRef) => ()  |
|  AllowZoomToLocationOnLoad |    bool|  ❌ | true |  If enabled will use query paramters lat/lng and zoom to move the map to a specific location on map load. Both lat and lng are required and zoom is optional. Zoom controls the zoom level which is to be set on movement to the given location. It defaults to **18** if not supplied. e.g. url.com/map?lat=53.3915&lng-2.125143&zoom=15  |
### Tiles Object

```
Tiles: {}
```

|  Property | Type  |  Required  | Default Value  | Description  |
|--------------------------|-------|-------|----------------|--------------|
|  Token |    string | ✔️ |  ❌  |  Sets the mapbox tile token |

### Dynamic/Static Array Object

```
DynamicData: [{}],
StaticData: [{}]
```

Default Dynamic/Static layer configuration values

|  Property | Type  |  Required  | Default Value  | Description  |
|--------------------------|-------|-------|----------------|--------------|
|  key |    string     | ✔️ |  ❌  |  The layer name as you want it to appear on the layer controls |
|  url |    string     | ✔️ |  ❌  |  The url of the geoserver map layer |
|  layerOptions |    {}     | ✔️ | ❌ |  Sets the options for a dynamic or static layer. The layer options are listed separately below |
|  displayInOverlay|    bool     | ❌ | true |  Includes a toggle in the layer overlays control to display or hide the layer |
|  visibleByDefault|    bool     | ❌ | true |  Displays the layer on first load |

Layer options values

|  Property | Type  |  Required  | Default Value  | Description  |
|--------------------------|-------|-------|----------------|--------------|
|  maxZoom |    int     | ❌ | 12 |  Sets the maximum zoom level for a dynamic or static layer |
|  minZoom |    int     | ❌ | ❌ |  Sets the minimum zoom level for a dynamic or static layer |
|  style |    {} or function     | ❌ | ❌ |  CSS styles for polylines/polygons |
|  onEachFeature |    function     | ❌ | ❌ |  Function for displaying popups. Can be set in the config file or imported from a Popups file |
|  pointToLayer |    function     | ❌ | ❌ |  Used to add markers such as circles to points on a layer |


### Default objects for the Ordnance Survey 1250 layers

```js
{
            key: 'os1250_line',
            url: 'http://spatial.stockport.gov.uk/geoserver/wms?',
            layerOptions: {
                maxZoom: 20,
                minZoom: 19,
                layers: 'base_maps:os1250_line',
                format: 'image/png',
                transparent: true
            },
            displayOverlay: false
        },
        {
            key: 'os1250_text',
            url: 'http://spatial.stockport.gov.uk/geoserver/wms?',
            layerOptions: {
                maxZoom: 20,
                minZoom: 19,
                layers: 'base_maps:os1250_text',
                format: 'image/png',
                transparent: true
            },
            displayOverlay: false
        }
```
