# Zillow Econ: Get market type metadata

Retrieves market type metadata from Zillow Econ.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-market-type-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow Econ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-market-type-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "uloc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-market-type-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "uloc"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | Metric type key used to retrieve economic metadata for a report metric. Default: `uloc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "key": "string",
      "metadataType": "string",
      "values": [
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
| `description` | string | Description of the related key and type. |
| `key` | string | Unique key for this type. |
| `metadataType` | string | Type of metadata. |
| `values` | array<object> | Enumerated values for this key and type. |

## Native endpoint

Through the native Zillow Econ API, this operation is `GET /zgecon/type` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-market-type-metadata.md) for the provider-specific parameters and requirements.

