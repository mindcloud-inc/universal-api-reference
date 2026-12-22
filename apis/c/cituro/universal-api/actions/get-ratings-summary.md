# Cituro: Get Ratings Summary

Retrieves the ratings summary from Cituro.

```
POST https://connect.mindcloud.co/v2/universal/apps/cituro/actions/get-ratings-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cituro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cituro/actions/get-ratings-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cituro/actions/get-ratings-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountNumber` | string | yes | The Cituro account number used in the ratings endpoint path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "average": 1,
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `average` | number | Average rating value across all ratings for the Cituro account. |
| `count` | number | Total number of ratings available for the Cituro account. |

## Native endpoint

Through the native Cituro API, this operation is `GET /ratings/:accountNumber/summary` (base URL `https://app.cituro.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ratings-summary.md) for the provider-specific parameters and requirements.

