# Eventbrite: List Organization Events

Retrieves organization events from Eventbrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-organization-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventbrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-organization-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "123456789012"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-organization-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "123456789012"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Eventbrite organization identifier (for example, 123456789012). Example: `123456789012`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capacity": 1,
      "capacityIsCustom": true,
      "categoryId": {},
      "changed": "string",
      "created": "string",
      "currency": "string",
      "description": {
        "html": {},
        "text": {}
      },
      "end": {
        "local": "string",
        "timezone": "string",
        "utc": "string"
      },
      "facebookEventId": {},
      "formatId": {},
      "hideEndDate": true,
      "hideStartDate": true,
      "id": "string",
      "inventoryType": "string",
      "inviteOnly": true,
      "isExternallyTicketed": true,
      "isFree": true,
      "isLocked": true,
      "isReservedSeating": true,
      "isSeries": true,
      "isSeriesParent": true,
      "listed": true,
      "locale": "string",
      "logo": {},
      "logoId": {},
      "name": {
        "html": "Ava Chen",
        "text": "Ava Chen"
      },
      "onlineEvent": true,
      "organizationId": "string",
      "organizerId": "string",
      "privacySetting": "string",
      "resourceUri": "string",
      "shareable": true,
      "showColorsInSeatmapThumbnail": true,
      "showPickASeat": true,
      "showRemaining": true,
      "showSeatmapThumbnail": true,
      "source": "string",
      "start": {
        "local": "string",
        "timezone": "string",
        "utc": "string"
      },
      "status": "string",
      "subcategoryId": {},
      "summary": {},
      "txTimeLimit": 1,
      "url": "https://example.com",
      "venueId": {},
      "version": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capacity` | number |  |
| `capacityIsCustom` | boolean |  |
| `categoryId` | object |  |
| `changed` | string |  |
| `created` | string |  |
| `currency` | string |  |
| `description.html` | object |  |
| `description.text` | object |  |
| `end.local` | string |  |
| `end.timezone` | string |  |
| `end.utc` | string |  |
| `facebookEventId` | object |  |
| `formatId` | object |  |
| `hideEndDate` | boolean |  |
| `hideStartDate` | boolean |  |
| `id` | string |  |
| `inventoryType` | string |  |
| `inviteOnly` | boolean |  |
| `isExternallyTicketed` | boolean |  |
| `isFree` | boolean |  |
| `isLocked` | boolean |  |
| `isReservedSeating` | boolean |  |
| `isSeries` | boolean |  |
| `isSeriesParent` | boolean |  |
| `listed` | boolean |  |
| `locale` | string |  |
| `logo` | object |  |
| `logoId` | object |  |
| `name.html` | string |  |
| `name.text` | string |  |
| `onlineEvent` | boolean |  |
| `organizationId` | string |  |
| `organizerId` | string |  |
| `privacySetting` | string |  |
| `resourceUri` | string |  |
| `shareable` | boolean |  |
| `showColorsInSeatmapThumbnail` | boolean |  |
| `showPickASeat` | boolean |  |
| `showRemaining` | boolean |  |
| `showSeatmapThumbnail` | boolean |  |
| `source` | string |  |
| `start.local` | string |  |
| `start.timezone` | string |  |
| `start.utc` | string |  |
| `status` | string |  |
| `subcategoryId` | object |  |
| `summary` | object |  |
| `txTimeLimit` | number |  |
| `url` | string |  |
| `venueId` | object |  |
| `version` | object |  |

## Native endpoint

Through the native Eventbrite API, this operation is `GET /organizations/:organizationId/events/` (base URL `https://www.eventbriteapi.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-events.md) for the provider-specific parameters and requirements.

