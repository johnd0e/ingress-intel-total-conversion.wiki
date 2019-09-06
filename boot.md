### Source

[artifact.js](../blob/master/code/boot.js)

### API
`window.mapDataRequest` ([[map_data_request]])

`urlPortalLL`

`urlPortal`

`window.iitcLoaded`

`window.setupTooltips`

`window.oms` (`OverlappingMarkerSpiderfier`)

`window.registerMarkerForOMS`

`window.map` (`L.Map`)

`window.layerChooser` (`L.Control.Layers`)
- `layerChooser.getLayers()`
- `layerChooser.showLayer()`
- `layerChooser._layers`

`L.Icon.Default`
`L.DivIcon.ColoredSvg`

### API (external)

`window.L` = `Leaflet`

`oms` (`OverlappingMarkerSpiderfier`)

`L.Geodesic`

`Leaflet.GoogleMutant`

`autolink`


`window.$` = `jquery`

`jquery-ui`

`taphold`

`jquery.qrcode`

### Used in code

`window.setupPlayerStat`

`window.bootPlugins`

### Internal

`window.setupLargeImagePreview`

`window.setupLayerChooserSelectOne`

`window.setupLayerChooserStatusRecorder`

`window.setupStyles`

`window.setupIcons`

`window.setupMap`

`window.setMapBaseLayer`

`window.setupSidebarToggle`

`window.tooltipClearerHasBeenSetup`

`window.setupTaphold`

`window.setupQRLoadLib`

`window.setupLayerChooserApi`

`window.extendLeaflet`

`window.setupOMS`

### Related
`window.setupStyles` can be overridden in [[smartphone]]

[[utils_misc]]
[[location]]
[[request_handling]]
[[idle]]
[[map_data_request]]
[[debugging]]
[[smartphone]]
[[extract_niantic_parameters]]
[[dialog]]
[[map_data_calc_tools]]
[[hooks]]