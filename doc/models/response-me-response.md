
# Response Me Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseMeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Email` | `String` | Required | - | String getEmail() | setEmail(String email) |
| `FullName` | `String` | Required | - | String getFullName() | setFullName(String fullName) |
| `ProfileImageUrl` | `String` | Required | - | String getProfileImageUrl() | setProfileImageUrl(String profileImageUrl) |
| `VaultUuid` | `UUID` | Required | - | UUID getVaultUuid() | setVaultUuid(UUID vaultUuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "email": "email4",
  "full_name": "full_name8",
  "profile_image_url": "profile_image_url8",
  "vault_uuid": "000013ee-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

