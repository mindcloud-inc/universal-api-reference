# Asana: Remove a custom field from a portfolio

Removes a custom field from a portfolio in Asana.

```
POST https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/remove-a-custom-field-from-a-portfolio/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/remove-a-custom-field-from-a-portfolio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataCustomField": "string",
    "portfolioGid": "string",
    "data.custom_field": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/remove-a-custom-field-from-a-portfolio/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataCustomField": "string",
      "portfolioGid": "string",
      "data.custom_field": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataCustomField` | string | yes |  |
| `portfolioGid` | string | yes | Asana portfolio gid parameter. |
| `opt_pretty` | boolean | no | Asana opt pretty parameter. |
| `data.custom_field` | string | yes | Asana custom field parameter. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Asana API returns.

## Native endpoint

Through the native Asana API, this operation is `POST portfolios/:portfolio_gid/removeCustomFieldSetting` (base URL `https://app.asana.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-a-custom-field-from-a-portfolio.md) for the provider-specific parameters and requirements.

