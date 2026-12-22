# Viewpoint Vista: Search HQ Objects

Search objects found in Viewpoint® Vista™ Headquarters (HQ) programs.

```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-hq-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-hq-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": "company_parameters"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-hq-objects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "object": "company_parameters"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modifiedUtcAfter` | date | no |  |
| `object` | list<string> | yes | Specify the type of Object from the Headquarters V2 Direct API that you'd like to retrieve. One of: `company_parameters`, `compliance_codes`, `compliance_groups`, `contacts`, `countries`, `earn_types`, `escalation_indexes`, `escalation_materials`, `frequency_codes`, `groups`, `hold_codes`, `insurance_codes`, `liability_types`, `material_categories`, `materials`, `payment_terms`, `project_statuses`, `reason_codes`, `reviewer_groups`, `reviewers`, `roles`, `smsa_codes`, `standard_notes`, `tax_codes`, `unit_of_measures`. |
| `modifiedUtcBefore` | date | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/:subscriber_code/vista/:api/2/data/:object/cache/search` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-hq-objects.md) for the provider-specific parameters and requirements.

