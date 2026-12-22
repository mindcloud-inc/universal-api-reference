# Smoove: List Landing Pages

Retrieves landing pages from Smoove.

```
POST https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-landing-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smoove `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-landing-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-landing-pages/run', {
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
| `type` | list | no | One of: `ALL`, `Embed`, `Facebook`, `LandingPage`, `Mobile`, `Popup`. Default: `ALL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formId": 1,
      "formTitle": "string",
      "formType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formId` | number |  |
| `formTitle` | string |  |
| `formType` | string |  |

## Native endpoint

Through the native Smoove API, this operation is `GET /v1/LandingPages` (base URL `https://rest.smoove.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-landing-pages.md) for the provider-specific parameters and requirements.

