
# Response Fleet Telemetry Errors Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseFleetTelemetryErrorsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FleetTelemetryErrors` | [`List<FleetTelemetryError>`](../../doc/models/fleet-telemetry-error.md) | Required | - | List<FleetTelemetryError> getFleetTelemetryErrors() | setFleetTelemetryErrors(List<FleetTelemetryError> fleetTelemetryErrors) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "fleet_telemetry_errors": [
    {
      "name": "name8",
      "error": "error2",
      "vin": "vin8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

