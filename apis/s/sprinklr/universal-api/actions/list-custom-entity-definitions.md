# Sprinklr: List Custom Entity Definitions

Retrieves custom entity definitions from Sprinklr.

```
POST https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-definitions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sprinklr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-definitions/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": 1,
      "id": "string",
      "modifiedTime": 1,
      "name": "Ava Chen",
      "pluralName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | number | Created time for the custom entity definition. |
| `id` | string | Custom entity definition ID. |
| `modifiedTime` | number | Last modified time for the custom entity definition. |
| `name` | string | Custom entity definition name. |
| `pluralName` | string | Plural name for the custom entity definition. |

## Native endpoint

Through the native Sprinklr API, this operation is `GET api/v2/custom-entity/definitions` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-entity-definitions.md) for the provider-specific parameters and requirements.

