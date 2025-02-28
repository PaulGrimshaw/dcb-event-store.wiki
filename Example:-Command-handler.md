An example of a command handler to register a new course is outlined below in its simplest form. This involves a Decision Model to check that a Course with the same ID does not already exist prior to publishing a new event:

# Event to be stored
Let's introduce an event, implemented as a class here (class is an optional approach). It takes a _courseId_, _title_ and _capacity_ in the constructor.

```typescript
export class CourseWasRegisteredEvent implements EsEvent {
    public type: "courseWasRegistered" = "courseWasRegistered"
    public tags: Tags
    public data: { courseId: string, title: string; capacity: number }

    constructor({ courseId, title, capacity }: { courseId: string; title: string; capacity: number }) {
        this.tags = Tags.fromObj({ courseId })  //helper to convert object to list of strings in format `<key>=<value>`
        this.data = { courseId, title, capacity }
    }
}
```

# Decision model

The decision model (_EventHandlerWithState_) is an object that defines what events are of interest, what the default state should be and how any event seen by the handler affect that state.

This example _DecisionModel_ is interested only in _courseWasRegistered_ event for courses with Id `1234`. The handler has a "default state" (_init_) of `false` (doesn't exist). Every time a _courseWasRegistered_ is received, this state is changed to `true`.

Each eventHandler function (e.g. `courseWasRegistered`) receives the eventEnvelope and the current state, and returns the new state. Note here we have not used either of these parameters (in fact they could be omitted)

```typescript
const courseExists = (
    courseId: string
): EventHandlerWithState<{
    state: boolean
    tagFilter: Tags
    eventHandlers: CourseWasRegisteredEvent
}> => ({
    tagFilter: Tags.fromObj({ courseId: "course-1234" }),
    init: false,
    when: {
        courseWasRegistered: (eventEvenlope, state) => true
    }
})
```

For convenenience, we can wrap the construction of this _DecisionModel_ in a closure, passing in the _tags_ to filter (e.g. `courseId`):

```typescript
export const CourseExists = (
    courseId: string
): EventHandlerWithState<{
    state: boolean
    tagFilter: Tags
    eventHandlers: CourseWasRegisteredEvent
}> => ({
    tagFilter: Tag.fromObj({ courseId }),
    init: false,
    when: {
        courseWasRegistered: () => true
    }
})

const courseExists = CourseExists("1234")
```

# Command handler:

We can use our _buildDecisionModel_ function to rebuild the _DecisionModel_, check its state and append the events:

```typescript
const registerCourseCommandHandler = async (course: { id: string; title: string; capacity: number }) => {
    const { id, title, capacity } = course
    const { state, appendCondition } = await buildDecisionModel(eventStore, {
        courseExists: CourseExists(id)
    })

    if (state.courseExists) throw new Error(`Course with id ${id} already exists`)

    try {
        await eventStore.append(new CourseWasRegisteredEvent({ courseId: id, title, capacity }), appendCondition)
    } catch (err) {
        //Check error and retry/report in case of a race condition
    }
}
```

The `buildDecisionModel` function will take care of deciding which events each handler requires, efficiently querying the event store and applying them to the state. It returns a pre-built _AppendCondition_ that can be passed with the subsequent `append` method.

In this example, the `append` would fail if another user created a course with the ID `course-1234` _after_ the build of the DecisionModel but _before_ the append.

This is one of the guarantees the library provides.

# Multiple DecisionModels

Often you will have multiple checks to do. We advise you separate each of these checks into small, granular _DecisionModels_ each with its own dedicated purpose.

For example here is another _DecisionModel_ to check the existing capacity of a course:

```typescript
export const CourseCapacity = (
    courseId: string
): EventHandlerWithState<{
    state: { subscriberCount: number; capacity: number }
    eventHandlers:
        | CourseWasRegisteredEvent
        | CourseCapacityWasChangedEvent
        | StudentWasSubscribedEvent
        | StudentWasUnsubscribedEvent
}> => ({
    tagFilter: Tags.fromObj({ courseId }),
    init: { subscriberCount: 0, capacity: 0 },
    when: {
        courseWasRegistered: ({ event }) => ({
            capacity: event.data.capacity,
            subscriberCount: 0
        }),
        courseCapacityWasChanged: ({ event }, { subscriberCount }) => ({
            subscriberCount,
            capacity: event.data.newCapacity
        }),
        studentWasSubscribed: (eventEnvelope, { capacity, subscriberCount }) => ({
            subscriberCount: subscriberCount + 1,
            capacity
        }),
        studentWasUnsubscribed: (eventEnvelope, { capacity, subscriberCount }) => ({
            subscriberCount: subscriberCount - 1,
            capacity
        })
    }
})
```

This model handles 4 different types of events, and is filtered to `courseId` as well. Note each event handler receives the `eventEnvelope` and the `currentState`, and returns the new state.

The command handler to subscribe a student might check for both existence of the course, and to check there is remaining capacity:

```typescript
const subscribeStudentToCourse: async ({ courseId, studentId }) => {
    const { state, appendCondition } = await buildDecisionModel(eventStore, {
        courseExists: CourseExists(courseId),
        courseCapacity: CourseCapacity(courseId)
    })

    if (!state.courseExists) throw new Error(`Course ${courseId} doesn't exist.`)

    if (state.courseCapacity.subscriberCount >= state.courseCapacity.capacity)
        throw new Error(`Course ${courseId} is full.`)

    try {
        await eventStore.append({ courseId, studentId }), appendCondition)
    } catch (err) {
        //Check error and retry/report in case of a race condition
    }
}
```

In this case the library still guarantees there will be no events that affect _any_ of the relevant _DecisionModels_.
