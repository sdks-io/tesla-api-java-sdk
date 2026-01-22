
# Charging History Item

*This model accepts additional fields of type Object.*

## Structure

`ChargingHistoryItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SessionId` | `int` | Required | - | int getSessionId() | setSessionId(int sessionId) |
| `Vin` | `String` | Required | - | String getVin() | setVin(String vin) |
| `SiteLocationName` | `String` | Optional | - | String getSiteLocationName() | setSiteLocationName(String siteLocationName) |
| `ChargeStartDateTime` | `LocalDateTime` | Optional | - | LocalDateTime getChargeStartDateTime() | setChargeStartDateTime(LocalDateTime chargeStartDateTime) |
| `ChargeStopDateTime` | `LocalDateTime` | Optional | - | LocalDateTime getChargeStopDateTime() | setChargeStopDateTime(LocalDateTime chargeStopDateTime) |
| `UnlatchDateTime` | `LocalDateTime` | Optional | - | LocalDateTime getUnlatchDateTime() | setUnlatchDateTime(LocalDateTime unlatchDateTime) |
| `CountryCode` | `String` | Optional | - | String getCountryCode() | setCountryCode(String countryCode) |
| `Fees` | [`List<ChargingFee>`](../../doc/models/charging-fee.md) | Optional | - | List<ChargingFee> getFees() | setFees(List<ChargingFee> fees) |
| `BillingType` | `String` | Optional | - | String getBillingType() | setBillingType(String billingType) |
| `Invoices` | [`List<ChargingInvoice>`](../../doc/models/charging-invoice.md) | Optional | - | List<ChargingInvoice> getInvoices() | setInvoices(List<ChargingInvoice> invoices) |
| `VehicleMakeType` | `String` | Optional | - | String getVehicleMakeType() | setVehicleMakeType(String vehicleMakeType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sessionId": 16,
  "vin": "vin0",
  "siteLocationName": "siteLocationName8",
  "chargeStartDateTime": "2016-03-13T12:52:32.123Z",
  "chargeStopDateTime": "2016-03-13T12:52:32.123Z",
  "unlatchDateTime": "2016-03-13T12:52:32.123Z",
  "countryCode": "countryCode8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

