
In traditional Event Sourcing, each event is stored in a Stream, which usually represents the Aggregate. However in DCB Event Sourcing, the Aggregate is pretty much eliminated, and the streams are dynamic, governed by the _event types_ and _tags_. In Sara's examples, she describes each event having a _type_ and _domain IDs_. However, here we have given the _domain IDs_ the name _tags_, but the idea is the same.

Each event has a _type_ and a set of _tags_, as well as _data_:

```typescript
const event: EsEvent = {
    type: "courseWasRegistered",
    tags: ["courseId=1234"],
    data: {
        courseID: "1234",
        title: "My course title",
        capacity: 10
    }
}
```

When returned from an event-store, these are wrapped in an EventEnvelope:

```typescript
//Note typically you will never instantiate an EsEventEnvelope as they are returned from the store
const eventEnvelope: EsEventEnvelope = {
    sequencePosition: 1234,
    timestamp: "2024-06-04T20:59:00Z",
    event: {
        type: "courseWasRegistered",
        tags: ["courseId=1234"],
        data: {
            courseID: "1234",
            title: "My course title",
            capacity: 10
        }
    }
}
```
