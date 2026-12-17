# Errors

This page contains an overview of all error types inside the `https://api.publiq.be/probs/geo-api/` namespace that the Geo API can return.

> For more info about error handling on our APIs in general, see the dedicated [Errors](https://docs.publiq.be/docs/errors/d6a8ba3f3c186-introduction) space. The Geo API also returns the generic error types described there, for example `https://api.publiq.be/probs/url/not-found` when a query parameter is missing or invalid.

## location-not-found

* **Complete type:** `https://api.publiq.be/probs/geo-api/location-not-found`
* **Title**: `Location not found`
* **Status**: `400`

You asked for a route and gave the `origin`, the `destination` or a `via` point as text, but no location matched that text. The `detail` property tells you which parameter could not be resolved.

Check the spelling, add the municipality, or resolve the text yourself first with [`GET /coordinates`](/reference/geo-api.json/paths/~1coordinates/get) and let the user pick from the results.

Note that [`GET /coordinates`](/reference/geo-api.json/paths/~1coordinates/get) itself never returns this error: a query that matches nothing gives a `200` with an empty `member`.

## Other status codes

* `400` `https://api.publiq.be/probs/body/invalid-data`: the body of [`POST /ip-address-lookups`](/reference/geo-api.json/paths/~1ip-address-lookups/post) has no `ipAddress`, or its value is not an IPv4 or IPv6 address. The `schemaErrors` property points to the problem. A missing body gives `https://api.publiq.be/probs/body/missing`, a body that is not valid JSON `https://api.publiq.be/probs/body/invalid-syntax`. An IP address without a known location is not an error: it gives a `200` without a `location`.
* `401` `https://api.publiq.be/probs/auth/unauthorized`: the access token is missing, invalid or expired. See [Authentication](./authentication.md).
* `403` `https://api.publiq.be/probs/auth/forbidden`: the token is valid, but your client has no access to the Geo API.
* `404` `https://api.publiq.be/probs/url/not-found`: a required query parameter is missing, has an invalid value, or two parameters cannot be combined (for example `alternatives` with `via`). The `detail` names the parameter.
* `502` `about:blank`, title `Bad Gateway`: one of the sources behind the Geo API did not answer. Retry after a short delay.
* `500` `about:blank`, title `Internal Server Error`: something went wrong on our side. Contact the helpdesk if it keeps happening.
