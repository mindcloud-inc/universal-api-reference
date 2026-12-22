# OneMap SG: Retrieve Theme Within Extents

Retrieves OneMap SG theme data within map extents.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/retrieve-theme-within-extents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/retrieve-theme-within-extents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryName": "dengue_cluster",
    "extents": "1.291789,103.7796402,1.3290461,103.8726032"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/retrieve-theme-within-extents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryName": "dengue_cluster",
      "extents": "1.291789,103.7796402,1.3290461,103.8726032"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queryName` | string | yes | The theme query name. Example: `dengue_cluster`. |
| `extents` | string | yes | The bounding box extents as four comma-separated values. Example: `1.291789,103.7796402,1.3290461,103.8726032`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "SrchResults": [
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
| `SrchResults` | array<object> |  |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/public/themesvc/retrieveTheme` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-theme-within-extents.md) for the provider-specific parameters and requirements.

