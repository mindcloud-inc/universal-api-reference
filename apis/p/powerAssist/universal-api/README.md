# <img src="https://images.mindcloud.co/apps/icons/power-assist-icon_1778173392378.png" alt="Power Assist logo" width="28" height="28"> Power Assist: Universal API

Power Assist provides utility and data-manipulation actions for arrays, strings, math, type checks, and validation through Elevate Digital's RapidAPI-backed API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/powerAssist/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://elevate-digital.com/powerassist/
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/powerassist/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Clean Whitespace](actions/clean-whitespace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/clean-whitespace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "string": "string"
  }
}'
```

## Actions (24)

### Any Match Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check Any Array Item](actions/check-any-array-item.md) | read | Checks whether any array item matches in Power Assist. |

### Array After Removal

| Action | Operation | Description |
| --- | --- | --- |
| [Remove First Array Item](actions/remove-first-array-item.md) | read | Removes the first matching array item with Power Assist. |

### Average Result

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Average](actions/calculate-average.md) | read | Calculates an average with Power Assist. |

### Cleaned String

| Action | Operation | Description |
| --- | --- | --- |
| [Clean Whitespace](actions/clean-whitespace.md) | read | Cleans whitespace in a string with Power Assist. |

### Email Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validates an email address with Power Assist. |

### Escaped Html

| Action | Operation | Description |
| --- | --- | --- |
| [Escape HTML](actions/escape-html.md) | read | Escapes HTML characters with Power Assist. |

### Every Match Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check Every Array Item](actions/check-every-array-item.md) | read | Checks whether every array item matches in Power Assist. |

### Filtered Array

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Array](actions/filter-array.md) | read | Filters an array with Power Assist. |

### First Matching Item

| Action | Operation | Description |
| --- | --- | --- |
| [Find First Array Item](actions/find-first-array-item.md) | read | Finds the first matching array item with Power Assist. |

### Grouped Array

| Action | Operation | Description |
| --- | --- | --- |
| [Group Array By Property](actions/group-array-by-property.md) | read | Groups an array by property with Power Assist. |

### Median Result

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Median](actions/calculate-median.md) | read | Calculates a median with Power Assist. |

### Plain Text

| Action | Operation | Description |
| --- | --- | --- |
| [Strip HTML](actions/strip-html.md) | read | Strips HTML from a string with Power Assist. |

### Prepended Array

| Action | Operation | Description |
| --- | --- | --- |
| [Prepend To Array](actions/prepend-to-array.md) | read | Prepends a value to an array with Power Assist. |

### Regex Replacement Result

| Action | Operation | Description |
| --- | --- | --- |
| [Replace Text With Regex](actions/replace-text-with-regex.md) | read | Replaces text by regex in Power Assist. |

### Replacement Result

| Action | Operation | Description |
| --- | --- | --- |
| [Replace All Text](actions/replace-all-text.md) | read | Replaces all matching text with Power Assist. |

### Slugified String

| Action | Operation | Description |
| --- | --- | --- |
| [Slugify String](actions/slugify-string.md) | read | Converts a string into a slug with Power Assist. |

### Sorted Array

| Action | Operation | Description |
| --- | --- | --- |
| [Sort Array](actions/sort-array.md) | read | Sorts an array with Power Assist. |

### Sorted Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Sort Array By Property](actions/sort-array-by-property.md) | read | Sorts an array by property with Power Assist. |

### String Chunks

| Action | Operation | Description |
| --- | --- | --- |
| [Chop String](actions/chop-string.md) | read | Chops a string into chunks with Power Assist. |

### String Parts

| Action | Operation | Description |
| --- | --- | --- |
| [Split String Into Words](actions/split-string-into-words.md) | read | Splits a string into words with Power Assist. |

### Substring Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Substring Instances](actions/count-substring-instances.md) | read | Counts substring matches with Power Assist. |

### Trimmed String

| Action | Operation | Description |
| --- | --- | --- |
| [Trim String](actions/trim-string.md) | read | Trims a string with Power Assist. |

### Unescaped Html

| Action | Operation | Description |
| --- | --- | --- |
| [Unescape HTML](actions/unescape-html.md) | read | Unescapes HTML entities with Power Assist. |

### Word Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Words](actions/count-words.md) | read | Counts words in a string with Power Assist. |

