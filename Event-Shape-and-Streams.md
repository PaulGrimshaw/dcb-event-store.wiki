# Event Shape and Streams

In traditional Event Sourcing, each event is stored in a Stream, which usually represents the Aggregate. However, in DCB Event Sourcing, the Aggregate is pretty much eliminated, and the streams are dynamic, governed by the _event types_ and _tags_. In Sara's examples, she describes each event having a _type_ and _domain IDs_. Here, we have given the _domain IDs_ the name _tags_, but the idea is the same.

Each event has a _type_ and a set of _tags_, as well as _data_:

```typescript
const event: EsEvent = {
    type: "courseWasRegistered",
    tags: { courseId: "course-1234" },
    data: {
        title: "My course title",
        capacity: 10
    }
}
