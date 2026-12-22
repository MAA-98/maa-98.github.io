---
layout: post
title: "The Archetype of a Simple App"
date: 2026-12-17
math: true
---

# WIP: The Archetype of a Simple App

This article is an exposition of how apps with a single authoritative state can
be modelled, and how that model can be implemented in TypeScript or PureScript
without dependencies.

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
data types themselves. E.g.

```ts
type Maybe<State> =
  | { just: State }
  | { nothing: null }

type Reducer<State, Action> =
  (state: State, action: Action) => Maybe<State>

type CounterAction = 
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset' } 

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

const counterStore = (() => {
  let state: number = 0
  
  return {
    getState: (): number => {
      return state
    },
    
    apply: (action: CounterAction): void => {
      const result = counterReducer(state, action)
      
      if ('just' in result) {
        state = result.just
      }
    },
  }
})()

console.log('Initial:', counterStore.getState())

counterStore.apply({ type: 'increment' })
console.log('After Increment:', counterStore.getState())

counterStore.apply({ type: 'decrement' })
console.log('After Decrement:', counterStore.getState())

counterStore.apply({ type: 'decrement' })
console.log('After Another Decrement:', counterStore.getState())
```

This allows more explicit testing of transitions, as input-output pairs for the 
reducer.

#### PureScript

PureScript has a dedicated `Maybe` type constructor, with data constructors 
`Just` and `Nothing`. A `fromMaybe` helper is also used, that only returns the 
new value if it is not `Nothing`. 

```haskell
module Main where

import Prelude

import Data.Maybe (Maybe(..), fromMaybe)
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

makeCounterStore :: Effect CounterStore
makeCounterStore = do
  stateRef <- Ref.new initialState

  pure
    { getState: Ref.read stateRef
    , apply: \action -> do
        state <- Ref.read stateRef
        case reducer state action of
          Just newState -> Ref.write newState stateRef
          Nothing -> pure unit
    }

main :: Effect Unit
main = do
  store <- makeCounterStore

  state0 <- store.getState
  log ("Initial: " <> show state0.count)

  store.apply Increment
  state1 <- store.getState
  log ("After Increment: " <> show state1.count)

  store.apply Decrement
  state2 <- store.getState
  log ("After Decrement: " <> show state2.count)

  store.apply Decrement
  state3 <- store.getState
  log ("After Another Decrement: " <> show state3.count)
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
`eslint-plugin-functional`. These are still inadequate for assurance.

## Effects

Eventually as state progresses we want something to happen; an *effect* to be 
executed. We model this as being triggered by a transition. 
We attach effects to be executed to transitions because this is less 
restrictive than having a state listener emit effects. Such a listener 
does not know the *full event* since they don't know the action that took 
place, they only know the state transition. Hence, adding the effect to also be 
emitted by the reducer, ensures more information can be modelled within the 
pure and easily testable function.

$$
R \colon S \times A \to \operatorname{Maybe}\langle S \rangle \times E^*.
$$

where * is the [Kleene star operator](https://en.wikipedia.org/w/index.php?title=Kleene_star&oldid=1386877058), so we can commit any finite number of 
sequential events. Also note that we allow invalid state transitions to still 
be able to emit effects, for example if you wanted to report an error or quit.

An effect will eventually need to be interpreted from the data to the actual 
operation, and this is very similar to the design of a compiler or interpreter. 
In fact, we may consider to be implementing a DSL with actions the tokens.

## Runtime
