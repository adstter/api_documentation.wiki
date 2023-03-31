# Get Ads

## Endpoint

```
GET /_ah/api/api/v3/devices/:deviceCode
```

`:deviceCode` is Adstter's device id or matchingKey

### Authorization

In order to get access to Adstter's API you need to generate an API key and add the header param `x-api-key`

## Response Payload

This documentation covers a response payload containing data about ads and their properties.

### Response Payload Structure

The response payload consists of a JSON object with the following properties:

* ads (Array): An array of ad objects, each containing details about an individual ad.
* code (String): The code of the ad publisher.
* lastUpdate (String): The last update timestamp in ISO 8601 format.
* serverDate (String): The server date timestamp in ISO 8601 format.
* crons (Array): An array of cron expressions specifying the device schedule, this can be useful to turn on or off the device.
* regions (Array): An array of region objects, containing details about regions and their associated ads.

### Ad Object

Each ad object contains the following properties:

* id (String): The unique identifier of the ad.
* thumbnail (String): The URL of the ad thumbnail.
* title (String): The title of the ad.
* description (String): The description of the ad.
* adType (String): The type of the ad (e.g., "ADVERTISING", "EDITORIAL").
* presentations (Array): An array of presentation objects associated with the ad.
* conditions (Array): An array of condition objects specifying when the ad should be displayed.
* startDate (String): The start date of the ad campaign in ISO 8601 format.
* endDate (String): The end date of the ad campaign in ISO 8601 format.
* version (Number): The version number of the ad.
* duration (Number): The duration of the ad in seconds.
* positionInLoop (String): The position of the ad within the ad loop.
* type (String): The type of the ad object (e.g., "MEDIA").
* publishable (Object): An object containing details about the ad's publishable properties.
* publisher (Object): An object containing details about the ad's publisher.
* publicationPublisher (Object): An object containing details about the ad's publication publisher.
* publicationPublishable (Object): An object containing details about the ad's publication publishable properties.
* publisherName (String): The name of the ad publisher.
* publishableName (String): The name of the ad's publishable property.
* publicationPublisherName (String): The name of the ad's publication publisher.
* publicationPublishableName (String): The name of the ad's publication publishable property.
* publicationKey (String): The unique identifier of the ad's publication.
* publicationInfo (Object): An object containing details about the ad's publication information.

### Presentation Object

Each presentation object contains the following properties:

* id (String): The unique identifier of the presentation.
* title (String): The title of the presentation.
* description (String): The description of the presentation.
* type (String): The type of the presentation (e.g., "VIDEO", "IMAGEN").
* special (Boolean): Whether the presentation is special or not.
* principal (Boolean): Whether the presentation is the principal presentation or not.
* duration (Number): The duration of the presentation in seconds.
* thumbnail (String): The URL of the presentation's thumbnail.
* fullview (String): The URL of the full view of the presentation.
* extension (String): The file extension of the presentation (e.g., "mp4", "jpg").

### Condition Object
Each condition object contains the following properties:

* type (String): The type of the condition (e.g., "DATE_TIME").
* startDate (String, optional): The start date of the condition in ISO 8601 format.
* endDate (String, optional): The end date of the condition in ISO 8601 format.
* crons (Array, optional): An array of cron expressions specifying when the ad should be displayed.

Below are some examples of the conditions that can be used to control when and where specific ad campaigns are displayed within a digital signage system.

**Example 1**
```
 "conditions": [
                {
                    "type": "DATE_TIME",
                    "startDate": "2023-03-31T06:00:00.000Z",
                    "endDate": "2023-04-02T05:59:59.000Z"
                }
            ]
```

In this example, the ad campaign's conditions are based on a specific date range. The startDate and endDate fields define the time window when the ad should be displayed.

The ad will be displayed:

From March 31, 2023, at 6:00 AM UTC
Until April 2, 2023, at 5:59:59 AM UTC


**Example 2**
```
{
...
"conditions": [
                {
                    "type": "DATE_TIME",
                    "crons": [
                        "* 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23 * * 0",
                        "* 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23 * * 2",
                        "* 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23 * * 4",
                        "* 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23 * * 6"
                    ]
                }] 
...
}
```
In this example, the ad campaign's conditions are based on specific times and days of the week. The crons array contains cron expressions for the ad display times.

The ad will be displayed on:

Sundays (0), Tuesdays (2), Thursdays (4), and Saturdays (6)
At every hour of the day (0-23)
No additional restrictions are set, so the ad will be displayed according to the specified crons.

