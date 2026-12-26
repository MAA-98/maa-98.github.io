---
layout: post
title: "The Archetype of a Simple App"
date: 2026-12-17
math: true
---

# WIP: The Archetype of a Simple App

This article is an exposition of how apps with a single authoritative state can
be modeled, and how the model can be implemented within TypeScript or 
PureScript code from scratch.

*This is meant as a motivating article for Redux-style architectures and 
functional languages.*

### Definitions

We define *state* as a value that may change and that persists over the 
lifetime of the application (outside setup and teardown).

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

We make the transition of a state from one value to another to be determined by 
an *action* value. We can therefore model transitions as a function, sometimes 
called a *reducer*:

$$
\mathrm{Reducer} \colon \mathrm{State} \times \mathrm{Action} \to 
\mathrm{State}.
$$

Not every action is viable for every state value though, e.g. trying to move a 
character in a game while in the start menu. Rather than just returning the same
state value, we'll model invalid actions explicitly with a `Maybe` type 
operation.

This makes a distinction between valid actions not changing state by 
happenstance and an action being always invalid for that state value.
Using angle brackets to denote operations on sets, this results in:

$$
\begin{gathered}
\operatorname{Maybe}\langle T \rangle := T \sqcup \{\mathrm{Nothing}\}, \\[1em]
\mathrm{Reducer} \colon \mathrm{State} \times \mathrm{Action}
\to \operatorname{Maybe}\langle \mathrm{State} \rangle.
\end{gathered}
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
replaced. It's shorter, but also hides the model it's based on within the 
implementation.

A more functional style has grown in popularity, with actions reified to 
data types themselves.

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

Applied to the counter:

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
`Just` and `Nothing`.

```haskell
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
substantial perk easy to implement.

In PureScript, pure computations are the default. An `Effect a` value describes 
a computation that may perform effects and results in a value of type `a`. For 
example, the store’s getState has type Effect CounterState because it reads a 
mutable reference.

TypeScript does not have such a notion, although there is interest in 
`ESLint` plugins that could check if parts of code are pure, like `ts-pure` and 
`eslint-plugin-functional`. These are still inadequate for assurance, but 
using JS code compiled from PureScript in a TypeScript project is perfectly 
doable. 

## Effects

Eventually, as state progresses, we want something to happen; an *effect* to be 
executed. We model this by having the reducer return descriptions of effects,
this is less restrictive than having a state listener emit effects. Such a 
listener does not know the *full event* since they don't know the action that 
took place, they only know the state transition. Hence, adding the effect to 
also be emitted by the reducer, ensures more information can be modeled within 
the pure and easily testable function:

$$
\mathrm{Reducer} \colon \mathrm{State} \times \mathrm{Action} \to \operatorname{Maybe}\langle
\mathrm{State} \rangle \times \mathrm{Effect}^*.
$$

where * is the [Kleene star 
operator](https://en.wikipedia.org/w/index.php?title=Kleene_star&oldid=1386877058)
, so we can commit any finite sequence of sequential events. Also note that we 
allow invalid state transitions to still be able to emit effects, for example if
you wanted to log, quit, etc.

The reducer type may then be implemented as:

```typescript
type Reducer<State, Action, Effect> =
  (state: State, action: Action) => {
    readonly value: Maybe<State>
    readonly effects: readonly Effect[]
  }
```

The reducer remains pure: it describes effects but does not execute them. The 
effects will eventually need to be interpreted from the values to the actual 
operation.

Also note, you don't have to define the reducer as one long complicated function
that models every state transition. You can build it up, separate concerns, 
etc., often being able to use tricks with less worry since it's just a pure 
function.

## Runtime

Okay, so we have this pure core, and now we need to implement its interaction 
with the messy world outside through a *runtime*. To design a general runtime 
adequate for many uses, we'll need to support strong guarantees in the core 
functionality, and optimized interactions added on as needed.

### Actions

If we have a 'recipe' of actions to be taken, i.e. a function using the state, 
it's most often assumed that the actions are taken in sequence with no 
interleaved actions from other sources, i.e. actions are synchronous. So the
runtime exposing the apply function, with some more descriptive name like 
`syncDispatch` is fine.

### Listeners

We often require notifying state changes to other components, for example for 
UI. We should keep the ordering of state changes, so the latest change is 
always the last received and hence we make signaling to the subscribed listeners 
synchronous. Also, some components expect a synchronous state subscription on 
and an immutable snapshot, for example React's `useSyncExternalStore`.

When attaching subscribers, we should aim for *liveness*: a listener should not 
block the next one, and notification should return control to the caller 
quickly. We cannot enforce this in general, but the runtime can at least 
prevent reentrant dispatch. If syncDispatch is called while dispatch is in 
progress, it returns a dispatchInProgress error without applying the action. 

### Effect execution

Effects may have meaningful order, so the runtime hands each ordered batch to 
an enqueueEffects function synchronously. The runtime does not prescribe how 
those effects are executed: an application can choose an execution strategy 
appropriate to its needs. The supplied function should return quickly and is 
responsible for execution order, failure handling, and durability.

### Code Examples

#### TypeScript

Assuming the reducer returns a new `State` object if the `state` value changes, 
we can notify the state changing if and only if `Object.is` shows a new object 
returned.

```typescript
type Maybe<T> =
  | { readonly just: T }
  | { readonly nothing: null }

