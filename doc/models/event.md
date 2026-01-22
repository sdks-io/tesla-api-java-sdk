
# Event

*This model accepts additional fields of type Object.*

## Structure

`Event`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Timestamp` | `LocalDateTime` | Required | - | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Duration` | `int` | Required | - | int getDuration() | setDuration(int duration) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "timestamp": "2016-03-13T12:52:32.123Z",
  "duration": 40,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

