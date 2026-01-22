
# Charging Invoice

*This model accepts additional fields of type Object.*

## Structure

`ChargingInvoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FileName` | `String` | Optional | - | String getFileName() | setFileName(String fileName) |
| `ContentId` | `String` | Optional | - | String getContentId() | setContentId(String contentId) |
| `InvoiceType` | `String` | Optional | - | String getInvoiceType() | setInvoiceType(String invoiceType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "fileName": "fileName0",
  "contentId": "contentId0",
  "invoiceType": "invoiceType0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

