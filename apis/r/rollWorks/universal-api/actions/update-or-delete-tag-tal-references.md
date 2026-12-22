# RollWorks: Update Or Delete TAG TAL References

Updates or deletes TAG TAL references in RollWorks.

```
POST https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/update-or-delete-tag-tal-references/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RollWorks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/update-or-delete-tag-tal-references/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/update-or-delete-tag-tal-references/run', {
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
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native RollWorks API, this operation is `PUT /audience/v1/segments/tal_references` (base URL `https://services.adroll.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-or-delete-tag-tal-references.md) for the provider-specific parameters and requirements.

