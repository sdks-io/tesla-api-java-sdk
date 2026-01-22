
# Charging Fee

*This model accepts additional fields of type Object.*

## Structure

`ChargingFee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SessionFeeId` | `Integer` | Optional | - | Integer getSessionFeeId() | setSessionFeeId(Integer sessionFeeId) |
| `FeeType` | `String` | Optional | - | String getFeeType() | setFeeType(String feeType) |
| `CurrencyCode` | `String` | Optional | - | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `PricingType` | `String` | Optional | - | String getPricingType() | setPricingType(String pricingType) |
| `RateBase` | `Double` | Optional | - | Double getRateBase() | setRateBase(Double rateBase) |
| `RateTier1` | `Double` | Optional | - | Double getRateTier1() | setRateTier1(Double rateTier1) |
| `RateTier2` | `Double` | Optional | - | Double getRateTier2() | setRateTier2(Double rateTier2) |
| `RateTier3` | `Double` | Optional | - | Double getRateTier3() | setRateTier3(Double rateTier3) |
| `RateTier4` | `Double` | Optional | - | Double getRateTier4() | setRateTier4(Double rateTier4) |
| `UsageBase` | `Double` | Optional | - | Double getUsageBase() | setUsageBase(Double usageBase) |
| `UsageTier1` | `Double` | Optional | - | Double getUsageTier1() | setUsageTier1(Double usageTier1) |
| `UsageTier2` | `Double` | Optional | - | Double getUsageTier2() | setUsageTier2(Double usageTier2) |
| `UsageTier3` | `Double` | Optional | - | Double getUsageTier3() | setUsageTier3(Double usageTier3) |
| `UsageTier4` | `Double` | Optional | - | Double getUsageTier4() | setUsageTier4(Double usageTier4) |
| `TotalBase` | `Double` | Optional | - | Double getTotalBase() | setTotalBase(Double totalBase) |
| `TotalTier1` | `Double` | Optional | - | Double getTotalTier1() | setTotalTier1(Double totalTier1) |
| `TotalTier2` | `Double` | Optional | - | Double getTotalTier2() | setTotalTier2(Double totalTier2) |
| `TotalTier3` | `Double` | Optional | - | Double getTotalTier3() | setTotalTier3(Double totalTier3) |
| `TotalTier4` | `Double` | Optional | - | Double getTotalTier4() | setTotalTier4(Double totalTier4) |
| `TotalDue` | `Double` | Optional | - | Double getTotalDue() | setTotalDue(Double totalDue) |
| `NetDue` | `Double` | Optional | - | Double getNetDue() | setNetDue(Double netDue) |
| `Uom` | `String` | Optional | - | String getUom() | setUom(String uom) |
| `IsPaid` | `Boolean` | Optional | - | Boolean getIsPaid() | setIsPaid(Boolean isPaid) |
| `Status` | `String` | Optional | - | String getStatus() | setStatus(String status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sessionFeeId": 236,
  "feeType": "feeType4",
  "currencyCode": "currencyCode0",
  "pricingType": "pricingType6",
  "rateBase": 226.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

