# gotoHuman: List Review Forms

Retrieves review templates from gotoHuman.

```
POST https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/list-review-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a gotoHuman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/list-review-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/list-review-forms/run', {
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
      "forms": [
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
| `forms` | array<object> | Review forms available in the gotoHuman workspace. |

## Native endpoint

Through the native gotoHuman API, this operation is `GET /fetchReviewForms` (base URL `https://api.gotohuman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-review-forms.md) for the provider-specific parameters and requirements.

