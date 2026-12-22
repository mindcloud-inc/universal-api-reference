# Kite Suite: Get form by public key



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-form-by-public-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-form-by-public-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publickey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-form-by-public-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publickey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publickey` | string | yes | Form public Key |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "avatar": {},
      "editable": true,
      "elements": [
        "string"
      ],
      "isTrashed": true,
      "label": "string",
      "owner": "string",
      "projectID": "string",
      "publicKey": "string",
      "status": "string",
      "statusCondition": {},
      "submissionCount": 1,
      "submissionType": "string",
      "title": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | ID of the form |
| `avatar` | object | form avatar |
| `editable` | boolean |  |
| `elements` | array |  |
| `isTrashed` | boolean |  |
| `label` | string | labels of ids |
| `owner` | string |  |
| `projectID` | string | project ID of project |
| `publicKey` | string |  |
| `status` | string | status of form |
| `statusCondition` | object |  |
| `submissionCount` | number | number of submissions |
| `submissionType` | string | submission types |
| `title` | string | title |
| `workspace` | string | Id of workspace |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/form/public/:publicKey` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-by-public-key.md) for the provider-specific parameters and requirements.

