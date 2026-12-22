# Pledge: Get Organization

Retrieves an organization from Pledge.

```
POST https://connect.mindcloud.co/v2/universal/apps/pledge/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pledge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pledge/actions/get-organization/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pledge/actions/get-organization/run', {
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
| `id` | string | yes | Organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "cause": "string",
      "causes": [
        {
          "id": 1,
          "name": "Ava Chen",
          "parentId": {}
        }
      ],
      "city": "string",
      "country": "string",
      "disbursementType": "string",
      "id": "string",
      "lat": "string",
      "logoUrl": "https://example.com",
      "lon": "string",
      "mission": "string",
      "name": "Ava Chen",
      "ngoId": "string",
      "postalCode": "string",
      "profileUrl": "https://example.com",
      "region": "string",
      "street1": "string",
      "street2": "string",
      "sustainableDevelopmentGoals": [
        {
          "id": 1,
          "name": "Ava Chen"
        }
      ],
      "websiteUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `cause` | string |  |
| `causes[].id` | number |  |
| `causes[].name` | string |  |
| `causes[].parentId` | object |  |
| `city` | string |  |
| `country` | string |  |
| `disbursementType` | string |  |
| `id` | string |  |
| `lat` | string |  |
| `logoUrl` | string |  |
| `lon` | string |  |
| `mission` | string |  |
| `name` | string |  |
| `ngoId` | string |  |
| `postalCode` | string |  |
| `profileUrl` | string |  |
| `region` | string |  |
| `street1` | string |  |
| `street2` | string |  |
| `sustainableDevelopmentGoals[].id` | number |  |
| `sustainableDevelopmentGoals[].name` | string |  |
| `websiteUrl` | string |  |

## Native endpoint

Through the native Pledge API, this operation is `GET /organizations/[:id]` (base URL `https://api.pledge.to/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

