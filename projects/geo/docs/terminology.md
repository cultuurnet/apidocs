# Terminology

## Coordinates

A point on the earth as `latitude` and `longitude` in decimal degrees (WGS 84, the system used by GPS, OpenStreetMap and Google Maps). The Geo API uses the same `coordinates` object as the `geo` property of places in UiTdatabank:

```json
{
  "latitude": 51.0425,
  "longitude": 3.7268
}
```

In query parameters, coordinates are written as one string: `latitude,longitude`, for example `51.0425,3.7268`.

> GeoJSON reverses the order: `[longitude, latitude]`. The `geometry` of a route is GeoJSON and follows that order, as every map library expects.

## Location

What `GET /coordinates` returns: a point that matched your text, as `coordinates`. Nothing else for now; descriptive properties such as a name or address may be added later.

An [IP address lookup](#ip-address-lookup) contains a location too: the approximate location of an IP address, usually the centre of a city or region.

A location is not a UiTdatabank place. It has no id, because it comes from several sources. When you need the UiTdatabank place itself, search it in the [Search API](https://docs.publiq.be/docs/uitdatabank/search-api/introduction) with the coordinates you got.

## IP address lookup

What `POST /ip-address-lookups` returns: the IP address you sent and its approximate `location`. That location has, next to its `coordinates`, an `accuracyRadius` in metres that tells how rough it is. A lookup is not stored: it has no id and you cannot retrieve it again. See [locating an IP address](./locating-an-ip-address.md).

## Route

What `GET /routes` returns: one way to travel from the origin to the destination with a given means of transport (`mode`). A route has a total `distance` in metres, a `geometry` (its shape) and `bounds` (the area it covers).

## Waypoint

A point the route passes through: the origin, each via point, and the destination. The response lists the waypoints as locations (coordinates), resolved from the text or coordinates you passed, so you can check which points the route was calculated between.

The waypoints are only the points you route between. The `geometry` is the full line along the roads, for drawing the route on a map. Every route has its own geometry, but all routes share the same waypoints.

## Bounds

A rectangle on the map, given by its `southWest` and `northEast` corners:

```json
{
  "southWest": { "latitude": 51.038, "longitude": 3.71785 },
  "northEast": { "latitude": 51.0581, "longitude": 3.73395 }
}
```

The `bounds` of a route are the extent of its geometry, enlarged by `boundsPadding` metres on every side when you pass that parameter. Use it to fit a map, or with some padding as the `bounds` filter of UiTdatabank's Search API to find events within walking distance of the route.

## Mode

The means of transport a route is calculated for: `car`, `bicycle` or `pedestrian`. The mode changes which roads are used.
