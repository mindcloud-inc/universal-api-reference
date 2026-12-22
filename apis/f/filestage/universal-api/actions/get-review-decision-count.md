# Filestage: Get Review Decision Count

Retrieves review decision counts from a Filestage section.

```
POST https://connect.mindcloud.co/v2/universal/apps/filestage/actions/get-review-decision-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Filestage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filestage/actions/get-review-decision-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filestage/actions/get-review-decision-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sectionId` | string | yes | Section Id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "reviewsCount": {
        "APPROVED": 1,
        "DECLINED": 1,
        "NO_REVIEWS": 1
      },
      "sectionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `reviewsCount` | object |  |
| `reviewsCount.APPROVED` | number |  |
| `reviewsCount.DECLINED` | number |  |
| `reviewsCount.NO_REVIEWS` | number |  |
| `sectionId` | string |  |

## Native endpoint

Through the native Filestage API, this operation is `GET /sections/{sectionId}/reviews/status/count` (base URL `https://api.filestage.io/ext/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-review-decision-count.md) for the provider-specific parameters and requirements.

