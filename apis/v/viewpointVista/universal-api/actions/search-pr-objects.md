# Viewpoint Vista: Search PR Objects

Search objects found in Viewpoint® Vista™ Payroll (PR) programs.

```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-pr-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-pr-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": "automatic_earnings"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-pr-objects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "object": "automatic_earnings"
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
| `object` | list<string> | yes | Specify the type of Object from the User Defined Tables V2 Direct API that you'd like to retrieve. One of: `automatic_earnings`, `class_templates`, `classes`, `company_parameters`, `craft_templates`, `crafts`, `crews`, `dedn_liab_codes`, `departments`, `earning_codes`, `employee_daily_times`, `employee_dedn_liabs`, `employee_leave_history`, `employee_leaves`, `employees`, `employees_lite`, `groups`, `insurance_codes`, `leave_batch_entries`, `leave_batches`, `leave_codes`, `locals`, `pay_periods`, `pay_sequences`, `race_codes`, `states`, `templates`, `time_batch_entries`, `time_batches`, `time_entries`. |
| `modifiedUtcBefore` | date | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/:subscriber_code/vista/:api/2/data/:object/cache/search` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pr-objects.md) for the provider-specific parameters and requirements.

