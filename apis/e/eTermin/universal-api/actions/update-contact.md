# eTermin: Update Contact

Updates an existing contact in eTermin.

```
POST https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/update-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eTermin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/update-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/update-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `salutation` | string | no | Salutation of the person. |
| `title` | string | no | Title of the person. |
| `lastname` | string | no | Lastname of the person. |
| `birthday` | string | no | Birthday of the person. |
| `email` | string | no | E-Mail of the person. |
| `phone` | string | no | Phone of the person. |
| `company` | string | no | Company of the person (make sure this field exists in your account) |
| `street` | string | no | Street of the person. |
| `zip` | string | no | Zip of the person. |
| `city` | string | no | City of the person. |
| `state` | string | no | State of the person. |
| `country` | string | no | Country of the person. |
| `customernumber` | string | no | ID of the person. |
| `loginid` | string | no | Sets the loginID for the contact (if Login is used on Bookingpage). |
| `password` | string | no | Sets the initial password for the contact. |
| `newsletter` | boolean | no | Opts the contact into the newsletter. |
| `additional1` | string | no | Additional appointment field 1. |
| `additional2` | string | no | Additional appointment field 2. |
| `additional3` | string | no | Additional appointment field 3. |
| `additional4` | string | no | Additional appointment field 4. |
| `additional5` | string | no | Additional appointment field 5. |
| `additional6` | string | no | Additional appointment field 6. |
| `additional7` | string | no | Additional appointment field 7. |
| `additional8` | string | no | Additional appointment field 8. |
| `additional9` | string | no | Additional appointment field 9. |
| `additional10` | string | no | Additional appointment field 10. |
| `additional11` | string | no | Additional appointment field 11. |
| `additional12` | string | no | Additional appointment field 12. |
| `additional13` | string | no | Additional appointment field 13. |
| `additional14` | string | no | Additional appointment field 14. |
| `additional15` | string | no | Additional appointment field 15. |
| `additional16` | string | no | Additional appointment field 16. |
| `additional17` | string | no | Additional appointment field 17. |
| `additional18` | string | no | Additional appointment field 18. |
| `additional19` | string | no | Additional appointment field 19. |
| `additional20` | string | no | Additional appointment field 20. |
| `tags` | string | no | Tags of the person. To add multiple tags use a comma (,) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": 1,
      "statusMsg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | number |  |
| `statusMsg` | string |  |

## Native endpoint

Through the native eTermin API, this operation is `PUT /api/contact` (base URL `https://www.etermin.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact.md) for the provider-specific parameters and requirements.

