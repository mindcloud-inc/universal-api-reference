# Bitly: Get Group Feature Usage

Retrieves feature usage for a Bitly group.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-group-feature-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-group-feature-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupGuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-group-feature-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupGuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupGuid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupGuid": "string",
      "limitUsage": [
        {
          "count": 1,
          "description": "string",
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupGuid` | string |  |
| `limitUsage[].count` | number |  |
| `limitUsage[].description` | string |  |
| `limitUsage[].name` | string |  |

## Native endpoint

Through the native Bitly API, this operation is `GET /groups/:group_guid/feature_usage` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group-feature-usage.md) for the provider-specific parameters and requirements.

