# SigningHub: Rename Package

Renames a package in SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/rename-package/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/rename-package/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": "11191608",
    "packageName": "Stage3 Merge Package"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/rename-package/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": "11191608",
      "packageName": "Stage3 Merge Package"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | number | yes | The document package to rename. Example: `11191608`. |
| `packageName` | string | yes | The new package name. Example: `Stage3 Merge Package`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SigningHub API returns.

## Native endpoint

Through the native SigningHub API, this operation is `PUT /v4/packages/:packageId` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rename-package.md) for the provider-specific parameters and requirements.

