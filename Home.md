The Leaflet Mapping Solution is a client-side application, built in React.js, which sits between a [GeoServer](https://geoserver.org/) and [Leaflet.js](https://leafletjs.com/index.html). It consists of a base solution to render a map, which can be configured. Each map is a "config" folder stored in the [Configuration](https://github.com/smbc-digital/leaflet-mapping-solution/tree/master/Configuration) folder, within the repository, which gets bundled through WebPack and deployed to each individual map's S3 bucket through GitHub Actions.

- See [README.md](https://github.com/smbc-digital/leaflet-mapping-solution#readme) for how to use/launch locally

### Contents
- [Create a Map](#create-a-map)
- [Open map at Lat/Lng](#open-map-at-specific-latitudelongitude)


## Create a map
1) Add ./Configuration/**example-map** folder to the solution _( where **example-map** is the name of your new map that will resolve to that url )_
2) Add ./Configuration/example-map/**index.js** file to that map folder. As a minimum map, the index.js file must have a default JavaScript object being exported. eg.

```
export default {
  Map: {},
  Tiles: { Token: 'see README for info on getting the token you need ' },
  DynamicData: [
    {
      key: "My New Layer",
      url: "https://my.geoserver.location?queryForSpecificMap",
      layerOptions: {
        style: 'and other things, see other sections for "how to" '
      }
    }
  ]
}
```
Read more at:
- [Default map configuration values](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/Map-Configuration-(-Default-Values-))
- [Example map configuration file](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/Map-Configuration-(-examples-))


## Open map at specific latitude/longitude

If you provide a `lat/lng` as a query parameter, the map will load at those coordinates.
```
https://maps.stockport.gov.uk/example-map?lat=53.391&lng=-2.125
```