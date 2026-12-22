# Kameleoon: Get all sites



```
POST https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kameleoon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paramsIo": "page=1, perPage=20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-sites/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paramsIo": "page=1, perPage=20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paramsIo` | string | yes | Required query object documented by Kameleoon for list endpoints. Example: `page=1, perPage=20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationFileUrl": "https://example.com",
      "code": "string",
      "currency": "string",
      "customSelectors": [
        "string"
      ],
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domainNames": [
        "Ava Chen"
      ],
      "id": 1,
      "ignoreURLSettings": true,
      "kameleoonDomain": "string",
      "mainGoal": 1,
      "name": "Ava Chen",
      "siteType": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationFileUrl` | string |  |
| `code` | string |  |
| `currency` | string |  |
| `customSelectors` | array<string> |  |
| `dateCreated` | date |  |
| `description` | string |  |
| `domainNames` | array<string> |  |
| `id` | number |  |
| `ignoreURLSettings` | boolean |  |
| `kameleoonDomain` | string |  |
| `mainGoal` | number |  |
| `name` | string |  |
| `siteType` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Kameleoon API, this operation is `GET sites` (base URL `https://api.kameleoon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-sites.md) for the provider-specific parameters and requirements.