/**
 * Pure map of (state, action) -> (state?, effects) 
 * The reducer must never throw. Invalid combinations of state and action input 
 * must return a `nothing` Maybe value. 
 */
type Reducer<State, Action, Effect> =
  (state: State, action: Action) => {
    readonly value: Maybe<State>
    readonly effects: readonly Effect[]
  }

type LogAction<Action> = {
  readonly type: 'logAction'
  readonly action: Action
}

/**
 * Add a logging effect for every action, including rejected actions,
 * without changing the reducer's state result.
 */
const withActionLog = <State, Action, Effect>(
  reducer: Reducer<State, Action, Effect>,
): Reducer<State, Action, Effect | LogAction<Action>> =>
  (state, action) => {
    const result = reducer(state, action)

    return {
      value: result.value,
      effects: [
        { type: 'logAction', action },
        ...result.effects,
      ],
    }
  }

type ApplyResult = 'accepted' | 'rejected'

type Store<State, Action, Effect> = {
  readonly getState: () => State
  readonly apply: (action: Action) => {
    readonly result: ApplyResult
    readonly effects: readonly Effect[]
  }
}

/**
 * The store owns the current state. Applying an action updates that state
 * when the reducer accepts it, and returns any effects in either case.
 */
const createStore = <State, Action, Effect>(
  initialState: State,
  reducer: Reducer<State, Action, Effect>,
): Store<State, Action, Effect> => {
  let state = initialState

  return {
    getState: () => state,

    apply: (action) => {
      const output = reducer(state, action)

      if ('nothing' in output.value) {
        return {
          result: 'rejected',
          effects: output.effects,
        }
      }

      state = output.value.just

      return {
        result: 'accepted',
        effects: output.effects,
      }
    },
  }
}

type Result<T, E> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E }

type DispatchError = {
  readonly type: 'dispatchInProgress'
}

type Runtime<State, Action> = {
  readonly getState: () => State
  readonly subscribeSyncStateChange: (listener: () => void) => () => void
  readonly syncDispatch: (action: Action) => Result<ApplyResult, DispatchError>
}

/**
 * Dispatch through the runtime rather than the wrapped store directly, or
 * notifications and effect execution can be bypassed.
 *
 * @param store - State snapshots, actions, and effects must be treated as 
 *   immutable. For object-valued state, a changed state must have a new 
 *   reference; an unchanged state should retain its reference. Object.is 
 *   determines notification.
 * @param enqueueEffects - Responsible for effect ordering, execution, and 
 *   failures. Must return quickly and handle its own expected failures.
 * @param onProgrammingError - Reports an unexpected synchronous exception 
 *   escaping a listener or enqueueEffects. These callbacks should always 
 *   handle their own errors, so calling this indicates a contract violation.
 *   The runtime continues even if this reporter throws.
 */
const createRuntime = <State, Action, Effect>(
  store: Store<State, Action, Effect>,
  enqueueEffects: (effects: readonly Effect[]) => void,
  onProgrammingError: (error: unknown) => void,
): Runtime<State, Action> => {
  const subscriptions = new Set<{ readonly listener: () => void }>()
  let dispatching = false
  
  const subscribeSyncStateChange = (listener: () => void): (() => void) => {
    const subscription = { listener }
    subscriptions.add(subscription)

    return () => {
      subscriptions.delete(subscription)
    }
  }
  
  const reportUnexpectedError = (operation: () => void): void => {
    try {
      operation()
    } catch (error: unknown) {
      try {
        onProgrammingError(error)
      } catch {
        // A reporting failure must not interrupt the runtime.
      }
    }
  }

  const syncDispatch = (action: Action): Result<ApplyResult, DispatchError> => {
    if (dispatching) {
      return {
        ok: false,
        error: {
          type: 'dispatchInProgress',
        },
      }
    }
    
    dispatching = true
    try {
      const previousState = store.getState()
      const output = store.apply(action)
      
      reportUnexpectedError(() => enqueueEffects(output.effects))
      
      if (!Object.is(previousState, store.getState())) {
        // New subscriptions wait until the next notification.
        for (const subscription of [...subscriptions]) {
          // Listener may unsubscribe another
          if (!subscriptions.has(subscription)) {
            continue
          }
          reportUnexpectedError(() => subscription.listener())
        }
      }
      
      return {ok: true, value: output.result}
    } finally {
      dispatching = false
    }
  }
  
  return {
    getState: () => store.getState(),
    subscribeSyncStateChange,
    syncDispatch,
  }
}
```

The state update happens before the effects are handed off. If `enqueueEffects`
throws, the runtime reports the exception and continues, but some or all effects
in the batch may be lost. The dispatch result still reports whether the reducer
accepted or rejected the action; it does not guarantee that effects were
enqueued or executed. Applications needing stronger guarantees must provide an
appropriate persistence or recovery mechanism.

#### PureScript

With PureScript, we can check the value of state that the reducer returns 
explicitly and notify if and only if the *value* has changed.

```haskell
import Prelude

