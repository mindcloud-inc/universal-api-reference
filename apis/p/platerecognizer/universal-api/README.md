# <img src="https://images.mindcloud.co/apps/icons/orig_1775582715535.jpeg" alt="Platerecognizer logo" width="28" height="28"> Platerecognizer: Universal API

Production-ready wrapper for Plate Recognizer cloud APIs across Snapshot, OCR, VIN ID, VisionAlert, Stream Cloud, and Blur with apiKey auth.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/platerecognizer/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://platerecognizer.com
- **Vendor API docs:** https://guides.platerecognizer.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Statistics](actions/get-statistics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platerecognizer/actions/get-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Blur Result

| Action | Operation | Description |
| --- | --- | --- |
| [Blur Plates And Faces In Image](actions/blur-plates-and-faces-in-image.md) | read | Blurs plates and faces in an image with Plate Recognizer. |

### Camera Monitoring Log

| Action | Operation | Description |
| --- | --- | --- |
| [Create Camera Monitoring Log](actions/create-camera-monitoring-log.md) | create | Creates a camera monitoring log in Plate Recognizer VisionAlert. |

### Ocr Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Text From Image](actions/extract-text-from-image.md) | read | Extracts text from an image with Plate Recognizer OCR. |

### Plate Recognition

| Action | Operation | Description |
| --- | --- | --- |
| [Read Number Plates From Image](actions/read-number-plates-from-image.md) | read | Reads vehicle number plates from an image with Plate Recognizer. |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get OCR Statistics](actions/get-ocr-statistics.md) | read | Retrieves your Plate Recognizer OCR usage statistics. |
| [Get Statistics](actions/get-statistics.md) | read | Retrieves your Plate Recognizer Snapshot usage statistics. |
| [Get VIN Statistics](actions/get-vin-statistics.md) | read | Retrieves your Plate Recognizer VIN ID usage statistics. |

### Video Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Video For Stream Cloud](actions/upload-video-for-stream-cloud.md) | create | Uploads a video to Plate Recognizer Stream Cloud. |

### Vin

| Action | Operation | Description |
| --- | --- | --- |
| [Read VIN From Image](actions/read-vin-from-image.md) | read | Reads a VIN from an image with Plate Recognizer. |

