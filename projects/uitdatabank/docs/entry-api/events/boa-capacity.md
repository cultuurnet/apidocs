# Declaring BOA capacity

For [BOA events](./create-boa.md) (buitenschoolse opvang en activiteiten), you can declare how many attendees the activity can take in. This capacity is used for BOA reporting, which only takes events with `childrenOnly` set to `true` into account. You can declare it for every event, regardless of its calendar type.

In this guide you will learn how to declare, read and remove the BOA capacity of an event via Entry API.

The capacity endpoints are grouped under `/events/{eventId}/boa-capacity`, with one path per measure. For now, the only measure is the [maximum daily capacity](#declaring-the-maximum-daily-capacity) at `/boa-capacity/max-daily`.

Before getting started, we recommend that you have read the following guides:

* [Creating a BOA event](./create-boa.md)
* [Updating an event](./update.md)

## Permissions

The capacity is commercially sensitive, so it is kept apart from the event. It is never part of the event JSON, Search API or any other public output.

Only callers that can [edit the event](./update.md) can read, declare or remove its capacity.

## Declaring the maximum daily capacity

The maximum daily capacity is the maximum number of attendees on a single day of the event. Declare it with [`PUT /events/{eventId}/boa-capacity/max-daily`](/reference/entry.json/paths/~1events~1{eventId}~1boa-capacity~1max-daily/put).

When the capacity is limited, give its `maximum`, a whole number of at least `1`:

```json
{
  "type": "limited",
  "maximum": 30
}
```

When there is no maximum, leave `maximum` out:

```json
{
  "type": "unlimited"
}
```

Sending a `maximum` with an `unlimited` capacity returns a `400` error.

Each declaration replaces the one before.

## Reading and removing the maximum daily capacity

[`GET /events/{eventId}/boa-capacity/max-daily`](/reference/entry.json/paths/~1events~1{eventId}~1boa-capacity~1max-daily/get) returns the declared capacity, in the same format as you declared it. When nothing has been declared, the capacity is unknown and the response is `404 Not Found`. Its `detail` tells this apart from an event that does not exist.

[`DELETE /events/{eventId}/boa-capacity/max-daily`](/reference/entry.json/paths/~1events~1{eventId}~1boa-capacity~1max-daily/delete) removes the declaration, so the capacity is unknown again.

## When the event changes

The capacity can only be declared via the endpoints above, not via [`POST /events`](/reference/entry.json/paths/~1events/post) or [`PUT /events/{eventId}`](/reference/entry.json/paths/~1events~1{eventId}/put). You can declare it at any time, also after the event has taken place, and it stays declared when the event changes:

* Updating the event, including replacing it via [`PUT /events/{eventId}`](/reference/entry.json/paths/~1events~1{eventId}/put) or changing its calendar, keeps the declared capacity.
* Copying the event via [`POST /events/{eventId}/copies`](/reference/entry.json/paths/~1events~1{eventId}~1copies/post) does not copy the capacity. Declare it again on the copy if needed.
* Once the event is deleted, all endpoints above return `404 Not Found` for it.

## Related guides

* [Creating a BOA event](./create-boa.md)
* [Updating an event](./update.md)
