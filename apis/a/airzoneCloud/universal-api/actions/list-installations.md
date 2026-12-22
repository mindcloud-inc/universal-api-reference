# Airzone Cloud: List Installations

Retrieves confirmed user installations from Airzone Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/list-installations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airzone Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/list-installations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/list-installations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterParam` | string | no | Optional installation filter field. Supported values are `mac` and `name`. |
| `filterValue` | string | no | Optional filter value used with Filter Parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "installations": [
        {}
      ],
      "pendingInstallations": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `installations` | array<object> | Installation summaries returned by the API. |
| `pendingInstallations` | number | Number of pending installation invitations. |
| `total` | number | Total number of matching installations. |

## Native endpoint

Through the native Airzone Cloud API, this operation is `GET /installations` (base URL `https://m.airzonecloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-installations.md) for the provider-specific parameters and requirements.

