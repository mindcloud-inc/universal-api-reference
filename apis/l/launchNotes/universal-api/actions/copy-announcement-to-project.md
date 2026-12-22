# LaunchNotes: Copy Announcement To Project



```
POST https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/copy-announcement-to-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/copy-announcement-to-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchNotes/actions/copy-announcement-to-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | object | yes | JSON object matching CopyAnnouncementToProjectInput. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "announcement": {},
      "clientMutationId": "string",
      "errors": [
        {}
      ],
      "targetProject": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `announcement` | object | Copied announcement object. |
| `clientMutationId` | string | Client mutation identifier. |
| `errors` | array<object> | User errors returned by LaunchNotes. |
| `targetProject` | object | Target project object. |

## Native endpoint

Through the native LaunchNotes API, this operation is `POST /graphql` (base URL `https://app.launchnotes.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/copy-announcement-to-project.md) for the provider-specific parameters and requirements.

