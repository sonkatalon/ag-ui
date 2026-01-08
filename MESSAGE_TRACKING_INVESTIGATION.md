# Message Tracking Investigation: connectAgent and runAgent

## Overview

This document explains how messages are tracked and accumulated across `connectAgent` and `runAgent` calls in the AG-UI TypeScript client SDK.

## Key Architecture Components

### 1. AbstractAgent Class (`sdks/typescript/packages/client/src/agent/agent.ts`)

The `AbstractAgent` class maintains persistent state across multiple runs:

```typescript
export abstract class AbstractAgent {
  public messages: Message[];  // Persistent message array
  public state: State;          // Persistent state object
  public threadId: string;      // Thread identifier
  // ... other properties
}
```

**Key Properties:**
- `messages`: A persistent array that accumulates messages across all runs
- `state`: Persistent state object that evolves across runs
- `threadId`: Identifies the conversation thread

### 2. Message Tracking Flow

#### Initialization (Constructor, lines 50-68)

```typescript
constructor({
  initialMessages,
  initialState,
  threadId,
  // ...
}: AgentConfig = {}) {
  this.messages = structuredClone_(initialMessages ?? []);
  this.state = structuredClone_(initialState ?? {});
  this.threadId = threadId ?? uuidv4();
}
```

Messages are initialized as a deep clone of `initialMessages` (or empty array if not provided).

#### Both `runAgent()` and `connectAgent()` Follow the Same Pattern

**Step 1: Capture Existing Messages (lines 98, 178)**
```typescript
const currentMessageIds = new Set(this.messages.map((message) => message.id));
```
Before starting a run, both methods snapshot the current message IDs to identify new messages later.

**Step 2: Prepare Input (lines 96, 176)**
```typescript
const input = this.prepareRunAgentInput(parameters);
```

The `prepareRunAgentInput()` method (lines 287-300) clones the current messages and includes them in the input:

```typescript
protected prepareRunAgentInput(parameters?: RunAgentParameters): RunAgentInput {
  const clonedMessages = structuredClone_(this.messages) as Message[];
  const messagesWithoutActivity = clonedMessages.filter((message) => message.role !== "activity");

  return {
    threadId: this.threadId,
    runId: parameters?.runId || uuidv4(),
    state: structuredClone_(this.state),
    messages: messagesWithoutActivity,  // Existing messages passed to the agent
    // ... other fields
  };
}
```

**Important:** Activity messages are filtered out before being sent to the agent (line 289), but they remain in `this.messages`.

**Step 3: Process Event Stream**

The event stream flows through:
1. `apply()` → calls `defaultApplyEvents()`
2. `processApplyEvents()` → updates `this.messages` and `this.state`

**Step 4: Return New Messages (lines 157-160, 225-228)**
```typescript
const newMessages = structuredClone_(this.messages).filter(
  (message: Message) => !currentMessageIds.has(message.id),
);
return { result, newMessages };
```

New messages are identified by filtering out messages that existed before the run started.

### 3. Event Processing and Message Updates

#### defaultApplyEvents (`sdks/typescript/packages/client/src/apply/default.ts`)

This function processes the event stream and builds up the message array:

**Local Message Array (line 51)**
```typescript
let messages = structuredClone_(agent.messages);
```
Starts with a clone of the agent's current messages.

**Event Handlers Add/Modify Messages:**

1. **TEXT_MESSAGE_START** (lines 91-123): Creates new message
   ```typescript
   const newMessage: Message = {
     id: messageId,
     role: role,
     content: "",
   };
   messages.push(newMessage);
   ```

2. **TEXT_MESSAGE_CONTENT** (lines 125-161): Appends to existing message
   ```typescript
   targetMessage.content = `${existingContent}${delta}`;
   ```

3. **TOOL_CALL_START** (lines 205-259): Adds tool call to message
4. **TOOL_CALL_RESULT** (lines 380-425): Creates tool message
5. **MESSAGES_SNAPSHOT** (lines 495-521): Replaces entire message array
   ```typescript
   messages = newMessages;
   ```

6. **RUN_STARTED with input.messages** (lines 698-734): Merges messages from event
   ```typescript
   if (runStartedEvent.input?.messages) {
     for (const message of runStartedEvent.input.messages) {
       const existingMessage = messages.find((m) => m.id === message.id);
       if (!existingMessage) {
         messages.push(message);
       }
     }
   }
   ```

**Mutations Emitted**

The `applyMutation()` function (lines 55-64) tracks changes:
```typescript
const applyMutation = (mutation: AgentStateMutation) => {
  if (mutation.messages !== undefined) {
    messages = mutation.messages;
    currentMutation.messages = mutation.messages;
  }
  // ...
};
```

These mutations are emitted as Observables and consumed by `processApplyEvents()`.

#### processApplyEvents (lines 254-285)

This method receives the mutations and updates the agent's persistent state:

```typescript
protected processApplyEvents(
  input: RunAgentInput,
  events$: Observable<AgentStateMutation>,
  subscribers: AgentSubscriber[],
): Observable<AgentStateMutation> {
  return events$.pipe(
    tap((event) => {
      if (event.messages) {
        this.messages = event.messages;  // ← Updates agent's persistent messages
        // Notify subscribers...
      }
      if (event.state) {
        this.state = event.state;  // ← Updates agent's persistent state
        // Notify subscribers...
      }
    }),
  );
}
```

