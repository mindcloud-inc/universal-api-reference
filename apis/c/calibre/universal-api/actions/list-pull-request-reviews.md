# Calibre: List Pull Request Reviews

Retrieves pull request reviews from Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-pull-request-reviews/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-pull-request-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.site": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-pull-request-reviews/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.site": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.site` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organisation": {
        "site": {
          "pullRequestReviews": [
            {
              "branch": "string",
              "createdAt": "2026-05-07T12:00:00.000Z",
              "markdownReport": "string",
              "sha": "string",
              "status": "string",
              "title": "string"
            }
          ]
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organisation.site.pullRequestReviews[].branch` | string |  |
| `organisation.site.pullRequestReviews[].createdAt` | date |  |
| `organisation.site.pullRequestReviews[].markdownReport` | string |  |
| `organisation.site.pullRequestReviews[].sha` | string |  |
| `organisation.site.pullRequestReviews[].status` | string |  |
| `organisation.site.pullRequestReviews[].title` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pull-request-reviews.md) for the provider-specific parameters and requirements.

