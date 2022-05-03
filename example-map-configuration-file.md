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
        DisplayBoundary: false,
        OS1250MinZoom: 18,
        EmbeddedInMap: true,
        OnMapClick: async (mapRef, event) => (
          console.log('do some stuff when a user clicks on the map')
        ),
        MapClickMinZoom: 10,
        OnMapLoad: async (mapRef) => (
          console.log('do some stuff on inital map load')
        )   
    },
    Tiles: {
         Token: 'token'
    },
    LayerControlOptions: {
      keyGraphic: true,
      groupCheckboxes: true
    },
    DynamicData: 
    [
        {
            key: 'Gullies',
            url: 'https://something',
            layerOptions: {
                onEachFeature: gulliesPopup,
                maxZoom: 12,
                pointToLayer: (feature, latlng) => {
                    return Leaflet.circleMarker (latlng, gulliesStyle (feature))
                },
            displayOverlay: false,
            visibleByDefault: false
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
            url: 'https://something',
            layerOptions: {
                onEachFeature: prowPopup,
                style: prowStyle
            }
        }
    ]
}
```