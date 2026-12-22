# QuestionPro Surveys: Get User Image



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-user-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-user-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "6358571",
    "imageId": "4161542"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-user-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "6358571",
      "imageId": "4161542"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | QuestionPro user ID. Example: `6358571`. |
| `imageId` | number | yes | QuestionPro image ID. Example: `4161542`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imageID": 1,
      "imageURL": "https://example.com",
      "size": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imageID` | number |  |
| `imageURL` | string |  |
| `size` | string |  |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET users/:userId/images/:imageId` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-image.md) for the provider-specific parameters and requirements.

