# Lnk.Bio: Delete Lnk

Deletes an existing Lnk from Lnk.Bio.

```
POST https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/delete-lnk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lnk.Bio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/delete-lnk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/delete-lnk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | number | yes | The identifier of the Lnk to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        "string"
      ],
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> | Errors returned by the Lnk.Bio API. |
| `status` | boolean | Whether the delete Lnk request succeeded. |

## Native endpoint

Through the native Lnk.Bio API, this operation is `POST /lnk/delete` (base URL `https://lnk.bio/oauth/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-lnk.md) for the provider-specific parameters and requirements.

