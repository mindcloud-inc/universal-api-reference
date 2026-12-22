# Agilite: Get Keyword Profile Keys By Group

Retrieves keyword profile keys from Agilite by group.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-keyword-profile-keys-by-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agilite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-keyword-profile-keys-by-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-keyword-profile-keys-by-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupName` | string | yes | Agilit-e keyword group name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort` | string | no | Optional sort expression supported by the Agilit-e endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "profileKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `profileKey` | string | Agilit-e keyword profile key. |

## Native endpoint

Through the native Agilite API, this operation is `GET /keywords/getProfileKeysByGroup` (base URL `https://api.agilite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-keyword-profile-keys-by-group.md) for the provider-specific parameters and requirements.

