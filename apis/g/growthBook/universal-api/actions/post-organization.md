# GrowthBook: Create a single organization (only for super admins on multi-org Enterprise Plan only)

Creates a new organization in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "sample"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "sample"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | The name of the organization Default: `sample`. |
| `externalId` | string | no | An optional identifier that you use within your company for the organization |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organization": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organization` | object |  |

## Native endpoint

Through the native GrowthBook API, this operation is `POST /organizations` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/post-organization.md) for the provider-specific parameters and requirements.

