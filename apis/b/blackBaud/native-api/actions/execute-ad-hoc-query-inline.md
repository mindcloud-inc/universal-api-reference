# Execute Ad-hoc Query Inline with BlackBaud

## Endpoint

- **Method:** `POST`
- **Path:** `alt-anamg/adhocqueries/executions`
- **Base URL:** `https://api.sky.blackbaud.com/`
- **Official documentation:** [Execute Ad-hoc Query Inline](https://developer.blackbaud.com/skyapi/products/altru)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `execute_async` | body | `boolean` | no | Leave false for inline execution. |
| `filter_fields[]` | body | `array` | no | Full filter_fields array from the definition with only the target date values changed. Preserve date_filter_types: IsBetween with two dates needs two SpecificDate entries. |
| `group_filter_fields[]` | body | `array` | no | HAVING predicates from the definition, if present. |
| `limit` | body | `number` | no | Page size; pair with start in the POST body. |
| `max_records` | body | `number` | no | Optional server-side row cap; omit to avoid truncating the month. |
| `query_view_id` | body | `string` | yes | GUID of the query view from the saved definition. |
| `select_fields[]` | body | `array` | yes | Complete output-field array from the definition. |
| `sort_fields[]` | body | `array` | no | Complete sort array from the definition. |
| `start` | body | `number` | no | Zero-based offset. Use 0 for the first page, then increment by the returned page length. |
| `suppress_duplicate_rows` | body | `boolean` | no | Pass the saved definition's suppress_duplicate_rows value for faithful inline execution. |
