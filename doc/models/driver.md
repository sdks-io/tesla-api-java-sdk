
# Driver

*This model accepts additional fields of type Object.*

## Structure

`Driver`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MyTeslaUniqueId` | `Integer` | Optional | - | Integer getMyTeslaUniqueId() | setMyTeslaUniqueId(Integer myTeslaUniqueId) |
| `UserId` | `Integer` | Optional | - | Integer getUserId() | setUserId(Integer userId) |
| `UserIdS` | `String` | Optional | - | String getUserIdS() | setUserIdS(String userIdS) |
| `VaultUuid` | `String` | Optional | - | String getVaultUuid() | setVaultUuid(String vaultUuid) |
| `DriverFirstName` | `String` | Optional | - | String getDriverFirstName() | setDriverFirstName(String driverFirstName) |
| `DriverLastName` | `String` | Optional | - | String getDriverLastName() | setDriverLastName(String driverLastName) |
| `GranularAccess` | `Object` | Optional | - | Object getGranularAccess() | setGranularAccess(Object granularAccess) |
| `ActivePubkeys` | `List<String>` | Optional | - | List<String> getActivePubkeys() | setActivePubkeys(List<String> activePubkeys) |
| `PublicKey` | `String` | Optional | - | String getPublicKey() | setPublicKey(String publicKey) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "my_tesla_unique_id": 40,
  "user_id": 64,
  "user_id_s": "user_id_s4",
  "vault_uuid": "vault_uuid0",
  "driver_first_name": "driver_first_name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

