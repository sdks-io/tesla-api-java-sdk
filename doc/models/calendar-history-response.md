
# Calendar History Response

*This model accepts additional fields of type Object.*

## Structure

`CalendarHistoryResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`ResponseCalendarHistoryResponse`](../../doc/models/response-calendar-history-response.md) | Required | - | ResponseCalendarHistoryResponse getResponse() | setResponse(ResponseCalendarHistoryResponse response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "events": [
      {
        "timestamp": "2016-03-13T12:52:32.123Z",
        "duration": 68,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "total_events": 236,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

