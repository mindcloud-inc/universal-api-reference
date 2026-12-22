# World Health Organization: Get Indicator

Retrieves an indicator from the World Health Organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/get-indicator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World Health Organization `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/get-indicator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indicatorCode": "WHOSIS_000001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/get-indicator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indicatorCode": "WHOSIS_000001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indicatorCode` | string | yes | WHO indicator code, such as WHOSIS_000001. Example: `WHOSIS_000001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "IndicatorCode": "string",
      "IndicatorName": "Ava Chen",
      "Language": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `IndicatorCode` | string |  |
| `IndicatorName` | string |  |
| `Language` | string |  |

## Native endpoint

Through the native World Health Organization API, this operation is `GET /Indicator(':indicatorCode')` (base URL `https://ghoapi.azureedge.net/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-indicator.md) for the provider-specific parameters and requirements.

