
# Response 1

*This model accepts additional fields of type Object.*

## Structure

`Response1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FleetTelemetryErrorVins` | `List<String>` | Required | - | List<String> getFleetTelemetryErrorVins() | setFleetTelemetryErrorVins(List<String> fleetTelemetryErrorVins) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "fleet_telemetry_error_vins": [
    "fleet_telemetry_error_vins1",
    "fleet_telemetry_error_vins2"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

