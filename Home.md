# Welcome to the `map_print` wiki!

Here we will cover the configuration for the several functionalities available in `map_print`.

## Purpose

The purpose of MapPrint is to provide a way to print maps from different sources to png or pdf. Not only base layers like bing or osm but also GeoJSON specified elements on the map. It also provides ways to create elements around the maps like placing images, texts, a scalebar or a legend!

## Usage

The usage is mainly to create a huge hash which contains all the information for the map, and generate it using that information.

This hash consists of some high level entries:

* Format
* PDF Options
* PNG Options
* Map
  * Layers
  * GeoJSON
* Scalebar
* Legend
* Images
* Texts