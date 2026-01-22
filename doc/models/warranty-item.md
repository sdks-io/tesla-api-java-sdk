
# Warranty Item

*This model accepts additional fields of type Object.*

## Structure

`WarrantyItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `WarrantyType` | `String` | Optional | - | String getWarrantyType() | setWarrantyType(String warrantyType) |
| `WarrantyDisplayName` | `String` | Optional | - | String getWarrantyDisplayName() | setWarrantyDisplayName(String warrantyDisplayName) |
| `ExpirationDate` | `LocalDateTime` | Optional | - | LocalDateTime getExpirationDate() | setExpirationDate(LocalDateTime expirationDate) |
| `ExpirationOdometer` | `Integer` | Optional | - | Integer getExpirationOdometer() | setExpirationOdometer(Integer expirationOdometer) |
| `OdometerUnit` | `String` | Optional | - | String getOdometerUnit() | setOdometerUnit(String odometerUnit) |
| `WarrantyExpiredOn` | `String` | Optional | - | String getWarrantyExpiredOn() | setWarrantyExpiredOn(String warrantyExpiredOn) |
| `CoverageAgeInYears` | `Integer` | Optional | - | Integer getCoverageAgeInYears() | setCoverageAgeInYears(Integer coverageAgeInYears) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "warrantyType": "warrantyType8",
  "warrantyDisplayName": "warrantyDisplayName0",
  "expirationDate": "2016-03-13T12:52:32.123Z",
  "expirationOdometer": 224,
  "odometerUnit": "odometerUnit6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

