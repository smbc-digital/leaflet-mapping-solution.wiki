# Leaflet Mapping Solution

The Leaflet Mapping Solution consists of a base solution to render a Leaflet map which can be configured for each map type.

- [Default map configuration values](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/default-map-configuration-values)
- [Example map configuration file](https://github.com/smbc-digital/leaflet-mapping-solution/wiki/example-map-configuration-file)

# Local Env

You can override the Token used locally for the base map requests if you set an environment varibale called `LOCAL_BASEMAP_AUTH_TOKEN`

Local running requires the Environment Variable ```LOCAL_BASEMAP_AUTH_TOKEN``` to be set, this enable base map tiles to be pulled when using ```localhost``` addresses. The relevant value can be found in secrets or request from BI/GIS colleagues.

# How to run a specifc map locally

Running locally, specifiy which map to run by changing the value of ```solution``` in ```webpack.dev.config.js```, the value should be match the folder name of the map you want to view from the ```Configuration``` folder. For example

```
const solution = 'streetlighting'
```

# Open at specfic lat/lng

If you provide a `lat/lng` as a query paramter, on load, the map will start at those coordinates.
You can also supply `zoom` but this is not required.
```
?lat=53.3915&lng=-2.125143
?lat=53.3915&lng=-2.125143&zoom=15
```