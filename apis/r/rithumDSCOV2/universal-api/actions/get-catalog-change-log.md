# Rithum DSCO: Get Catalog Change Log

Retrieves the catalog change log from Rithum DSCO.

```
POST https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-catalog-change-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum DSCO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-catalog-change-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-catalog-change-log/run', {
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
| `startDate` | date | no | Start date for DSCO change-log filtering. |
| `endDate` | date | no | End date for DSCO change-log filtering. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scrollId` | string | no | Scroll identifier for DSCO change-log pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "logs": [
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
| `logs` | array<object> | Catalog change log records. |
| `scrollId` | string | Scroll ID for additional result pages. |

## Native endpoint

Through the native Rithum DSCO API, this operation is `GET catalog/log` (base URL `https://api.dsco.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-catalog-change-log.md) for the provider-specific parameters and requirements.

