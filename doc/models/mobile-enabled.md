
# Mobile Enabled

*This model accepts additional fields of type Object.*

## Structure

`MobileEnabled`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | `Boolean` | Optional | - | Boolean getResult() | setResult(Boolean result) |
| `Reason` | `String` | Optional | - | String getReason() | setReason(String reason) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "result": false,
  "reason": "reason2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

