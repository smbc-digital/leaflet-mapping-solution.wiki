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

## Land Ownership example
```js
export default {
    Map: {
        StartingZoom: 17,
        EnableLocateControl: false
    },
    DynamicData: 
    [
        {
            key: 'Leases',
            typeName: 'land_ownership:leases',
            layerOptions: {
                onEachFeature: Leases_Popup,
                style: Leasesstyle
            }
        },       
        {
            key: 'Council Owned Land',
            typeName: 'land_ownership:council_owned_land',
            layerOptions: {
                onEachFeature: Land_Ownership_Popup,
                style: LandOwnershipstyle
            }
        },
        {
            key: 'Council Owned Buildings',
            typeName: 'land_ownership:smbc_buildings',
            layerOptions: {
                onEachFeature: Assets_Popup,
                maxZoom: 9,
                pointToLayer: (feature, latlng) => {
                    return Leaflet.circleMarker(latlng, {
                        radius: 8,
                        fillColor: '#15863a',
                        color: '#000',
                        weight: 1,
                        fillOpacity: 1
                    })
                },
            }
        },
        {
            key: 'os1250_line',
            layerOptions: {
                minZoom: 19
            }
        },
        {
            key: 'os1250_text',
            layerOptions: {
                minZoom: 19
            }
        }
    ]
}
```