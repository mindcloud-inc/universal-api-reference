# Damstra Forms: Get Submission Status

Retrieves the status of a submitted request from Damstra Forms.

```
POST https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/get-submission-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Damstra Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/get-submission-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/get-submission-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The unique identifier of the submission. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "object": {
        "href": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `object` | object | From Damstra Forms API example response. |
| `object.href` | string | From Damstra Forms API example response. |
| `status` | string | From Damstra Forms API example response. |

## Native endpoint

Through the native Damstra Forms API, this operation is `GET /submissions/{id}` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submission-status.md) for the provider-specific parameters and requirements.

