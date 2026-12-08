# Xcelerator: Get Package Types



```
GET https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-package-types
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Xcelerator `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-package-types?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-package-types?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountNumber` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountNo": "string",
      "height": 1,
      "id": 1,
      "length": 1,
      "package": "string",
      "weight": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountNo` | string |  |
| `height` | number |  |
| `id` | number |  |
| `length` | number |  |
| `package` | string |  |
| `weight` | number |  |
| `width` | number |  |

## Native endpoint

Through the native Xcelerator API, this operation is `GET v4/PackageType/GetPackageTypes` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package-types.md) for the provider-specific parameters and requirements.

