# Endpoint

```
POST /_ah/api/api/v3/devices/6586428512796672/stats
```

# Description

This endpoint is used to report statistics for a device and ad every hour.

# Request payload

```
{
  "count": 4,
  "date": "2022-09-21T15:00:00.000Z",
  "publicationInfo": {
    "appId": "s~papirodev",
    "complete": true,
    "id": 5408340564508672,
    "kind": "PublicationInfo",
    "namespace": ""
  },
  "publicationPublishable": {
    "appId": "s~papirodev",
    "complete": true,
    "id": 4610459926528000,
    "kind": "Ad",
    "namespace": ""
  },
  "publicationPublishableName": "Mensaje Secretaria Independencia Patria 2022",
  "publicationPublisher": {
    "appId": "s~papirodev",
    "complete": true,
    "id": 5189771092819968,
    "kind": "Device",
    "namespace": ""
  },
  "publicationPublisherName": "Segeplan Pantalla 5",
  "publishable": {
    "appId": "s~papirodev",
    "complete": true,
    "id": 4610459926528000,
    "kind": "Ad",
    "namespace": ""
  },
  "publishableName": "Mensaje Secretaria Independencia Patria 2022",
  "publisher": {
    "appId": "s~papirodev",
    "complete": true,
    "id": 5189771092819968,
    "kind": "Device",
    "namespace": ""
  },
  "publisherName": "Segeplan Pantalla 5",
  "timestamp": "2022_09_264_09",
  "totalDuration": 383111,
  "uuid": "0a43d83e-1140-47c8-918f-7d7149db06b3"
}
```

## Parameters

* count (integer): The number of ads displayed during the reporting period.
* date (string): The date and time the statistics were recorded, in ISO 8601 format.
* publicationInfo, publicationPublishable, publishable (object): Information about the published ad, including appId, complete, id, kind, and namespace.
* publicationPublishableName, publishableName (string): The name of the published ad.
& publicationPublisher, publisher (object): Information about the device that published the ad, including appId, complete, id, kind, and namespace.
* publicationPublisherName, publisherName (string): The name of the device that published the ad.
* timestamp (string): A custom timestamp format representing the date and time the statistics were recorded.
* totalDuration (integer): The total duration of the ads displayed during the reporting period, in milliseconds.
* uuid (string): A unique identifier for the reported statistics.