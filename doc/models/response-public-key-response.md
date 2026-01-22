
# Response Public Key Response

*This model accepts additional fields of type Object.*

## Structure

`ResponsePublicKeyResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PublicKey` | `String` | Required | - | String getPublicKey() | setPublicKey(String publicKey) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "public_key": "public_key0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

