# USAC: Get Data Count



```
POST https://connect.mindcloud.co/v2/universal/apps/uSAC/actions/get-data-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a USAC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAC/actions/get-data-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceId": "string",
    "count": "count(*)"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSAC/actions/get-data-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceId": "string",
      "count": "count(*)"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceId` | string | yes | This is the ID of the dataset, use the List Datasets action to retrieve this. |
| `count` | string | yes | Used similar to SQL where. Docs: https://dev.socrata.com/docs/queries/select Default: `count(*)`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | string |  |

## Native endpoint

Through the native USAC API, this operation is `GET resource/:resourceId.json` (base URL `https://opendata.usac.org/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-count.md) for the provider-specific parameters and requirements.

