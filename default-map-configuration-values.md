## Default Map configuration values

Map Object

```
Map: {}
```

|  Property | Type  | Default Value  | Description  |
|--------------------------|-------|----------------|--------------|
|  StartingLatLng |    float[]   | [53.3915, -2.125143] |  The co-ordinates the map is centred on for first load |
|  StartingZoom |    int     | 12 |  The zoom level of the map on first load |
|  EnableLocateControl |    bool     | true |  Allow the user to find their current location on the map |
|  Class |    string     | govuk-grid-column-full smbc-map__container |  Stockport Design System classes for use with the map **These should only be overridden if the map should not use Design System styling eg. currently DTS Frontend maps can only use styleguideV2** |
|  MapClickMinZoom |    int     | 0 |  The minimum zoom level where map clicks are allowed |
|  DisplayOS1250 |    bool     | true |  Toggles the Ordnance Survey 1250 dynamic map layer |
|  DisplayBoundary |    bool     | true |  Toggles the static Stockport boundary layer  |
|  EmbdeddedInMap |    bool     | false |  Specifies if the map is embedded within a form, This will capture the enter key on the search preventing the form from submitting  |

Tiles Object

```
Tiles: {}
```

|  Property | Type  | Default Value  | Description  |
|--------------------------|-------|----------------|--------------|
|  Token |    string |   |  Sets the mapbox tile token |

## Default OS1250 line & text layers Dynamic Data objects

Dynamic/Static Data Object

```
DynamicDaya: [],
StaticData: []
```

## Default Dynamic/Static layer configuration values

|  Property | Type  | Default Value  | Description  |
|--------------------------|-------|----------------|--------------|
|  MaxZoom |    int     | 2 |  Sets the maximum zoom level for a dynamic or static layer |
|  DisplayOverylay|    bool     | true |  **Not sure, check with Stephen** |
|  VisibleByDefault|    bool     | true |  Displays the layer on first load |
|  BaseUrl|    string     | `https://spatial.stockport.gov.uk/geoserver/wfs?service=WFS&version=1.1.0&request=GetFeature&typeName={typeName}&outputFormat=application/json&bbox={bbox},EPSG:4326&srsName=EPSG:4326` |  The base URL for fetching the data |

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
