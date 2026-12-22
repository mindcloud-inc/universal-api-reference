# Filestage: List Reviews for a Reviewer Group

Retrieves reviews for a Filestage reviewer group.

```
POST https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-reviews-for-a-reviewer-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Filestage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-reviews-for-a-reviewer-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stepId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-reviews-for-a-reviewer-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stepId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stepId` | string | yes | The unique identifier of the Review Group. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | The maximum number of reviews to return. Defaults to 20. Default: `20`. |
| `orderBy` | string | no | The order in which to sort the reviews. Default: `NEWEST`. |
| `pageToken` | string | no | A token to retrieve the next page of results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "limit": 1,
        "nextPageToken": "string",
        "previousPageToken": "string"
      },
      "reviews": [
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
| `pagination` | object |  |
| `pagination.limit` | number |  |
| `pagination.nextPageToken` | string |  |
| `pagination.previousPageToken` | string |  |
| `reviews` | array<object> |  |

## Native endpoint

Through the native Filestage API, this operation is `GET /steps/{stepId}/reviews` (base URL `https://api.filestage.io/ext/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reviews-for-a-reviewer-group.md) for the provider-specific parameters and requirements.

