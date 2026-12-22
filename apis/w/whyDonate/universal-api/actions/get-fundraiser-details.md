# WhyDonate: Get Fundraiser Details



```
POST https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/get-fundraiser-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhyDonate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/get-fundraiser-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "save-the-children"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/get-fundraiser-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "save-the-children"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Fundraiser slug used by WhyDonate public pages and widgets. Example: `save-the-children`. |
| `language` | string | no | Language code passed by the WhyDonate widget when fetching fundraiser details. Default: `en`. Example: `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountTarget": 1,
      "category": {
        "name": "Ava Chen"
      },
      "currencyCode": "string",
      "currencySymbol": "string",
      "donation": {
        "amount": 1,
        "count": 1
      },
      "id": 1,
      "isDraft": true,
      "isOpened": true,
      "languageCode": "string",
      "location": {
        "locationName": "Ava Chen"
      },
      "profile": {
        "image": "string",
        "name": "Ava Chen"
      },
      "slug": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountTarget` | number |  |
| `category.name` | string |  |
| `currencyCode` | string |  |
| `currencySymbol` | string |  |
| `donation.amount` | number |  |
| `donation.count` | number |  |
| `id` | number |  |
| `isDraft` | boolean |  |
| `isOpened` | boolean |  |
| `languageCode` | string |  |
| `location.locationName` | string |  |
| `profile.image` | string |  |
| `profile.name` | string |  |
| `slug` | string |  |
| `title` | string |  |

## Native endpoint

Through the native WhyDonate API, this operation is `GET /fundraiser/get` (base URL `https://fundraiser.whydonate.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fundraiser-details.md) for the provider-specific parameters and requirements.

