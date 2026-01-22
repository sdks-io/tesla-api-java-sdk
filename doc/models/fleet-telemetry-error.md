
# Fleet Telemetry Error

*This model accepts additional fields of type Object.*

## Structure

`FleetTelemetryError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Error` | `String` | Required | - | String getError() | setError(String error) |
| `Vin` | `String` | Required | - | String getVin() | setVin(String vin) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "name2",
  "error": "error6",
  "vin": "vin6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

