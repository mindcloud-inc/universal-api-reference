# SurveyMethods: List Email List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/list-email-list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveyMethods `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/list-email-list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailListCode": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/list-email-list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailListCode": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailListCode` | string | yes | SurveyMethods email list code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "custom_field_labels": {
        "label1": "string",
        "label2": "string",
        "label3": "string",
        "label4": "string",
        "label5": "string"
      },
      "email_list": [
        {
          "custom_field_values": {
            "value1": "ava@example.com",
            "value2": "ava@example.com",
            "value3": "ava@example.com",
            "value4": "ava@example.com",
            "value5": "ava@example.com"
          },
          "email": "ava@example.com"
        }
      ],
      "list_type": "string",
      "rowcount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `custom_field_labels` | object |  |
| `custom_field_labels.label1` | string |  |
| `custom_field_labels.label2` | string |  |
| `custom_field_labels.label3` | string |  |
| `custom_field_labels.label4` | string |  |
| `custom_field_labels.label5` | string |  |
| `email_list` | array<object> |  |
| `email_list[].custom_field_values` | object |  |
| `email_list[].custom_field_values.value1` | string |  |
| `email_list[].custom_field_values.value2` | string |  |
| `email_list[].custom_field_values.value3` | string |  |
| `email_list[].custom_field_values.value4` | string |  |
| `email_list[].custom_field_values.value5` | string |  |
| `email_list[].email` | string |  |
| `list_type` | string |  |
| `rowcount` | number |  |
| `status` | string |  |

## Native endpoint

Through the native SurveyMethods API, this operation is `GET /:loginId/:apiKey/emaillists/:emailListCode/` (base URL `https://api.surveymethods.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-list-contacts.md) for the provider-specific parameters and requirements.

