# Abyssale: Get Design Details

Retrieves design details from Abyssale.

```
POST https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/get-design-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Abyssale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/get-design-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "designId": "7dc0229b-cc0e-4fe5-971d-325164480887"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/get-design-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "designId": "7dc0229b-cc0e-4fe5-971d-325164480887"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `designId` | string | yes | Unique identifier (UUID) of the design Example: `7dc0229b-cc0e-4fe5-971d-325164480887`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Abyssale API returns.

## Native endpoint

Through the native Abyssale API, this operation is `GET /designs/:designId` (base URL `https://api.abyssale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-design-details.md) for the provider-specific parameters and requirements.

