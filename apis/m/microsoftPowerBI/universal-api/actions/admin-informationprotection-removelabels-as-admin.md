# Microsoft Power BI: InformationProtection RemoveLabelsAsAdmin



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/admin-informationprotection-removelabels-as-admin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/admin-informationprotection-removelabels-as-admin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/admin-informationprotection-removelabels-as-admin/run', {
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
| `dashboards[]` | array<object> | no | A list of unique dashboard IDs |
| `dataflows[]` | array<object> | no | A list of unique dataflow IDs |
| `datasets[]` | array<string> | no | A list of unique dataset IDs |
| `reports[]` | array<object> | no | A list of unique report IDs |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Power BI API returns.

## Native endpoint

Through the native Microsoft Power BI API, this operation is `POST admin/informationprotection/removeLabels` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/admin-informationprotection-removelabels-as-admin.md) for the provider-specific parameters and requirements.

