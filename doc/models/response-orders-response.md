
# Response Orders Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseOrdersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `VehicleMapId` | `int` | Required | - | int getVehicleMapId() | setVehicleMapId(int vehicleMapId) |
| `ReferenceNumber` | `String` | Required | - | String getReferenceNumber() | setReferenceNumber(String referenceNumber) |
| `Vin` | `String` | Required | - | String getVin() | setVin(String vin) |
| `OrderStatus` | `String` | Required | - | String getOrderStatus() | setOrderStatus(String orderStatus) |
| `OrderSubstatus` | `String` | Required | - | String getOrderSubstatus() | setOrderSubstatus(String orderSubstatus) |
| `ModelCode` | `String` | Required | - | String getModelCode() | setModelCode(String modelCode) |
| `CountryCode` | `String` | Required | - | String getCountryCode() | setCountryCode(String countryCode) |
| `Locale` | `String` | Required | - | String getLocale() | setLocale(String locale) |
| `MktOptions` | `String` | Required | - | String getMktOptions() | setMktOptions(String mktOptions) |
| `IsB2B` | `boolean` | Required | - | boolean getIsB2B() | setIsB2B(boolean isB2B) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "vehicleMapId": 198,
  "referenceNumber": "referenceNumber2",
  "vin": "vin8",
  "orderStatus": "orderStatus6",
  "orderSubstatus": "orderSubstatus2",
  "modelCode": "modelCode6",
  "countryCode": "countryCode6",
  "locale": "locale6",
  "mktOptions": "mktOptions2",
  "isB2b": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

