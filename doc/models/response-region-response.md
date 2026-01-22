
# Response Region Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseRegionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Region` | `String` | Required | - | String getRegion() | setRegion(String region) |
| `FleetApiBaseUrl` | `String` | Required | - | String getFleetApiBaseUrl() | setFleetApiBaseUrl(String fleetApiBaseUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "region": "region0",
  "fleet_api_base_url": "fleet_api_base_url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

