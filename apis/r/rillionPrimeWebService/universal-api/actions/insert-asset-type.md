# Rillion Prime Web Service: Insert Asset Type

Insert an asset type into the Prime register queue.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/insert-asset-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/insert-asset-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetType": {},
    "assetType.assetType": "string",
    "assetType.name": "Ava Chen",
    "transferFromQueue": "true"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/insert-asset-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetType": {},
      "assetType.assetType": "string",
      "assetType.name": "Ava Chen",
      "transferFromQueue": "true"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetType` | object | yes | Fill in the fields below, or use Use Variables ({}) on this object to map the whole payload from a previous step. Field semantics: Prime Integration Tables, AssetType section. |
| `assetType.assetType` | string | yes | Asset type |
| `assetType.name` | string | yes | Asset type name |
| `transferFromQueue` | boolean | yes | Process the record from the queue immediately. Leave true unless your Rillion contact advises otherwise. Default: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetType.company` | list<string> | no | Company to which asset type belongs |
| `assetType.account` | string | no | Account that asset type is to be used for |
| `assetType.group1` | string | no | Free field of Type 1 |
| `assetType.group2` | string | no | Free field of Type 2 |
| `assetType.group3` | string | no | Free field of Type 3 |
| `assetType.keyType` | number | no | Is the company included in the primary key for the record: 0=No; 1=Yes |
| `assetType.externalId` | string | no |  |
| `assetType.externalSource` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rillion Prime Web Service API returns.

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/insert-asset-type.md) for the provider-specific parameters and requirements.

