Layers is where you specify what sources you are using for the map.
It is enough to just specify `osm` or `bing` if you're using the default basemap urls. However if you want to specialize or combine you can do so by indicating type and url format.

Layers is an array of
* `type` (osm, bing) `required`
* `urls` is an array of formatted urls, depending on the type of format used. `optional`
* `level` When printing many sources, this will allow to indicate what to put on top or at the bottom. The higher levels will be put over the smaller ones. `optional`
* `opacity` When combining many layers this will allow to see through different levels. `optional`

## Example
```ruby
map: {
  layers: [{ # Whatever layers you want to include. Currently only OSM and Bing are supported
    type: 'osm', # (osm, bing) to understand variable substitution and stitching toghether the final image
    urls: ['http://a.tile.thunderforest.com/transport/${z}/${x}/${y}.png'], # currently only one is being used, in the future it will load balance
    level: 1, # used to order the layer appearance
    opacity: 1.0 # in case you want the layer to have some transparency
  }]
}