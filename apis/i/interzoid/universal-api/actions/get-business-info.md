# Interzoid: Get Business Info



```
POST https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-business-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Interzoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-business-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lookup": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-business-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lookup": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lookup` | string | yes | Company name, web domain, or email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Code": "string",
      "CompanyDescription": "string",
      "CompanyLocation": "string",
      "CompanyName": "Ava Chen",
      "CompanyURL": "https://example.com",
      "Credits": "string",
      "NAICS": "string",
      "NumberEmployees": "string",
      "Revenue": "string",
      "TopExecutive": "string",
      "TopExecutiveTitle": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Code` | string |  |
| `CompanyDescription` | string |  |
| `CompanyLocation` | string |  |
| `CompanyName` | string |  |
| `CompanyURL` | string |  |
| `Credits` | string |  |
| `NAICS` | string |  |
| `NumberEmployees` | string |  |
| `Revenue` | string |  |
| `TopExecutive` | string |  |
| `TopExecutiveTitle` | string |  |

## Native endpoint

Through the native Interzoid API, this operation is `GET /getbusinessinfo` (base URL `https://api.interzoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-business-info.md) for the provider-specific parameters and requirements.

