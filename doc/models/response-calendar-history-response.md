
# Response Calendar History Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseCalendarHistoryResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Events` | [`List<Event>`](../../doc/models/event.md) | Required | - | List<Event> getEvents() | setEvents(List<Event> events) |
| `TotalEvents` | `int` | Required | - | int getTotalEvents() | setTotalEvents(int totalEvents) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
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
  "total_events": 12,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

