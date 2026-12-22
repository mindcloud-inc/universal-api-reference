# Microsoft Dynamics 365 Sales: Update Custom Record



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/update-custom-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 Sales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/update-custom-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entitySetName": "new_projects",
    "recordId": "00000000-0000-0000-0000-000000000001",
    "fields": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/update-custom-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entitySetName": "new_projects",
      "recordId": "00000000-0000-0000-0000-000000000001",
      "fields": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entitySetName` | string | yes | EntitySetName returned by List Tables. Use this exact API collection name, not the display label or a guessed plural. Example: `new_projects`. |
| `recordId` | string | yes | Example: `00000000-0000-0000-0000-000000000001`. |
| `fields` | object | yes | An object mapping the custom table's column logical names to their new values. Use List Table Columns to find writable columns. This schema varies by your environment. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated column logical names to return. Accepts multiple values in one string, delimited by `,`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 Sales API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 Sales API, this operation is `PATCH /:entitySetName(:recordId)` (base URL `{{credentials.environmentUrl}}/api/data/v9.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-custom-record.md) for the provider-specific parameters and requirements.

