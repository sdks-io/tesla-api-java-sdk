
# Enterprise Payer Request

*This model accepts additional fields of type Object.*

## Structure

`EnterprisePayerRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Role` | `String` | Required | - | String getRole() | setRole(String role) |
| `FederationId` | `String` | Optional | - | String getFederationId() | setFederationId(String federationId) |
| `AccountId` | `String` | Optional | - | String getAccountId() | setAccountId(String accountId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "role": "role0",
  "federation_id": "federation_id0",
  "account_id": "account_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