**Example 3**
```
{
...
"conditions": [
                {
                    "type": "DATE_TIME",
                    "crons": [
                        "* 16,17,18,19 * * 0",
                        "* 16,17,18,19 * * 1",
                        "* 16,17,18,19 * * 2",
                        "* 16,17,18,19 * * 3",
                        "* 16,17,18,19 * * 4",
                        "* 16,17,18,19 * * 5",
                        "* 16,17,18,19 * * 6"
                    ]
                }
 ]
...
```
In this example, the ad campaign's conditions are based on specific times and days of the week. The crons array contains cron expressions for the ad display times.

The ad will be displayed on:

Every day of the week (0-6)
Between 4 PM (16) and 7 PM (19)
No additional restrictions are set, so the ad will be displayed according to the specified crons.

**Example 4**

```
conditions": [
  {
    "type": "DATE_TIME",
    "startDate": "2023-03-31T06:00:00.000Z",
    "endDate": "2023-04-02T05:59:59.000Z",
     "crons": [
                        "* 16,17,18,19 * * 0",
                        "* 16,17,18,19 * * 1",
                        "* 16,17,18,19 * * 2",
                        "* 16,17,18,19 * * 3",
                        "* 16,17,18,19 * * 4",
                        "* 16,17,18,19 * * 5",
                        "* 16,17,18,19 * * 6"
                    ]
  }
]
```
In this example, the ad campaign's conditions are based on a specific date range and specific times and days of the week. The startDate and endDate fields define the time window when the ad should be displayed, while the crons array contains cron expressions for the ad display times.

The ad will be displayed:

From March 31, 2023, at 6:00 AM UTC
Until April 2, 2023, at 5:59:59 AM UTC
Every day of the week (0-6)
Between 4 PM (16) and 7 PM (19)
No additional restrictions are set, so the ad will be displayed according to the specified crons. Note that the ad will only be displayed during the specified date range and the specified times and days of the week.

Additionally to the presentation conditions the following 2 properties needs to be considered:

```
{
"ads": [
{
...
"periodicity": "HOURLY",
"maxReproductionsByPeriod": "1",
... 
}]...
```
T
This two properties specify how many reproduction should an Ad be displayed per period of time. In this case it is indicating that an Ad will be display once every hour.

The periodicity can be:

* HOURLY
* DAILY
* HALF_HOUR
* FIFTEEN_MINUTES
* TEN_MINUTES
* FIVE_MINUTES
* EVERY_MINUTE

## Mark synchronization complete

In order for Adstter to identify that the player has completed the synchronization operation it is required that the player notify this event to the following endpoint:

```
PUT /_ah/api/api/v3/devices/:deviceCode/sync
```

## Identifying ads changes

The `Get Ads` endpoint retrieves the current ads to be displayed based on specific conditions. Players are responsible for identifying new ads and determining which ads should be removed from the playlists. Additionally, players must ensure that an ad removed from the playlist is no longer available on the disk to prevent unnecessary disk space consumption.

Each ad has its own download URL, identified by the fullview string. This string can be utilized to map the remote node with the local node. Moreover, the `lastUpdated` field is also available, providing a timestamp in ISO 8601 format. This field can be used to determine if the content displayed on the screen has been updated. In this case the players must store the lastUpdated value locally and compare it with the remote value. If the remote value has changed, it indicates that the content has been updated.

## Player statuses

On the Adstter platform, a device can have multiple statuses to indicate its current state:

<img width="324" alt="image" src="https://user-images.githubusercontent.com/4163099/229239095-9c56466d-1c66-43a3-b191-d2cd5636b11f.png">

* Green: The player is functioning correctly and displaying the most recent content.
* Orange: The player is online and in the process of synchronizing with the platform.
* Red: The player has not emitted any signal, which could mean it is offline, powered off, or experiencing an issue.
* Gray: The player has not emitted any signal, but this is expected as it should be offline during the current time.
* Exclamation mark (!): This icon appears when the player has new content pending synchronization.
These statuses are determined based on specific calls to the platform.

The player should contact the Adstter platform at least every 15 minutes. If no call is received within this timeframe, the platform will classify the screen as offline.

Upon completing synchronization, the player must call the `Mark synchronization complete` endpoint. This records the timestamp when the player downloaded the most recent content. If this timestamp is more recent than the `lastUpdated` timestamp, the green status will be displayed.