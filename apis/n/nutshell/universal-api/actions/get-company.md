# Nutshell: Get Company

Retrieves a company from Nutshell.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutshell/actions/get-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutshell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutshell/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutshell/actions/get-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Nutshell account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {
          "isPrimary": true,
          "name": "Ava Chen",
          "value": {
            "address1": "string",
            "address2": {},
            "address3": {},
            "city": "string",
            "country": "string",
            "location": {
              "latitude": 1,
              "longitude": 1
            },
            "locationAccuracy": "string",
            "postalCode": "string",
            "state": "string",
            "timezone": {}
          }
        }
      ],
      "avatarUrl": "https://example.com",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "deletedTime": {},
      "description": "string",
      "emails": [
        {
          "isPrimary": true,
          "name": "ava@example.com",
          "value": "ava@example.com"
        }
      ],
      "employeeCount": {},
      "href": "string",
      "htmlUrl": "https://example.com",
      "htmlUrlPath": "https://example.com",
      "id": "string",
      "initials": "string",
      "links": {
        "accountType": "https://example.com",
        "contacts": [
          "https://example.com"
        ],
        "creator": {},
        "followup": {},
        "industry": {},
        "mergedWith": {},
        "origin": "https://example.com",
        "owner": {},
        "recurringTask": {},
        "territory": {}
      },
      "name": "Ava Chen",
      "revenue": {},
      "type": "string",
      "urls": [
        {
          "isPrimary": true,
          "name": "https://example.com",
          "value": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses[].isPrimary` | boolean |  |
| `addresses[].name` | string |  |
| `addresses[].value.address1` | string |  |
| `addresses[].value.address2` | object |  |
| `addresses[].value.address3` | object |  |
| `addresses[].value.city` | string |  |
| `addresses[].value.country` | string |  |
| `addresses[].value.location.latitude` | number |  |
| `addresses[].value.location.longitude` | number |  |
| `addresses[].value.locationAccuracy` | string |  |
| `addresses[].value.postalCode` | string |  |
| `addresses[].value.state` | string |  |
| `addresses[].value.timezone` | object |  |
| `avatarUrl` | string |  |
| `createdTime` | date |  |
| `deletedTime` | object |  |
| `description` | string |  |
| `emails[].isPrimary` | boolean |  |
| `emails[].name` | string |  |
| `emails[].value` | string |  |
| `employeeCount` | object |  |
| `href` | string |  |
| `htmlUrl` | string |  |
| `htmlUrlPath` | string |  |
| `id` | string |  |
| `initials` | string |  |
| `links.accountType` | string |  |
| `links.contacts[]` | string |  |
| `links.creator` | object |  |
| `links.followup` | object |  |
| `links.industry` | object |  |
| `links.mergedWith` | object |  |
| `links.origin` | string |  |
| `links.owner` | object |  |
| `links.recurringTask` | object |  |
| `links.territory` | object |  |
| `name` | string |  |
| `revenue` | object |  |
| `type` | string |  |
| `urls[].isPrimary` | boolean |  |
| `urls[].name` | string |  |
| `urls[].value` | string |  |

## Native endpoint

Through the native Nutshell API, this operation is `GET /accounts/:id` (base URL `https://app.nutshell.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company.md) for the provider-specific parameters and requirements.

