# LabsMobile: Get Global Price List

Retrieves the global SMS price list from LabsMobile.

```
POST https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/get-global-price-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LabsMobile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/get-global-price-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/labsMobile/actions/get-global-price-list/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LabsMobile API returns.

## Native endpoint

Through the native LabsMobile API, this operation is `POST /json/prices` (base URL `https://api.labsmobile.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-global-price-list.md) for the provider-specific parameters and requirements.

