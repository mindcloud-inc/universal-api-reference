# Pipedrive: Update Organization

Updates an existing organization in Pipedrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/update-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/update-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/update-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Unique ID of the organization to update. |
| `name` | string | no | Updated organization name. |
| `ownerId` | number | no | Updated owner user ID. |
| `address` | object | no | Updated address object for the organization. |
| `labelIds` | list<number> | no | Updated label IDs for the organization. |
| `visibleTo` | string | no | Updated visibility setting. |
| `customFields` | object | no | Object of custom field values keyed by the 40-character Pipedrive field key, e.g. {"c7dc041cb8b6f225b9bfc058efb9bf58cfaed806": "123"}. Use it when the field keys come from data (they differ per Pipedrive account). Custom arguments with the same key take precedence. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "addTime": "string",
      "annualRevenue": {},
      "customFields": {},
      "employeeCount": {},
      "id": 1,
      "industry": {},
      "isDeleted": true,
      "linkedin": {},
      "name": "Ava Chen",
      "ownerId": 1,
      "updateTime": "string",
      "visibleTo": 1,
      "website": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `addTime` | string |  |
| `annualRevenue` | object |  |
| `customFields` | object |  |
| `employeeCount` | object |  |
| `id` | number |  |
| `industry` | object |  |
| `isDeleted` | boolean |  |
| `linkedin` | object |  |
| `name` | string |  |
| `ownerId` | number |  |
| `updateTime` | string |  |
| `visibleTo` | number |  |
| `website` | object |  |

## Native endpoint

Through the native Pipedrive API, this operation is `PATCH v2/organizations/:id` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-organization.md) for the provider-specific parameters and requirements.

