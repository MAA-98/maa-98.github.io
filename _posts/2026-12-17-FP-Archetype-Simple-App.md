---
layout: post
title: "The Archetype of a Simple App"
date: 2026-12-17
math: true
---

# WIP: The Archetype of a Simple App

This article is an exposition of how apps with a single authoritative state can
be modeled, and how that model can be implemented in TypeScript or PureScript 
from scratch.

*This is meant as a motivating article for Redux-style architectures and 
functional languages.*

### Definitions

We define *state* as a value that may change and that persist over the 
lifetime of the application (outside setup and teardown).

We define a *trivial app model* as one without a state. 

We define a *simple app model* as one with a single state.

# Why State?

Not every software is fit for state to be a significant part of its model. For 
example, some software is better considered as a data pipeline, but apps often 
end up having state determining what inputs do and what outputs, such as UI, 
are made. Therefore, controlling how state is changed and observed becomes more 
significant as an app gets more complicated.

We consider here one authoritative state, where things start getting 
interesting, but before we have multiple distributed states interacting with 
each other.

## Actions

A transition of a state from one value to another is determined by an *action*.
We can therefore model transitions as a function, sometimes called a *reducer*:

$$
\mathrm{R} \colon S \times A \to S.
$$

Not every action is viable for every state value though, e.g. trying to move a 
character in a game while in the start menu. Rather than returning the same
state value, we'll model invalid actions explicitly with a `Maybe`.

This makes a distinction between valid actions not changing state by 
happenstance and an action being always invalid for that state value.

Therefore, using angle brackets to denote operations on sets:

$$
\begin{aligned}
\operatorname{Maybe}\langle T \rangle &:= T \sqcup \{\mathrm{Nothing}\}, \\
\\
R &\colon S \times A \to \operatorname{Maybe}\langle S \rangle.
\end{aligned}
$$

Note $$\{ \mathrm{Nothing} \}$$ is a set with a single element, not an empty set.

### Code Examples

These implement a counter that keeps its integer value as a state, and has 
three actions, with `decrement` being an invalid action when the counter 
state is `0`.

#### TypeScript

In traditional OOP, the actions could be methods in a class: 

```ts
class CounterStore {
  private state: number = 0
  
  getState(): number {
    return this.state
  }
  
  increment(): void {
    this.state += 1
  }
  
  decrement(): void {
    if (this.state !== 0) {
      this.state -= 1
    }
  }
  
  reset(): void {
    this.state = 0
  }
}
```

Because the methods mutate the state directly, there's no need for a 
`Maybe<number>` to be returned by the methods and state to be explicitly 
replaced.

A more functional style has grown in popularity, with actions reified to 
data types themselves. With generic types that encode success or failure:

```typescript
type Maybe<T> =
  | { readonly just: T }
  | { readonly nothing: null }

type Reducer<State, Action> =
  (state: State, action: Action) => Maybe<State>

type ApplyResult = 'accepted' | 'rejected'

type Store<State, Action> = {
  getState: () => State
  apply: (action: Action) => ApplyResult
}
```

You can apply like so:

```typescript
type CounterAction =
  | { readonly type: 'increment' }
  | { readonly type: 'decrement' }
  | { readonly type: 'reset' }

const counterReducer: Reducer<number, CounterAction> = (state, action) => {
  switch (action.type) {
    case 'increment':
      return { just: state + 1 }
    
    case 'decrement':
      return state === 0
        ? { nothing: null }
        : { just: state - 1 }
    
    case 'reset':
      return { just: 0 }
  }
}

const counterStore: Store<number, CounterAction> = (() => {
  let state: number = 0
  
  return {
    getState: (): number => {
      return state
    },
    
    apply: (action: CounterAction): ApplyResult => {
      const result = counterReducer(state, action)
      
      if ('nothing' in result) {
        return 'rejected'
      }
      
      state = result.just
      return 'accepted'
    },
  }
})()

console.log('Initial:', counterStore.getState())

const result1 = counterStore.apply({ type: 'increment' })
console.log('Increment', result1, ':', counterStore.getState())

const result2 = counterStore.apply({ type: 'decrement' })
console.log('Decrement', result2, ':', counterStore.getState())

const result3 = counterStore.apply({ type: 'decrement' })
console.log('Decrement', result3, ':', counterStore.getState())
```

This allows more explicit testing of transitions, as input-output pairs for the 
reducer.

#### PureScript

PureScript has a dedicated `Maybe` type constructor, with data constructors 
`Just` and `Nothing`. A `fromMaybe` helper is also used, that only returns the 
new value if it is not `Nothing`. 

