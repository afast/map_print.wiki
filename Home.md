# Welcome to the `map_print` wiki!

Here we will cover the configuration for the several functionalities available in `map_print`.

## Purpose

The purpose of MapPrint is to provide a way to print maps from different sources to png or pdf. Not only base layers like bing or osm but also GeoJSON specified elements on the map. It also provides ways to create elements around the maps like placing images, texts, a scalebar or a legend!

## Usage

The usage is mainly to create a huge hash which contains all the information for the map, and generate it using that information.

This hash consists of some high level entries:

* [[Format|format]]
    Specify either `png` or `pdf`.
* [[PDF Options|pdf-options]]
    PDF Options are directly passed on to Prawn to generate the pdf document. See [here](http://prawnpdf.org/api-docs/2.0/Prawn/Document.html#initialize-instance_method) for more info. As of today these options include:

    * `:page_size` –
      One of the `PDF::Core::PageGeometry` sizes, e.g. LETTER, A4, LEGAL, etc. Defaults to LETTER
    * `:page_layout` –
      Either `:portrait` or `:landscape`. Defaults to `:portrait`
    * `:margin` –
      Sets the margin on all sides in points [0.5 inch]
      * `:left_margin` –
        Sets the left margin in points [0.5 inch]
      * `:right_margin` –
        Sets the right margin in points [0.5 inch]
      * `:top_margin` –
        Sets the top margin in points [0.5 inch]
      * `:bottom_margin` –
        Sets the bottom margin in points [0.5 inch]
    * `:skip_page_creation` –
      Creates a document without starting the first page [false]
    * `:compress` –
      Compresses content streams before rendering them [false]
    * `:background` –
      An image path to be used as background on all pages [nil]
    * `:background_scale` –
      Backgound image scale [1] [nil]
    * `:info` –
      Generic hash allowing for custom metadata properties [nil]
* [[PNG Options|png-options]]
* [[Map|map]]
  * [[Layers|layers]]
  * [[GeoJSON|geojson]]
* [[Scalebar|scalebar]]
* [[Legend|legend]]
* [[Images|images]]
* [[Texts|texts]]