# API Documentation

## GET /campaigns/{campaignId}/stats

### Summary
Retrieves statistics for a given campaign within a specific date range and/or item range.

### URL
https://papirodev.appspot.com/_ah/api/api/v3/campaigns/{campaignId}/stats

### Path Parameters
* campaignId (required): The ID of the campaign you want to retrieve stats for.

### Query Parameters
* startDate (optional): The start date for the stats you want to retrieve, in UTC ISO 8601 format. If not provided, it will default to * * yesterday's date.

* endDate (optional): The end date for the stats you want to retrieve, in UTC ISO 8601 format. If not provided, it will default to today's date.
* startIndex (optional): The starting index for the stats you want to retrieve. If not provided, the API will return stats from the start.
* endIndex (optional): The ending index for the stats you want to retrieve. If not provided, the API will return stats up to the end.

### Request Headers
* Content-Type: application/json
* x-api-key: Authorization key provided by Adstter

### Response
The endpoint will return a JSON array of stat objects, each with the following fields:

* id: The unique ID of the statistic.
* publishable: The key of the publishable associated with the stat.
* publisher: The key of the publisher associated with the stat.
* publicationPublishable: The key of the publication publishable associated with the stat.
* publicationPublisher: The key of the publication publisher associated with the stat.
* publicationKey: The key of the publication associated with the stat.
* publicationInfo: The information of the publication associated with the stat.
* timestamp: The timestamp when the stat was recorded.
* date: The date when the stat was recorded.
* count: The count of the stat.
* totalDuration: The total duration of the stat.
* publishableName: The name of the publishable associated with the stat.
* publisherName: The name of the publisher associated with the stat.
* publicationPublishableName: The name of the publication publishable associated with the stat.
* publicationPublisherName: The name of the publication publisher associated with the stat.
* uuid: The UUID of the statistic.
### Error Response
In case of an error, you will receive a standard HTTP error code along with the error message in the response.

### Example Request

```curl
curl -X GET "https://papirodev.appspot.com/_ah/api/api/v3/campaigns/12345/stats?startDate=2023-01-01T00:00:00Z&endDate=2023-01-31T23:59:59Z&startIndex=0&endIndex=10"
```
[
  {
    "id": "1234",
    "publishable": "key1",
    "publisher": "key2",
    "publicationPublishable": "key3",
    "publicationPublisher": "key4",
    "publicationKey": "key5",
    "publicationInfo": "key6",
    "timestamp": "2023-01-01T12:34:56Z",
    "date": "2023-01-01",
    "count": 10,
    "totalDuration": 600,
    "publishableName": "Publishable 1",
    "publisherName": "Publisher 1",
    "publicationPublishableName": "Publication Publishable 1",
    "publicationPublisherName": "Publication Publisher 1",
    "uuid": "uuid-1234-5678-91011"
  },
  {
    ...
  }
]
```

### Example Response

```json

```