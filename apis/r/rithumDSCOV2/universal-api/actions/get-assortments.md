# Rithum DSCO: List Assortments

Lists assortments in Rithum DSCO.

```
POST https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-assortments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum DSCO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-assortments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-assortments/run', {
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
      "assortments": [
        {}
      ],
      "scrollId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assortments` | array<object> | DSCO assortments returned by the API. |
| `scrollId` | string | Scroll ID for additional result pages. |

## Native endpoint

Through the native Rithum DSCO API, this operation is `GET assortment` (base URL `https://api.dsco.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-assortments.md) for the provider-specific parameters and requirements.

