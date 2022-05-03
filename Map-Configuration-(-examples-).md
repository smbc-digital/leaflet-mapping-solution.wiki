## Heavily overridden example

```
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
      displayOverlay: false,
      visibleByDefault: false,
      layerOptions: {
        onEachFeature: gulliesPopup,
        maxZoom: 12,
        pointToLayer: (feature, latlng) => {
          return Leaflet.circleMarker (latlng, gulliesStyle (feature))
        },
        key: {
          type: 'array',
          graphic: [
            { text: 'Title 1', style: 'fill:#ffff00;fill-opacity:0.5;' },
            { text: 'Title 2', style: 'fill:#ffaf5f;fill-opacity:0.5;' },
            { text: 'Title 3', style: 'fill:#15ebf6;fill-opacity:0.5;' }
          ]
        }
      }
    }
  ]
}
```

## Public Rights of Way example (No overrides required)
```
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