# Belong: Search Nearby Events

Finds nearby events in Belong by coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/belong/actions/search-nearby-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Belong `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/belong/actions/search-nearby-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "41.3825802",
    "lng": "2.177073"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/belong/actions/search-nearby-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": "41.3825802",
      "lng": "2.177073"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Example: `41.3825802`. |
| `lng` | number | yes | Example: `2.177073`. |
| `hubId` | string | no | Example: `60a763d0b9b1c60004040404`. |
| `category[]` | array<string> | no | Accepts multiple values in one string, delimited by `,`. |
| `online` | boolean | no |  |
| `private` | boolean | no |  |
| `start` | date | no | Example: `2026-04-07T00:00:00.000Z`. |
| `end` | date | no | Example: `2026-04-08T00:00:00.000Z`. |
| `search` | string | no | Example: `community summit`. |
| `page` | number | no | Example: `1`. |
| `limit` | number | no | Example: `20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowMultiPass": true,
      "analytics": {},
      "category": [
        "string"
      ],
      "categoryParentID": {},
      "categorySubEventIDs": [
        {}
      ],
      "cost": 1,
      "costCurrency": "string",
      "coupons": [
        {}
      ],
      "coverImage": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customFields": {},
      "description": "string",
      "end": "2026-05-07T12:00:00.000Z",
      "eventType": "string",
      "friendsInTrip": [
        {}
      ],
      "games": [
        {}
      ],
      "gasless": true,
      "geoRestrictedMinting": true,
      "googleId": {},
      "id": "string",
      "inputVoice": true,
      "isHidden": true,
      "link": "https://example.com",
      "locale": {},
      "localizations": [
        {}
      ],
      "location": {},
      "media": [
        {}
      ],
      "members": [
        {}
      ],
      "moderators": [
        {}
      ],
      "name": "Ava Chen",
      "online": true,
      "owner": "string",
      "paperServiceAllowed": true,
      "passStrategy": "string",
      "place": {},
      "private": true,
      "recurrence": {},
      "recurrenceParentId": {},
      "shareurlIDs": [
        {}
      ],
      "slug": {},
      "source": "string",
      "sourcePlatform": {},
      "start": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "timelineType": "string",
      "timezone": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "visibleToGroups": [
        {}
      ],
      "visibleToProperties": [
        {}
      ],
      "visibleToUsers": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowMultiPass` | boolean | Whether multiple passes are allowed. |
| `analytics` | object |  |
| `category` | array<string> | Event category labels. |
| `categoryParentID` | object |  |
| `categorySubEventIDs[]` | object |  |
| `cost` | number |  |
| `costCurrency` | string | Currency code for the event cost when available. |
| `coupons[]` | object |  |
| `coverImage` | object |  |
| `createdAt` | date | Creation timestamp. |
| `customFields` | object |  |
| `description` | string | Event description. |
| `end` | date | Event end timestamp. |
| `eventType` | string | Belong event type identifier. |
| `friendsInTrip[]` | object |  |
| `games[]` | object |  |
| `gasless` | boolean | Whether gasless flows are enabled. |
| `geoRestrictedMinting` | boolean |  |
| `googleId` | object |  |
| `id` | string | Belong event ID. |
| `inputVoice` | boolean |  |
| `isHidden` | boolean | Whether the event is hidden from normal visibility. |
| `link` | string | External event link. |
| `locale` | object |  |
| `localizations[]` | object |  |
| `location` | object |  |
| `media` | array<object> | Media assets attached to the event. |
| `members[]` | object |  |
| `moderators[]` | object |  |
| `name` | string | Event title. |
| `online` | boolean | Whether the event is online. |
| `owner` | string | Owner user ID. |
| `paperServiceAllowed` | boolean | Whether paper service is allowed. |
| `passStrategy` | string | Pass issuance strategy when configured. |
| `place` | object | Venue or location details for the event. |
| `private` | boolean | Whether the event is private. |
| `recurrence` | object |  |
| `recurrenceParentId` | object |  |
| `shareurlIDs[]` | object |  |
| `slug` | object |  |
| `source` | string | System that created the event. |
| `sourcePlatform` | object |  |
| `start` | date | Event start timestamp. |
| `status` | string | Publication status for the event. |
| `timelineType` | string | Timeline classification used by Belong. |
| `timezone` | string | Timezone for the event schedule. |
| `updatedAt` | date | Last update timestamp. |
| `visibleToGroups[]` | object |  |
| `visibleToProperties[]` | object |  |
| `visibleToUsers[]` | object |  |

## Native endpoint

Through the native Belong API, this operation is `GET /events/nearby` (base URL `https://api.belong.net/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-nearby-events.md) for the provider-specific parameters and requirements.

