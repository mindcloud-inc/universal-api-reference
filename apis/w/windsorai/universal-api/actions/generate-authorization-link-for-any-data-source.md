# Windsor.ai: Generate Authorization Link For Any Data Source

Generates a Windsor.ai authorization link for any data source.

```
POST https://connect.mindcloud.co/v2/universal/apps/windsorai/actions/generate-authorization-link-for-any-data-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Windsor.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/windsorai/actions/generate-authorization-link-for-any-data-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/windsorai/actions/generate-authorization-link-for-any-data-source/run', {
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
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string | Generated Windsor.ai co-user authorization URL. |

## Native endpoint

Through the native Windsor.ai API, this operation is `GET /api/team/generate-co-user-url` (base URL `https://onboard.windsor.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-authorization-link-for-any-data-source.md) for the provider-specific parameters and requirements.