```purescript
module Main where

import Prelude

import Data.Maybe (Maybe(..))
import Effect (Effect)
import Effect.Console (log)
import Effect.Ref as Ref

type CounterState =
  { count :: Int
  }

data Action
  = Increment
  | Decrement
  | Reset
  
initialState :: CounterState
initialState = { count: 0 }

reducer :: CounterState -> Action -> Maybe CounterState
reducer state action =
  case action of
    Increment ->
      Just (state { count = state.count + 1 })

    Decrement ->
      if state.count == 0 then
          Nothing
        else
          Just (state { count = state.count - 1 })

    Reset ->
      Just initialState

data ApplyResult
  = Accepted
  | Rejected
  
type CounterStore =
  { getState :: Effect CounterState
  , apply :: Action -> Effect ApplyResult
  }
  
makeCounterStore :: Effect CounterStore
makeCounterStore = do
  stateRef <- Ref.new initialState

  pure
    { getState: Ref.read stateRef
    , apply: \action -> do
        state <- Ref.read stateRef
        case reducer state action of
          Just newState -> do
            Ref.write newState stateRef
            pure Accepted
          Nothing -> pure Rejected
    }

describeResult :: ApplyResult -> String
describeResult result =
  case result of
    Accepted -> "accepted"
    Rejected -> "rejected"
    
main :: Effect Unit
main = do
  store <- makeCounterStore

  state0 <- store.getState
  log ("Initial: " <> show state0.count)

  result1 <- store.apply Increment
  state1 <- store.getState
  log ("Increment " <> describeResult result1 <> ": " <> show state1.count)

  result2 <- store.apply Decrement
  state2 <- store.getState
  log ("Decrement " <> describeResult result2 <> ": " <> show state2.count)

  result3 <- store.apply Decrement
  state3 <- store.getState
  log ("Decrement " <> describeResult result3 <> ": " <> show state3.count)
```

As shown, a 'store' is a mechanism the can provide the current state and can 
apply actions to it.

# Purity

