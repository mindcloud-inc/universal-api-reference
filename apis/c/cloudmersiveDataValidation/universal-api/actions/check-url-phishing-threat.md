# Cloudmersive Data Validation: Check URL Phishing Threat

Checks a URL for phishing threats with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/check-url-phishing-threat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/check-url-phishing-threat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "request": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/check-url-phishing-threat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "request": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `request` | object | yes | URL threat-check request object containing the URL to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CleanURL": true,
      "ThreatType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CleanURL` | boolean |  |
| `ThreatType` | string |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/domain/url/phishing-threat-check` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-url-phishing-threat.md) for the provider-specific parameters and requirements.