This is where `this.messages` gets updated with the accumulated messages from the event stream.

## Message Accumulation Across Multiple Runs

### Sequential runAgent() Calls

Test case: `sdks/typescript/packages/client/src/agent/__tests__/agent-multiple-runs.test.ts:18-98`

```typescript
const agent = new TestAgent({ initialMessages: [] });

// Run 1
await agent.runAgent({ runId: "run-1" });
// agent.messages = [msg-1]

// Run 2 - starts with messages from Run 1
await agent.runAgent({ runId: "run-2" });
// agent.messages = [msg-1, msg-2]

// Run 3 - starts with messages from Run 1 and Run 2
await agent.runAgent({ runId: "run-3" });
// agent.messages = [msg-1, msg-2, msg-3]
```

**How it works:**
1. After Run 1, `this.messages` contains `[msg-1]`
2. When Run 2 starts, `prepareRunAgentInput()` clones `this.messages` (which contains `[msg-1]`)
3. The cloned messages are passed to the agent in `RunAgentInput`
4. The agent can see previous messages and respond accordingly
5. New messages from Run 2 are added to `this.messages`
6. After Run 2, `this.messages` contains `[msg-1, msg-2]`

### Multiple Runs in Single Event Stream

Test case: `agent-multiple-runs.test.ts:153-222`

AG-UI supports multiple sequential runs within a single event stream:

```typescript
// Single event stream with two RUN_STARTED/RUN_FINISHED cycles
const events = [
  RUN_STARTED (run-1),
  TEXT_MESSAGE_START (msg-1),
  TEXT_MESSAGE_CONTENT,
  TEXT_MESSAGE_END,
  RUN_FINISHED,
  RUN_STARTED (run-2),  // Second run in same stream
  TEXT_MESSAGE_START (msg-2),
  TEXT_MESSAGE_CONTENT,
  TEXT_MESSAGE_END,
  RUN_FINISHED,
];

await agent.runAgent({ runId: "combined-run" });
// agent.messages = [msg-1, msg-2]
```

Both messages are accumulated in a single `runAgent()` call.

## Differences Between `runAgent()` and `connectAgent()`

Both methods are nearly identical (compare lines 89-164 vs 169-232). The key differences:

### 1. Event Source
- **runAgent**: Calls `this.run(input)` (abstract method, must be overridden)
- **connectAgent**: Calls `this.connect(input)` (throws `AGUIConnectNotImplementedError` by default)

```typescript
// runAgent (line 123)
return this.run(input);

// connectAgent (line 200)
return this.connect(input);
```

### 2. Error Handling
- **connectAgent** has special handling for `AGUIConnectNotImplementedError` (lines 209-212):
  ```typescript
  catchError((error) => {
    this.isRunning = false;
    if (!(error instanceof AGUIConnectNotImplementedError)) {
      return this.onError(input, error, subscribers);
    }
    return EMPTY;  // Silently ignore if connect() not implemented
  })
  ```

### 3. Middleware Application
- **runAgent**: Applies middleware chain (lines 122-134)
- **connectAgent**: Does NOT apply middleware (directly calls `this.connect()`)

### Message Tracking: Identical

Both methods use the exact same pattern for tracking messages:
1. Snapshot current message IDs before run
2. Pass existing messages in `RunAgentInput`
3. Process events through `apply()` and `processApplyEvents()`
4. Update `this.messages` with accumulated messages
5. Return only new messages in result

## Activity Messages

Activity messages have special handling:

1. **Stored in agent** (lines 523-591 in `default.ts`): Activity messages are added to the messages array via `ACTIVITY_SNAPSHOT` and `ACTIVITY_DELTA` events
2. **Filtered from input** (line 289 in `agent.ts`): Activity messages are excluded when preparing `RunAgentInput`
3. **Retained across runs** (test case lines 277-336): Activity messages persist in `this.messages` but aren't sent to the agent

This allows the UI to track progress/activity without sending that information back to the agent.

## Message Snapshot Events

The protocol supports replacing the entire message array via `MESSAGES_SNAPSHOT` events (lines 495-521 in `default.ts`):

```typescript
case EventType.MESSAGES_SNAPSHOT: {
  const { messages: newMessages } = event as MessagesSnapshotEvent;
  messages = newMessages;  // Complete replacement
  applyMutation({ messages });
}
```

This can be used by agents to:
- Reset conversation history
- Inject or modify historical messages
- Implement custom message management

## Summary

### Message Persistence Mechanism

1. **Storage**: Messages stored in `AbstractAgent.messages` (instance property)
2. **Initialization**: Set via constructor's `initialMessages` parameter
3. **Input Preparation**: Current messages cloned and passed to each run via `RunAgentInput.messages`
4. **Event Processing**: Event stream builds up message array in `defaultApplyEvents()`
5. **Mutation Application**: Updated messages written back to `this.messages` via `processApplyEvents()`
6. **Accumulation**: Each run adds to existing messages, creating conversation history

### Key Insight

**The agent instance acts as a stateful conversation container.** Messages accumulate in `this.messages` across all `runAgent()` and `connectAgent()` calls, allowing:
- Multi-turn conversations
- Context retention across interactions
- Sequential agent runs that build on previous results
- Tool use patterns where results feed into subsequent runs

The same `AbstractAgent` instance maintains conversation continuity across its lifetime.
