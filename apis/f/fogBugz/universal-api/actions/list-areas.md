# FogBugz: List Areas

Retrieves areas from FogBugz.

```
POST https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-areas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FogBugz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-areas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-areas/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fWrite` | boolean | no | Set to true to include only areas you can modify. |
| `ixProject` | number | no | Limit results to areas in a specific project. |
| `ixArea` | number | no | Include a specific area even if it is deleted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cDoc": 1,
      "ixArea": 1,
      "ixPersonOwner": 1,
      "ixProject": 1,
      "nType": 1,
      "sArea": "string",
      "sPersonOwner": "string",
      "sProject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cDoc` | number | Document count. |
| `ixArea` | number | Area ID. |
| `ixPersonOwner` | number | Owner person ID. |
| `ixProject` | number | Project ID. |
| `nType` | number | Area type code. |
| `sArea` | string | Area name. |
| `sPersonOwner` | string | Owner name. |
| `sProject` | string | Project name. |

## Native endpoint

Through the native FogBugz API, this operation is `POST /listAreas` (base URL `{{credentials.siteUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-areas.md) for the provider-specific parameters and requirements.

