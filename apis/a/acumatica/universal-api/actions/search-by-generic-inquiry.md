# Acumatica: Search By Generic Inquiry

Retrieves results from an Acumatica Generic Inquiry exposed through OData.

```
GET https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/search-by-generic-inquiry
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/search-by-generic-inquiry?connectionId=$CONNECTION_ID&limit=25&offset=0&entity=BI-Customer" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0',
  "entity": "BI-Customer"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/search-by-generic-inquiry?${params}`, {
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
| `entity` | list<string> | yes | Choose an inquiry exposed via OData on this connection. Check List Generic Inquiry Schemas for its fields, keys and parameterized name. Example: `BI-Customer`. |
| `select` | string | no | Comma-separated field names from List Generic Inquiry Schemas, using their exact OData spelling. Omit to return all columns. Accepts multiple values as an array. Example: `Account,CustomerName`. |
| `filter` | string | no | OData filter expression using exact field names. Do not filter on fields calculated by a formula in the inquiry. Example: `Account eq 'ABC'`. |
| `orderBy` | string | no | Order by OData field names with asc or desc. For paging, include every key from List Generic Inquiry Schemas as a tie-breaker. Avoid formula fields. Example: `Account asc,AddressID asc`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Acumatica API returns.

## Native endpoint

Through the native Acumatica API, this operation is `GET /t/{{credentials.tenant}}/api/odata/gi/:entity` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-by-generic-inquiry.md) for the provider-specific parameters and requirements.

