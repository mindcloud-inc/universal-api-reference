# Bedrijfsdata.nl: Find Company Vacancies



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/find-company-vacancies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/find-company-vacancies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/find-company-vacancies/run', {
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
| `coc` | string | no | Dutch Chamber of Commerce number used to find vacancies. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ago": 1,
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "found": 1,
      "latest": 1,
      "monthlyCredits": 1,
      "product": "string",
      "status": "string",
      "vacancies": [
        {
          "active": 1,
          "coc": "string",
          "company": "string",
          "date": "2026-05-07T12:00:00.000Z",
          "domain": "string",
          "id": "string",
          "logo": "string",
          "rank": 1,
          "time": "2026-05-07T12:00:00.000Z",
          "title": "string",
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ago` | number |  |
| `creditsUsed` | number |  |
| `creditsUsedMonth` | number |  |
| `found` | number |  |
| `latest` | number |  |
| `monthlyCredits` | number |  |
| `product` | string |  |
| `status` | string |  |
| `vacancies[].active` | number |  |
| `vacancies[].coc` | string |  |
| `vacancies[].company` | string |  |
| `vacancies[].date` | date |  |
| `vacancies[].domain` | string |  |
| `vacancies[].id` | string |  |
| `vacancies[].logo` | string |  |
| `vacancies[].rank` | number |  |
| `vacancies[].time` | date |  |
| `vacancies[].title` | string |  |
| `vacancies[].url` | string |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /vacancies` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-company-vacancies.md) for the provider-specific parameters and requirements.

