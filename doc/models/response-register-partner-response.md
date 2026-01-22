
# Response Register Partner Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseRegisterPartnerResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ClientId` | `String` | Required | - | String getClientId() | setClientId(String clientId) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `Domain` | `String` | Required | - | String getDomain() | setDomain(String domain) |
| `Ca` | `String` | Optional | - | String getCa() | setCa(String ca) |
| `CreatedAt` | `LocalDateTime` | Required | - | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `UpdatedAt` | `LocalDateTime` | Required | - | LocalDateTime getUpdatedAt() | setUpdatedAt(LocalDateTime updatedAt) |
| `EnterpriseTier` | `String` | Required | - | String getEnterpriseTier() | setEnterpriseTier(String enterpriseTier) |
| `AccountId` | `String` | Required | - | String getAccountId() | setAccountId(String accountId) |
| `Issuer` | `String` | Optional | - | String getIssuer() | setIssuer(String issuer) |
| `Csr` | `String` | Optional | - | String getCsr() | setCsr(String csr) |
| `CsrUpdatedAt` | `LocalDateTime` | Optional | - | LocalDateTime getCsrUpdatedAt() | setCsrUpdatedAt(LocalDateTime csrUpdatedAt) |
| `PublicKey` | `String` | Required | - | String getPublicKey() | setPublicKey(String publicKey) |
| `PublicKeyHash` | `String` | Required | - | String getPublicKeyHash() | setPublicKeyHash(String publicKeyHash) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "client_id": "client_id6",
  "name": "name4",
  "description": "description4",
  "domain": "domain0",
  "ca": "ca8",
  "created_at": "2016-03-13T12:52:32.123Z",
  "updated_at": "2016-03-13T12:52:32.123Z",
  "enterprise_tier": "enterprise_tier8",
  "account_id": "account_id6",
  "issuer": "issuer4",
  "csr": "csr6",
  "csr_updated_at": "2016-03-13T12:52:32.123Z",
  "public_key": "public_key2",
  "public_key_hash": "public_key_hash2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

