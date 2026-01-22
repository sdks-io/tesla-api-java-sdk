
# Public Key Response

*This model accepts additional fields of type Object.*

## Structure

`PublicKeyResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`ResponsePublicKeyResponse`](../../doc/models/response-public-key-response.md) | Required | - | ResponsePublicKeyResponse getResponse() | setResponse(ResponsePublicKeyResponse response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "public_key": "public_key6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

