## Notes

Created 2022-03-20 Last Modified 2022-03-09

The American spelling 'color' is used in the JavaScript  and styling code. Elsewhere 'colour' is used.


## Contents
1. [Introduction](#Introduction)
2. [Default Keys](#Default-keys)
3. [Custom Keys](#Custom-keys)
4. [Subkeys](#Sub-keys)
   1. [Area Keys](#Area-Keys)
   2. [Line Keys](#Line-Keys)
   3. [Point Keys](#Point-Keys)

## Introduction

![early-years](https://user-images.githubusercontent.com/19569720/157862554-b925aa7e-e358-4b40-ac8f-1241fe1074de.png)


Layers contain coloured area, lines and point features such as Green Belt, Flooding, Building and smaller items such as street lights and gritting bins. The aim of this work is to provide keys in the colour and shape of these features in the show layers next to the checkboxes that control the visibility of the layer. These improves the readability of the map.

## Default keys

By default the mapping application generates default keys. These are taken from the styles within Styles/index.js the configuration e.g.

```JavaScript
    const greenbeltStyle = {
    color: '#b3de69',
    weight: 2,
    opacity: 0,
    fillColor: '#b3de69',
    fillOpacity: 0.25
}
```

This will generate a svg colour key of:

```xml
<svg width="18" height="18"><title>Greenspace</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(85,255,85,0.4); stroke-width: 3px; fill:rgba(85,255,85,0.4)"></rect></svg>
```

This will appear in the browser in the la

![GreenspaceKey](https://user-images.githubusercontent.com/19569720/157659739-e18a03de-3e72-46c8-a820-5309b443d52f.png)

If there is a point to layer in the configuration it will generate a circle

```xml
<svg width="18" height="18"><title>Key: Council Owned Buildings</title><circle cx="9" cy="9" r="6" style="stroke:rgba(0,0,NaN,undefined); stroke-width: 3px; fill:rgba(21,134,58,1);"></circle></svg>
```

![councilbuildings](https://user-images.githubusercontent.com/19569720/157661240-7c73d475-39bf-43e0-b023-a9c06540ff03.png)

## Custom Keys

The following examples are taken from early-years.

Custom Keys can be also be used  These can either be ***svg*** images or raster images (***.png, ,gif***)

```JavaScript
const HVKey = '<img src="/Assets/KeyImages/blackline.png" alt= "Black Line" />'
```

HVKey is a png stored in the Assets folder

```JavasScript
{
            key: 'Health Visitor Areas',
            customKey: HVKey,
            url: 'https://spatial.stockport.gov.uk/geoserver/wfs?service=WFS&version=1.1.0&request=GetFeature&typeName=health:startwell_health_visitor_areas&outputFormat=application/json&bbox={0},EPSG:4326&srsName=EPSG:4326',
            layerOptions: {
                onEachFeature: HV_Popup,
                style: HVstyle
            },
            visibleByDefault: false
        },
```
It is set by adding the ***customKey*** in the layer configuration

```javascript
const Star = 
`<svg
width="18"
height="18"
viewBox="0 0 4.7625 4.7625001"
version="1.1"
id="svg8" >
<defs
  id="defs2" />
<g
  id="layer1"
  transform="translate(0,-292.23747)">
 <path
    style="fill:#ddff55"
    id="path30"
    d="M 6.0000001,3 7.4694631,5.9774575 10.755283,6.4549152 8.3776413,8.7725425 8.9389262,12.045085 6,10.5 3.0610736,12.045085 3.6223587,8.7725425 1.2447175,6.4549149 4.5305369,5.9774575 Z"
    transform="matrix(0.44703536,0,0,0.52982605,-0.29184939,290.61817)" />
</g>
</svg>`
```
Here the the custom key is an SVG star and is set in the customKey.

![customKeys](https://user-images.githubusercontent.com/19569720/157700909-20b2dbe7-693c-4f79-a0c4-8db1cf63cc18.png)

Custom Keys where Health Visitor Areas is a .PNG, Early Years providers is the star SVG image shown above.

## Sub Keys

Subkeys are specified in the layer configuration 

### Area Keys

```JavaScript
 {
            key: 'Family Education Clusters',
            subKey: FECKey,
            url: 'https://spatial.stockport.gov.uk/geoserver/wfs?service=WFS&version=1.1.0&request=GetFeature&typeName=political:family_edu_cluster&outputFormat=application/json&bbox={0},EPSG:4326&srsName=EPSG:4326',
            layerOptions: {
                onEachFeature: FEC_Popup,
                style: FECstyle,
                areaColors: Committees
            },
            visibleByDefault: true
        },
```

The subKey is again specified in index.js the KeyImages folder:

```JavaScript
const FECKey = () => {
    return generateAreaKeys(Committees)
}
```

The dictionary of Committees is stored in index.js the Styles folder.

```JavaScript
const Committees = {
    'Heatons and Reddish' : '#ffff00',
    'Marple' :  '#ffaf5f',
    'Offerton, Great Moor, HG' :  '#55ff55',
    'Werneth and Brinnington' : '#3255ff',
    'Bramhall' : '#c88cff',
    'Cheadle' : '#d70000',
    'Edgeley' : '#15ebf6'    
}
```

From this**generateAreKeys** generates a dictionary of keys and SVG rectangles:

```JavaScript
{
'Corporate' :'<svg width="18" height="18"><title>Corporate</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(255,255,0,0.4); stroke-width: 3px; fill:rgba(255,255,0,0.4)"></rect></svg>'
'Education' :'<svg width="18" height="18"><title>Education</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(255,175,95,0.4); stroke-width: 3px; fill:rgba(255,175,95,0.4)"></rect></svg>'
'Greenspace' :'<svg width="18" height="18"><title>Greenspace</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(85,255,85,0.4); stroke-width: 3px; fill:rgba(85,255,85,0.4)"></rect></svg>'
'Highways' :'<svg width="18" height="18"><title>Highways</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(50,85,255,0.4); stroke-width: 3px; fill:rgba(50,85,255,0.4)"></rect></svg>'
'Social Services' :'<svg width="18" height="18"><title>Social Services</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(200,140,255,0.4); stroke-width: 3px; fill:rgba(200,140,255,0.4)"></rect></svg>'
'Stockport Homes' : '<svg width="18" height="18"><title>Stockport Homes</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(215,0,0,0.4); stroke-width: 3px; fill:rgba(215,0,0,0.4)"></rect></svg>'
'Strategic Housin' : '<svg width="18" height="18"><title>Strategic Housing</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(21,235,246,0.4); stroke-width: 3px; fill:rgba(21,235,246,0.4)"></rect></svg>'
'Not Assigned' : '<svg width="18" height="18"><title>Not Assigned</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(0,0,0,0.4); stroke-width: 3px; fill:rgba(0,0,0,0.4)"></rect></svg>'
'Other':'<svg width="18" height="18"><title>Other</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(0,0,0,0.4); stroke-width: 3px; fill:rgba(0,0,0,0.4)"></rect></svg>'
}
```
which is rendered as follows:

```html
<div class="smbc-control-layers__layer">
<input class="smbc-control-layers__selector" checked="" id="Council Owned Land" type="checkbox">
<span class="smbc-control-layers__key" style="padding: 0px 5px;"></span><label class="" for="Council Owned Land">Council Owned Land</label><div class="smbc-control-layers__subKey" style="display: flex;">
<span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;">
<svg width="18" height="18"><title>Corporate</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(255,255,0,0.4); stroke-width: 3px; fill:rgba(255,255,0,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Corporate</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Education</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(255,175,95,0.4); stroke-width: 3px; fill:rgba(255,175,95,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Education</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Greenspace</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(85,255,85,0.4); stroke-width: 3px; fill:rgba(85,255,85,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Greenspace</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Highways</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(50,85,255,0.4); stroke-width: 3px; fill:rgba(50,85,255,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Highways</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Social Services</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(200,140,255,0.4); stroke-width: 3px; fill:rgba(200,140,255,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Social Services</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Stockport Homes</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(215,0,0,0.4); stroke-width: 3px; fill:rgba(215,0,0,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Stockport Homes</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Strategic Housing</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(21,235,246,0.4); stroke-width: 3px; fill:rgba(21,235,246,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Strategic Housing</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Not Assigned</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(0,0,0,0.4); stroke-width: 3px; fill:rgba(0,0,0,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Not Assigned</label></div>
<div class="smbc-control-layers__subKey" style="display: flex;"><span class="smbc-control-layers__key" style="flex: 1 1 0%; padding: 0px 5px 0px 27px;"><svg width="18" height="18"><title>Other</title><rect x="2" y="2" width="14" height="14" style="stroke:rgba(0,0,0,0.4); stroke-width: 3px; fill:rgba(0,0,0,0.4)"></rect></svg></span><label class="" style="flex: 5 1 0%; margin: 0px 0px 0px -8px;">Other</label></div>
</div>
```


![Commuttes Keys](https://user-images.githubusercontent.com/19569720/157665637-8936603f-27a6-49a5-b8b3-bc29a0f3f81e.png)

### Line Keys

Line Sub Keys can also be used when one has line markers in layers. This is an example from ***gritting***

```javascript
const GBKey = () => {
    return generateLineKeys(gritBoxColors)
}
```

As with area keys on specified the subKey in the layer configuration.

```javascript

{
            key: 'Gritting Routes',
            subKey: GRKey,
            url: 'https://spatial.stockport.gov.uk/geoserver/wfs?service=WFS&version=1.1.0&request=GetFeature&typeName=highway_assets:gritting_routes&outputFormat=application/json&bbox={0},EPSG:4326&srsName=EPSG:4326',
            layerOptions: {
                onEachFeature: grittingroutesPopup,
                maxZoom: 10,
                style: grittingroutesStyle
            },

        },
```

gritiingRouteColors are defined in the Styles/index.js

```javascript
const grittingRouteColors = {
     'Trailer' : '#ffff99',
     'Supervisor' : '#6a3d9a',
     'Primary' : '#e31a1c',
     'Other' : '#33a02c'        
}
```
![circleKeys](https://user-images.githubusercontent.com/19569720/157687853-4254a566-07dc-4aaa-94e5-f4686d877757.png)

### Point Keys
Point Sub Keys can also be used when one has point markers in layers. This is an example from **gritting**

```javascript
const GBKey = () => {
    return generatePointKeys(gritBoxColors)
}
```

The colours are stored in **./Styleindex.js**.

```javascript
const gritBoxColors ={
        'highway': '#ff7f00',
        'car park': '#3f007d'
    }

```

The keys are displayed as follows:

![circleKeys](https://user-images.githubusercontent.com/19569720/157691056-656c9bcd-5e4b-4653-ac96-0468edfc7605.png)


