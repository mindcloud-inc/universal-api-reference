# <img src="https://images.mindcloud.co/apps/icons/nyckel_1775668650550.png" alt="Nyckel logo" width="28" height="28"> Nyckel: Universal API

Build, run, and improve custom ML functions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nyckel/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nyckel.com/
- **Vendor API docs:** https://www.nyckel.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Functions](actions/list-functions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-functions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in Nyckel. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from Nyckel. |
| [Get Field](actions/get-field.md) | read | Retrieves a field from Nyckel. |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from Nyckel. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in Nyckel. |

### Function

| Action | Operation | Description |
| --- | --- | --- |
| [Create Function](actions/create-function.md) | create | Creates a new function in Nyckel. |
| [Delete Function](actions/delete-function.md) | delete | Deletes an existing function from Nyckel. |
| [Get Function](actions/get-function.md) | read | Retrieves a function from Nyckel. |
| [List Functions](actions/list-functions.md) | read | Retrieves functions from Nyckel. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Nyckel. |
| [Delete Label](actions/delete-label.md) | delete | Deletes an existing label from Nyckel. |
| [Get Label](actions/get-label.md) | read | Retrieves a label from Nyckel. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Nyckel. |
| [Update Label](actions/update-label.md) | update | Updates an existing label in Nyckel. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Function Summary](actions/get-function-summary.md) | read | Retrieves a function summary from Nyckel. |

### Sample

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text Sample](actions/create-text-sample.md) | create | Creates a text sample in Nyckel. |
| [Delete Sample](actions/delete-sample.md) | delete | Deletes an existing sample from Nyckel. |
| [Get Sample](actions/get-sample.md) | read | Retrieves a sample from Nyckel. |
| [List Samples](actions/list-samples.md) | read | Retrieves samples from Nyckel. |

### Sample Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sample Annotation](actions/delete-sample-annotation.md) | delete | Deletes a sample annotation from Nyckel. |
| [Set Sample Annotation](actions/set-sample-annotation.md) | update | Updates a sample annotation in Nyckel. |

