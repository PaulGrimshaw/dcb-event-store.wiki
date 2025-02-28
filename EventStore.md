# Querying events

The Event Store can be queried by event type and tags, e.g.:

```typescript
const esQuery = { eventTypes: ["courseWasRegistered"], tags: ["courseId=1234"] }
for await (const eventEnvelope of eventStore.read(query)) {
    console.log(eventEnvelope)
}
```

# Appending events

When event(s) are appended to the store, a second parameter, an _AppendCondition_ can be supplied. This can contain an array of queries that were used to build any write models, as well as the _last sequence number seen_. This will ensure no new _relevant_ events are added in a race condition that would invalidate the append.

This library is simply a few functions to simplify the management of these concepts, and it is best explained with some examples.