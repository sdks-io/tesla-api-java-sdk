
# Fleet Telemetry Jws Request

*This model accepts additional fields of type Object.*

## Structure

`FleetTelemetryJwsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Optional | - | String getToken() | setToken(String token) |
| `Vins` | `List<String>` | Optional | - | List<String> getVins() | setVins(List<String> vins) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "token": "token8",
  "vins": [
    "vins0",
    "vins9",
    "vins8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

