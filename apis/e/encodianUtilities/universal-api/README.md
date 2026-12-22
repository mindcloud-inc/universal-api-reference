# <img src="https://images.mindcloud.co/apps/icons/encodian_1777558985711.jpeg" alt="Encodian - Utilities logo" width="28" height="28"> Encodian - Utilities: Universal API

Use Encodian Flowr Utilities to format dates, transform text, validate values, extract data with regex, and manipulate arrays through Encodian's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianUtilities/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/flowr
- **Vendor API docs:** https://support.encodian.com/hc/en-gb/articles/13253632800284-Direct-API-Integration

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Utilities - Array Add Items](actions/utilities-array-add-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-array-add-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": "string",
    "items": "string",
    "itemPosition": "Last"
  }
}'
```

## Actions (24)

### Array Add Items Result

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Array Add Items](actions/utilities-array-add-items.md) | read |  |

### Array Contains Value Result

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Array Contains Value](actions/utilities-array-contains-value.md) | read |  |

### Array Count

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Array Count Items](actions/utilities-array-count-items.md) | read |  |

### Calculated Date

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Calculate Date](actions/utilities-calculate-date.md) | read |  |

### Clean Text

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Clean Text](actions/utilities-clean-text.md) | read |  |

### Concatenated Text

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Concatenate Text](actions/utilities-concatenate-text.md) | read |  |

### Date Time Difference

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Get Date and Time Difference](actions/utilities-get-date-and-time-difference.md) | read |  |

### Deduplicated Array

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Array Remove Duplicates](actions/utilities-array-remove-duplicates.md) | read |  |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Validate Email Address](actions/utilities-validate-email-address.md) | read |  |

### Extracted Email Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Extract Email Addresses from Text](actions/utilities-extract-email-addresses-from-text.md) | read |  |

### Extracted Text

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Extract Text between Values](actions/utilities-extract-text-between-values.md) | read |  |

### Extracted Urls

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Extract URLs from Text](actions/utilities-extract-urls-from-text.md) | read |  |

### Formatted Date

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Format Date](actions/utilities-format-date.md) | read |  |

### Formatted Text

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Format Text Case](actions/utilities-format-text-case.md) | read |  |

### Guid

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Create GUID](actions/utilities-create-guid.md) | create |  |

### Guid Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Validate GUID](actions/utilities-validate-guid.md) | read |  |

### Json Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Validate JSON](actions/utilities-validate-json.md) | read |  |

### Split Text Values

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Split Text](actions/utilities-split-text.md) | read |  |

### Text Comparison

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Compare Text](actions/utilities-compare-text.md) | read |  |

### Text Contains Value

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Text Contains Value](actions/utilities-text-contains-value.md) | read |  |

### Text Replacement

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Replace Value with Text](actions/utilities-replace-value-with-text.md) | read |  |

### Text Without Whitespace

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Remove Whitespace from Text](actions/utilities-remove-whitespace-from-text.md) | read |  |

### Trimmed Text

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Trim Text](actions/utilities-trim-text.md) | read |  |

### Url Syntax Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Utilities - Validate URL Syntax](actions/utilities-validate-url-syntax.md) | read |  |

