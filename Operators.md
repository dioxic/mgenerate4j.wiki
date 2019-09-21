# Operators

## General

- [`$avg`](#avg): Calculates the average of the input array elements.
- [`$array`](#array): Creates an array of values.
- [`$bool`](#bool): Creates a random boolean value.
- [`$concat`](#array): Merges multiple arrays into a single array.
- [`$choose`](#choose): Chooses one element from an array of possible choices.
- [`$distinct`](#distinct): Returns the distinct set of the input array.
- [`$hash`](#hash): Returns the hash of the input.
- [`$inc`](#inc): Increments the input value.
- [`$join`](#join): Joins elements of an array to a string.
- [`$max`](#max): Returns the max value from an array of elements.
- [`$min`](#min): Returns the min value from an array of elements.
- [`$mod`](#mod): Returns the modulus of the input.
- [`$objectid`](#objectid): Returns MongoDB ObjectID.
- [`$pick`](#pick): Returns an element from an array.
- [`$pickset`](#pickset): Returns a subset of an array.
- [`$regex`](#regex): Returns a Regular Expression object.
- [`$uuid`](#uuid): Generates a random UUID.

## Time / Date

- [`$dt`](#dt): Returns a random date, optionally in a given range.
- [`$now`](#now): Returns the current date.
- [`$dayOfMonth`](#dayOfMonth): Day of month of input date.
- [`$dayOfWeek`](#dayOfWeek): Day of week of input date.
- [`$dayOfYear`](#dayOfYear): Day of year of input date.
- [`$epoch`](#epoch): Epoch of input date.
- [`$hour`](#hour): Hour of input date.
- [`$minute`](#minute): Minute of input date.
- [`$month`](#month): Month of input date.
- [`$second`](#second): Second of input date.
- [`$ts`](#ts): Creates a random timestamp.
- [`$year`](#year): Year of input date.

## Geospatial

- [`$coordinates`](#coordinates): Returns a pair of longitude/latitude coordinates.
- [`$point`](#point): Returns a GeoJSON Point.
- [`$linestring`](#linestring): Returns a GeoJSON LineString.
- [`$polygon`](#polygon): Returns a GeoJSON Polygon.

## Internet

- [`$domain`](#domain): Returns a random www domain name.
- [`$email`](#email): Returns a random email address.
- [`$ip`](#ip): Generates a random IPv4 address.
- [`$ipv6`](#ipv6): Generates a random IPv6 address.
- [`$macAdress`](#macAdress): Generates a random MAC address.
- [`$url`](#url): Generates a random URL.
- [`$username`](#username): Generates a random username.