Calling the reducer to get the result does not affect the state itself, the 
state change is isolated to an `apply` function. This isolation allows for 
better control and cleaner logic. The reducer function is called *pure*, 
because it always returns the same output for the same input, and it has no 
effect on any other parts of the software; it is a [*pure computation*](https://en.wikipedia.org/w/index.php?title=Pure_function&oldid=1385842487).

This allows for various optimizations, such as memoization, where a triple 
`(input, function, output)` can be safely cached and the output reused. Also 
for logging, it allows the ability to only save the initial state and sequence 
of actions to be able to replay the whole run of state transitions, a 
substantial perk.

In PureScript, pure computations are the norm and blocks of code that have 
effects start with the `do` keyword and functions with them have some 
`Effect <type>` return type. Meaning it has an effect and returns `type` value.

TypeScript does not have such a notion, although there is interest in 
`ESLint` plugins that could check if parts of code are pure, like `ts-pure` and 
`eslint-plugin-functional`. These are still inadequate for assurance, but 
using JS code compiled from PureScript in a TypeScript project is perfectly 
doable. 

## Effects

Eventually as state progresses we want something to happen; an *effect* to be 
executed. We model this as being triggered by a transition. 
We attach effects to be executed to transitions because this is less 
restrictive than having a state listener emit effects. Such a listener 
does not know the *full event* since they don't know the action that took 
place, they only know the state transition. Hence, adding the effect to also be 
emitted by the reducer, ensures more information can be modelled within the 
pure and easily testable function:

$$
R \colon S \times A \to \operatorname{Maybe}\langle S \rangle \times E^*.
$$

where * is the [Kleene star operator](https://en.wikipedia.org/w/index.php?title=Kleene_star&oldid=1386877058), so we can commit any finite number of 
sequential events. Also note that we allow invalid state transitions to still 
be able to emit effects, for example if you wanted to report an error, log, 
quit, etc.

The reducer type may then be implemented as:

```typescript
type Reducer<State, Action, Effect> =
  (state: State, action: Action) => {
    readonly value: Maybe<State>
    readonly effect: readonly Effect[]
  }
```

The effects will eventually need to be interpreted from the values to the 
actual operation, where semantics are specified. This is very similar to 
the design of a compiler or interpreter. In fact, we may consider to be 
implementing a DSL of actions.

## Runtime

Okay, so we have this pure core, and now we need to implement its interaction 
with the messy world outside; the inputs and outputs are controlled through a 
*runtime*.

To design a general runtime adequate for many uses, we'll need to support strong
guarantees in the core functionality, and optimized interactions added on as 
needed.

### Actions

If we have a 'recipe' of actions to be taken, i.e. a function using the state, 
it's most often assumed that the actions are taken in sequence with no 
interleaved actions from other sources, i.e. actions are synchronous. So the
runtime exposing the apply function, with some more descriptive name like 
`syncDispatch` is fine and good.

### Listeners

We often require notifying when state changes to other components, for example 
for UI. We should keep the ordering of state changes, so the latest change is 
always the last received and hence we make signaling to the subscribed listeners 
synchronous. Also, some components expect a synchronous state subscription on 
and an immutable snapshot, for example React's `useSyncExternalStore`.

Likewise for logging the incoming actions, we may want a listener to on every 
`apply` call rather than on every change of state. Remembering that the reducer 
is pure, this log would provide full replayability.

When attaching subscribers, we should aim for *liveness*: a listener should not 
block the next one and notifying the listeners should yield control back to the 
caller quickly. We can't enforce this in a general case, but we can protect 
from one case, *reentrancy*: attempting to dispatch an action while notifying 
listeners, i.e. within one of the listener callbacks, can be blocked.

Not yet adding effect, but continuing from the last TypeScript example, and 
assuming the reducer returns new object when state value changes:

```typescript
type Result<T, E> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E }

type DispatchError = {
  readonly type: 'notifyingListeners'
}

type Runtime<State, Action> = {
  readonly getState: () => State
  readonly subscribeSyncStateChange: (listener: () => void) => () => void
  readonly subscribeSyncDispatch: (
    listener: (action: Action) => void,
  ) => () => void
  readonly syncDispatch: (action: Action) => Result<ApplyResult, DispatchError>
}

/**
 * Callers should dispatch through the runtime rather than use the wrapped store 
 * directly, or notifications can be bypassed.
 * 
 * For object-valued state, the store must treat snapshots as immutable. A 
 * changed state must have a new reference; an unchanged state should retain its
 * reference. The runtime uses Object.is to decide whether to notify state 
 * listeners.
 */
const createRuntime = <State, Action>(
  store: Store<State, Action>,
  onListenerError: (error: unknown) => void,
): Runtime<State, Action> => {
  const stateSubscriptions = new Set<{ readonly listener: () => void }>()
  const actionSubscriptions = 
    new Set<{ readonly listener: (action: Action) => void }>()
  let notifying = false

  const getState = store.getState

  const subscribeSyncStateChange = (listener: () => void): (() => void) => {
    const subscription = { listener }
    stateSubscriptions.add(subscription)

    return () => {
      stateSubscriptions.delete(subscription)
    }
  }
  
  /**
   * The action listener observes actions that reach the store, including 
   * reducer-rejected actions, but not dispatches blocked during notification.
   */
  const subscribeSyncDispatch = (
    listener: (action: Action) => void,
  ): (() => void) => {
    const subscription = { listener }
    actionSubscriptions.add(subscription)
    
    return () => {
      actionSubscriptions.delete(subscription)
    }
  }
  
  const notify = <T,>(
    subscriptions: Set<T>,
    invoke: (subscription: T) => void,
  ): void => {
    notifying = true
    
    try {
      // New subscriptions wait until the next notification.
      for (const subscription of [...subscriptions]) {
        if (!subscriptions.has(subscription)) {
          continue
        }
        
        try {
          invoke(subscription)
        } catch (error: unknown) {
          try {
            onListenerError(error)
          } catch {
            // A reporting failure must not interrupt notification.
          }
        }
      }
    } finally {
      notifying = false
    }
  }

  const syncDispatch = (action: Action): Result<ApplyResult, DispatchError> => {
    if (notifying) {
      return {
        ok: false,
        error: {
          type: 'notifyingListeners',
        },
      }
    }
    
    // Observe every dispatch that reaches the store, including rejections.
    notify(actionSubscriptions, (subscription) => {
      subscription.listener(action)
    })

    const previousState = store.getState()

    if (!store.apply(action)) {
      return { ok: true, value: false }
    }
    
    if (!Object.is(previousState, store.getState())) {
      notify(stateSubscriptions, (subscription) => {
        subscription.listener()
      })
    }
    
    return { ok: true, value: true }
  }
  
  return {
    getState,
    subscribeSyncStateChange,
    subscribeSyncDispatch,
    syncDispatch,
  }
}
```

If you want to add multithreading, then it's natural to put the runtime 
and the work set-off by listeners in different threads; the runtime thread 
becomes reserved for quick and pure computations, away from the long-running 
stuff like UI or I/O.
