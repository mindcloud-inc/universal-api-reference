# REST Countries: Search Countries by Translation



```
POST https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/search-countries-by-translation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a REST Countries `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/search-countries-by-translation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "translation": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/search-countries-by-translation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "translation": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `translation` | string | yes | Translated country name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "altSpellings": [
        "string"
      ],
      "area": 1,
      "borders": [
        "string"
      ],
      "capital": [
        "string"
      ],
      "capitalInfo": {
        "latlng": [
          1
        ]
      },
      "car": {
        "side": "string",
        "signs": [
          "string"
        ]
      },
      "cca2": "string",
      "cca3": "string",
      "ccn3": "string",
      "cioc": "string",
      "coatOfArms": {
        "png": "string",
        "svg": "string"
      },
      "continents": [
        "string"
      ],
      "currencies": {},
      "demonyms": {},
      "fifa": "string",
      "flag": "string",
      "flags": {
        "alt": "string",
        "png": "string",
        "svg": "string"
      },
      "idd": {
        "root": "string",
        "suffixes": [
          "string"
        ]
      },
      "independent": true,
      "landlocked": true,
      "languages": {},
      "latlng": [
        1
      ],
      "maps": {
        "googleMaps": "string",
        "openStreetMaps": "string"
      },
      "name": {
        "common": "Ava Chen",
        "nativeName": {},
        "official": "Ava Chen"
      },
      "population": 1,
      "postalCode": {
        "format": "string",
        "regex": "string"
      },
      "region": "string",
      "startOfWeek": "string",
      "status": "string",
      "subregion": "string",
      "timezones": [
        "string"
      ],
      "tld": [
        "string"
      ],
      "translations": {},
      "unMember": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `altSpellings` | array<string> |  |
| `area` | number |  |
| `borders` | array<string> |  |
| `capital` | array<string> |  |
| `capitalInfo.latlng` | array<number> |  |
| `car.side` | string |  |
| `car.signs` | array<string> |  |
| `cca2` | string |  |
| `cca3` | string |  |
| `ccn3` | string |  |
| `cioc` | string |  |
| `coatOfArms.png` | string |  |
| `coatOfArms.svg` | string |  |
| `continents` | array<string> |  |
| `currencies` | object |  |
| `demonyms` | object |  |
| `fifa` | string |  |
| `flag` | string |  |
| `flags.alt` | string |  |
| `flags.png` | string |  |
| `flags.svg` | string |  |
| `idd.root` | string |  |
| `idd.suffixes` | array<string> |  |
| `independent` | boolean |  |
| `landlocked` | boolean |  |
| `languages` | object |  |
| `latlng` | array<number> |  |
| `maps.googleMaps` | string |  |
| `maps.openStreetMaps` | string |  |
| `name.common` | string |  |
| `name.nativeName` | object |  |
| `name.official` | string |  |
| `population` | number |  |
| `postalCode.format` | string |  |
| `postalCode.regex` | string |  |
| `region` | string |  |
| `startOfWeek` | string |  |
| `status` | string |  |
| `subregion` | string |  |
| `timezones` | array<string> |  |
| `tld` | array<string> |  |
| `translations` | object |  |
| `unMember` | boolean |  |

## Native endpoint

Through the native REST Countries API, this operation is `GET translation/:translation` (base URL `https://restcountries.com/v3.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-countries-by-translation.md) for the provider-specific parameters and requirements.

