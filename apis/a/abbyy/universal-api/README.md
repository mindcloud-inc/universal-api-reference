# <img src="https://images.mindcloud.co/apps/icons/yeii56tk-rbkxl-hlz9oll-rgb-logo-abbyy_1780947749526.png" alt="Abbyy logo" width="28" height="28"> Abbyy: Universal API

Use ABBYY Cloud OCR SDK to submit OCR jobs, inspect processing tasks, and retrieve recognition results from ABBYY's cloud OCR API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/abbyy/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.abbyy.com/
- **Vendor API docs:** https://support.abbyy.com/hc/en-us/articles/360017269420-API-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abbyy/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Ocr Task

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing OCR task from ABBYY Cloud OCR SDK. |
| [Get Task Status](actions/get-task-status.md) | read | Retrieves the current status of an ABBYY OCR task. |
| [List Finished Tasks](actions/list-finished-tasks.md) | read | Retrieves finished OCR tasks from ABBYY Cloud OCR SDK. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves OCR tasks from ABBYY Cloud OCR SDK. |
| [Process Barcode Field](actions/process-barcode-field.md) | create | Creates an OCR task for a barcode field in ABBYY. |
| [Process Business Card](actions/process-business-card.md) | create | Creates a business card OCR task in ABBYY Cloud OCR SDK. |
| [Process Checkmark Field](actions/process-checkmark-field.md) | create | Creates an OCR task for a checkmark field in ABBYY. |
| [Process Document](actions/process-document.md) | update | Processes submitted images as one document in ABBYY Cloud OCR SDK. |
| [Process Fields](actions/process-fields.md) | update | Processes multiple fields in ABBYY Cloud OCR SDK. |
| [Process Image](actions/process-image.md) | create | Creates an OCR task from an uploaded image in ABBYY. |
| [Process MRZ](actions/process-mrz.md) | create | Creates an OCR task for MRZ data in ABBYY. |
| [Process Text Field](actions/process-text-field.md) | create | Creates an OCR task for a text field in ABBYY. |
| [Submit Image](actions/submit-image.md) | create | Uploads an image to an ABBYY OCR task, creating one if needed. |

