# Eventzilla: Get Event

Retrieves an event from Eventzilla.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventzilla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/get-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | number | yes | The Eventzilla event identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bgimageUrl": "https://example.com",
      "categories": "string",
      "currency": "string",
      "dateid": 1,
      "description": "string",
      "descriptionHtml": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "endTime": "string",
      "id": 1,
      "inviteCode": "string",
      "language": "string",
      "logoUrl": "https://example.com",
      "showRemaining": true,
      "startDate": "2026-05-07T12:00:00.000Z",
      "startTime": "string",
      "status": "string",
      "ticketsSold": 1,
      "ticketsTotal": 1,
      "timeZone": "string",
      "timezoneCode": "string",
      "title": "string",
      "twitterHashtag": "string",
      "url": "https://example.com",
      "utcOffset": "string",
      "venue": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bgimageUrl` | string |  |
| `categories` | string |  |
| `currency` | string |  |
| `dateid` | number |  |
| `description` | string |  |
| `descriptionHtml` | string |  |
| `endDate` | date |  |
| `endTime` | string |  |
| `id` | number |  |
| `inviteCode` | string |  |
| `language` | string |  |
| `logoUrl` | string |  |
| `showRemaining` | boolean |  |
| `startDate` | date |  |
| `startTime` | string |  |
| `status` | string |  |
| `ticketsSold` | number |  |
| `ticketsTotal` | number |  |
| `timeZone` | string |  |
| `timezoneCode` | string |  |
| `title` | string |  |
| `twitterHashtag` | string |  |
| `url` | string |  |
| `utcOffset` | string |  |
| `venue` | string |  |

## Native endpoint

Through the native Eventzilla API, this operation is `GET /events/:eventid` (base URL `https://www.eventzillaapi.net/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