import Data.Array as Array
import Data.Either (Either(..))
import Data.Foldable (traverse_)
import Data.Maybe (Maybe(..))
import Effect (Effect)
import Effect.Console (log)
import Effect.Exception (Error, message, throwException, try)
import Effect.Ref as Ref

type Reducer state action effect =
  state -> action ->
    { value :: Maybe state
    , effects :: Array effect
    }

data LoggedEffect action effect
  = LogAction action
  | AppEffect effect

withActionLog
  :: forall state action effect
   . Reducer state action effect
  -> Reducer state action (LoggedEffect action effect)
withActionLog reducer state action =
  let
    output = reducer state action
  in
    { value: output.value
    , effects: [ LogAction action ] <> map AppEffect output.effects
    }

data ApplyResult
  = Accepted
  | Rejected

data DispatchError
  = DispatchInProgress

type Runtime state action =
  { getState :: Effect state
  , subscribeSyncStateChange :: Effect Unit -> Effect (Effect Unit)
  , syncDispatch :: action -> Effect (Either DispatchError ApplyResult)
  }

type Subscription =
  { active :: Ref.Ref Boolean
  , listener :: Effect Unit
  }

-- The reducer is expected to be pure and non-throwing.
--
-- enqueueEffects should return quickly. It is responsible for effect
-- execution, ordering, failures, and durability.
--
-- onProgrammingError reports unexpected exceptions from callbacks.
createRuntime
  :: forall state action effect
   . Eq state
  => state
  -> Reducer state action effect
  -> (Array effect -> Effect Unit)
  -> (Error -> Effect Unit)
  -> Effect (Runtime state action)
createRuntime initialState reducer enqueueEffects onProgrammingError = do
  stateRef <- Ref.new initialState
  dispatchingRef <- Ref.new false
  subscriptionsRef <- Ref.new ([] :: Array Subscription)

  let
    reportUnexpectedError operation = do
      result <- try operation

      case result of
        Right _ ->
          pure unit

        Left error -> do
          -- A reporting failure must not interrupt the runtime.
          _ <- try (onProgrammingError error)
          pure unit

    subscribeSyncStateChange listener = do
      active <- Ref.new true
      let subscription = { active, listener }

      Ref.modify_ (_ <> [ subscription ]) subscriptionsRef

      -- Return an action that unsubscribes this listener.
      pure do
        Ref.write false active

        -- Remove inactive subscriptions from the registry.
        subscriptions <- Ref.read subscriptionsRef

        marked <- traverse
          ( \entry -> do
              isActive <- Ref.read entry.active
              pure { entry, isActive }
          )
          subscriptions

        let
          remaining = map _.entry (Array.filter _.isActive marked)

        Ref.write remaining subscriptionsRef

    notifyStateChange = do
      -- Subscriptions added during notification wait until next time.
      subscriptions <- Ref.read subscriptionsRef

      traverse_
        ( \subscription -> do
            -- An earlier listener may have unsubscribed this listener.
            active <- Ref.read subscription.active

            when active $
              reportUnexpectedError subscription.listener
        )
        subscriptions

    syncDispatch action = do
      dispatching <- Ref.read dispatchingRef

      if dispatching then
        pure (Left DispatchInProgress)
      else do
        Ref.write true dispatchingRef

        attempted <- try do
          previousState <- Ref.read stateRef
          let output = reducer previousState action

          result <- case output.value of
            Nothing ->
              pure Rejected

            Just newState -> do
              Ref.write newState stateRef
              pure Accepted

          -- Rejected actions may produce effects as well.
          reportUnexpectedError (enqueueEffects output.effects)

          currentState <- Ref.read stateRef

          when (previousState /= currentState) do
            notifyStateChange

          pure result

        -- Restore the guard even if an unexpected exception escaped.
        Ref.write false dispatchingRef

        case attempted of
          Left error ->
            throwException error

          Right result ->
            pure (Right result)

  pure
    { getState: Ref.read stateRef
    , subscribeSyncStateChange
    , syncDispatch
    }
```