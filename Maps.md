## How a page loads a map

Maps are almost entirely driving by javascript, which is stored in `MediaWiki:Common.js` and built from https://github.com/RopeWiki/commonjs/tree/master/commonjs/lib/map

Any map requiring a page needs to place a `<div id="mapbox">` element in the DOM.

There's generally two types of map page:
  1. Canyon Pages: Single canyon with marker + KML tracks
  2. Region Pages: Multiple canyons loaded from semantic query

All canyon metadata is wiki-native (stored in page properties), while geographic detail (paths/waypoints) lives in uploaded KML files.

The backend code communicates a number of map related information via the use of the hidden elements in the DOM, which javascript then reads. This are normally placed by Mediawiki Template, e.g. [Template:KMLMapDisplay](https://ropewiki.attack-kitten.com/Template:KMLMapDisplay/edit).

  - `#kmlmarker`: Canyon location (main marker with green star icon)
  - `#kmlmarkershuttle`: Shuttle parking location (S icon)
  - `#kmlmarkerparking`: Parking location (P icon)
  - `#kmlfilep`: KML file URL for tracks/routes (loads via loadKMLToEditableGroup())
  - `#kmllistquery`: SMW query for region maps (loads multiple canyons via API)


## KML vs GPX

KML files are used to store track data because of the extra metadata they can provide.


## Map Tile Service

### External layers
Leaflet layers configuration: https://github.com/RopeWiki/commonjs/blob/master/commonjs/lib/map/leaflet_layers.js

`Thunderforest Outdoors` was chosen as the default layer due to superior presentation of Outdoors related information. Other layers have been provided at the request of users, or as a fallback.

The leaftlet method `Thunderforest_Outdoors_Cached` proxies request via a CloudFlare worker which helps cache requests and reduce API usage. (TODO: this worker is currently in Coops' account as the principle Ropewiki account didn't allow for the creation of workers).


### Self-hosted layers

In addition to the public map layers, a tile server is also runs locally.

This was developed in response to a public lands crisis, and had the goal of highlighting areas at risk of sell-off. The dataset was provided by the Outdoor Alliance. Future use-cases will likely occur.