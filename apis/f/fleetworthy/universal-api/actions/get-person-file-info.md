# Fleetworthy: Get Person File Info



```
POST https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-person-file-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetworthy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-person-file-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-person-file-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personId` | string | yes | The Fleetworthy person UUID. |
| `onlyActiveDocuments` | boolean | no | Limit file information to active company and regulated documents. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "regulatedDocumentCpFileInfos": [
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
| `regulatedDocumentCpFileInfos` | array<object> | Regulated documents and their associated Fleetworthy files. |

## Native endpoint

Through the native Fleetworthy API, this operation is `GET /people/file-info` (base URL `https://apis.fleetworthy.com/compliance-api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person-file-info.md) for the provider-specific parameters and requirements.

