
# Signaling

*This model accepts additional fields of type Object.*

## Structure

`Signaling`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Enabled` | `boolean` | Required | - | boolean getEnabled() | setEnabled(boolean enabled) |
| `SubscribeConnectivity` | `boolean` | Required | - | boolean getSubscribeConnectivity() | setSubscribeConnectivity(boolean subscribeConnectivity) |
| `UseAuthToken` | `boolean` | Required | - | boolean getUseAuthToken() | setUseAuthToken(boolean useAuthToken) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "enabled": false,
  "subscribe_connectivity": false,
  "use_auth_token": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

