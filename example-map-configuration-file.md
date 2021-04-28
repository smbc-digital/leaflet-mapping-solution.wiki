## Gullies example

```js
export default {
    Map: {
        StartingLatLng: [53.391067, -2.1197936],
        StartingZoom: 2,
        Class: ''
    },
    DynamicData: 
    [
        {
            key: 'Gullies',
            typeName: 'highway_assets:gully_faults_live',
            layerOptions: {
                onEachFeature: gulliesPopup,
                pointToLayer: (feature, latlng) => {
                    return Leaflet.circleMarker (latlng, gulliesStyle (feature))
                }
            }
        }
    ]
}
```

## Public Rights of Way example (No overrides required)
```js
export default {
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