# Locating an IP address

This guide shows how to get the approximate location of an IP address with [`GET /ip-addresses/{ipAddress}/location`](/reference/geo-api.json/paths/~1ip-addresses~1{ipAddress}~1location/get), and what that location is good for.

## A first request

```http
GET /ip-addresses/193.190.253.1/location HTTP/1.1
Host: geo-api-test.publiq.be
Authorization: Bearer YOUR_ACCESS_TOKEN
```

```json
{
  "coordinates": { "latitude": 50.8466, "longitude": 4.3528 },
  "accuracyRadius": 20000
}
```

The response is a single [location](./terminology.md#location): its coordinates, and the `accuracyRadius` in metres around them in which the IP address is expected to be. Both IPv4 and IPv6 addresses work:

```http
GET /ip-addresses/2001:6a8:3c80::1/location HTTP/1.1
Host: geo-api-test.publiq.be
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## How precise it is

The location of an IP address is an estimate. It is usually the centre of the city or region the address is registered in, not the place where the device is, and it can be tens of kilometres off. For some addresses only the country is known, and you get the centre of that country. Mobile networks, company networks and VPNs make it less precise still.

`accuracyRadius` tells how rough the estimate is: a few kilometres when the city is known, a hundred kilometres or more (up to `1000000` metres) when only the country is. It is an expectation, not a guarantee, and it is absent when the accuracy is not known.

* **Check the radius.** Decide how rough is still useful to you. For a "near you" search, a location with a radius above 50 or 100 kilometres is better treated as unknown.
* **Use it as a first guess.** For example to show events near the end user before they chose a location themselves, or to centre a map.
* **Let the end user correct it.** Offer a way to pick another municipality or to share the location of the device.
* **Do not use it as an address.** It never identifies a street or a household, and it is not a good origin for [a route](./calculating-routes.md).

## Which IP address to pass

Pass the IP address of the end user as your server sees it. Behind a load balancer or a proxy, take it from the `X-Forwarded-For` or `Forwarded` header instead of the address of the connection.

These headers can contain a list of addresses, and every address that was not added by one of your own proxies can be set by the client. Read the list from right to left, take the first address that is not one of your own proxies, and pass that single address.

The Geo API does not look at the IP address your request comes from, because that is the address of your server.

> An IP address is personal data. Only pass it on to find a location for the end user it belongs to, and do not store it with the result longer than you need to.

## When no location is known

Not every IP address has a location. Private addresses (`192.168.1.1`, `10.0.0.1`), loopback addresses (`127.0.0.1`, `::1`) and some public ranges are unknown. The API then answers `404` with type `https://api.publiq.be/probs/url/not-found`:

```json
{
  "type": "https://api.publiq.be/probs/url/not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "No location is known for IP address 192.168.1.1"
}
```

Fall back to a default, for example the whole of Flanders and Brussels, or ask the end user for a location. A value that is not an IP address gives the same `404`, with a `detail` that says so.

## Attribution

The locations of IP addresses come from GeoLite2 data created by MaxMind, available from [https://www.maxmind.com](https://www.maxmind.com).
