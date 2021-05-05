## Heavily overridden example

```js
export default {
    Map: {
        Latitude: 53.39205825732247,
        Longitude: -2.1383008755576998,
        StartingZoom: 2,
        Class: '',
        EnableLocateControl: false,
        MapClickMinZoon: 12,
        DisplayBoundary: false
    },
    Tiles: {
         Token: 'token'
    },
    DynamicData: 
    [
        {
            key: 'Gullies',
            typeName: 'highway_assets:gully_faults_live',
            layerOptions: {
                onEachFeature: gulliesPopup,
                maxZoom: 12,
                pointToLayer: (feature, latlng) => {
                    return Leaflet.circleMarker (latlng, gulliesStyle (feature))
                },
            displayOverlay: false,
            visibleByDefault: false
            }
        },
        {
            key: 'os1250_line',
            layerOptions: {
                minZoom: 18
            }
        },
        {
            key: 'os1250_text',
            layerOptions: {
                minZoom: 18
            }
        }
    ]
}
```

## Public Rights of Way example (No overrides required)
```js
export default {
    Map: {},
    Tiles: {
        Token: 'token'
    },
    DynamicData: 
    [
        {
            key: 'Public Rights of Way',
            typeName: 'highways:public_rights_of_way',
            layerOptions: {
                onEachFeature: prowPopup,
                style: prowStyle
            }
        }
    ]
}
```