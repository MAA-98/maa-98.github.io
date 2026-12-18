---
layout: post
title: "The Archetype of a Simple App Architecture"
date: 2026-12-17
math: true
---

# WIP: The Archetype of a Simple App

This article is an exposition of how apps with a single authoritative state can
be modelled, and how that model can be implemented in TypeScript or PureScript
without dependencies.

*This is meant as a motivating article for Redux-style architecture.*

### Definitions

We define *state* as a value that may change and that persist over the 
lifetime of the application (outside setup and teardown).

We define a *trivial app model* as one without a state. 

We define a *simple app model* as one with a single state.

# Why State?

Not every software is fit for state to be a significant part of its model. For 
example, some software is better considered as a data pipeline, but apps often 
end up having state determining what inputs do and what outputs, such as UI, 
are made. Therefore controlling how it is changed and observed becomes more 
significant as the app gets more complicated.

We consider here one authoritative state, where things start getting 
interesting but before we have multiple distributed states interacting with 
each other.

## Actions

We'll define an action as a transition of a state from one value to another.
We can therefore model a state and its actions as a function, sometimes 
called a *reducer*:

$$
\mathrm{R} \colon S \times A \to S.
$$

Not every action is viable for every state value though, e.g. trying to move a 
character in a game while in the start menu. Rather than returning the same
state value, we'll model invalid actions explicitly with a `Maybe`.

This makes a distinction between valid actions not changing state by 
happenstance and an action being always invalid for the state.

Therefore, using angle brackets to denote operations on sets:

$$
\begin{aligned}
\operatorname{Maybe}\langle T \rangle &:= T \sqcup \{\mathrm{Nothing}\}, \\
\\
R &\colon S \times A \to \operatorname{Maybe}\langle S \rangle.
\end{aligned}
$$

Note $\{\mathrm{Nothing}\}$ is a set with a single element, not an empty set. 

The distinction between an action not being valid and not changing state can 
make later analysis easier.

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

type CounterAction = 
  | { counterActionType: 'increment' }
  | { counterActionType: 'decrement' }
  | { counterActionType: 'reset' }
  
type Reducer<State, Action> = 
  (state: State, action: Action) => Maybe<State>

const counterReducer: Reducer<number, CounterAction> = (state, action) => {
  switch (action.counterActionType) {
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

counterStore.apply({ counterActionType: 'increment' })
console.log('After Increment:', counterStore.getState())

counterStore.apply({ counterActionType: 'decrement' })
console.log('After Decrement:', counterStore.getState())

counterStore.apply({ counterActionType: 'decrement' })
console.log('After Another Decrement:', counterStore.getState())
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

import Data.Maybe (Maybe(..), fromMaybe)
import Effect (Effect)
import Effect.Console (log)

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

apply :: CounterState -> Action -> CounterState
apply state action =
  fromMaybe state (reducer state action)

main :: Effect Unit
main = do
  let state0 = initialState
  let state1 = apply state0 Increment
  let state2 = apply state1 Decrement
  let state3 = apply state2 Decrement

  log ("Initial: " <> show state0.count)
  log ("After Increment: " <> show state1.count)
  log ("After Decrement: " <> show state2.count)
  log ("After Another Decrement: " <> show state3.count)
```

## Effects and Purity

The reducers defined above are *pure relative to state*, meaning that calling
the reducer to get a result does not affect the state itself. Except in the 
OOP example, the effect on the state is isolated to an `apply` function. 

WIP
