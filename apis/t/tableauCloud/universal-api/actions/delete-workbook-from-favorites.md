# Tableau Cloud: Delete Workbook from Favorites

Deletes a workbook from favorites in Tableau Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/delete-workbook-from-favorites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tableau Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/delete-workbook-from-favorites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/delete-workbook-from-favorites/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Tableau Cloud API returns.

## Native endpoint

Through the native Tableau Cloud API, this operation is `DELETE /sites/site-id/favorites/user-id/workbooks/workbook-id` (base URL `https://us-east-1.online.tableau.com/api/3.28`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-workbook-from-favorites.md) for the provider-specific parameters and requirements.

