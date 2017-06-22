If you are new to the whole flux/redux system, it's pretty easy to grasp the terminology. Here's an overview:

## State
State represents the current "memory" of the application. Essentially, at any given time, all the variables that concern the general memory of application should exist in the State. The level of which you consider global, vs. local, is up to you. Some say nearly everything should be global, some argue otherwise. I personally use global state for anything that's referenced in more then one place, and/or needs to be cached. An important note: State is **immutable**, meaning after every change to the state, a new state object is created fresh and takes it's place. For this reason, functions are not allowed in the State. State is not for _functionality_ but for primitive information.

## Actions
Actions are the intent part to the state management. When you want to modify the state, you call actions. Actions then _describe_ the intended change. Using a constant _action key_ and optionally parameters or _properties_ the state manager has the needed information to make the changes. Because in flux/redux systems actions are propagated globally, actions don't necessarily target one specific modification. Instead, it more of _broadcasts_ the intent and then it is up to the reducers to make the modifications given the information provided.

## Reducers
Reducers are the functional part to the state management. They are functions fed the current state, and the action properties. They return the new modified state (or part thereof). They _bind_ themselves to the action key's. When using the slice mode in statex, this allows multiple reducers to handle actions in their own way, regardless to what other reducers are doing. Meaning: one action can affect multiple parts of the state.

## General Flow
 * An action is dispatched using a _key_ and optionally paramaters. (ie. key = 'ACTION_KEY')
 * State Manager informs all reducers listening for that key of the action
 * The reducers, using the action information if provided, modify the state and return it to the State Manager
 * State Manager updates the global state, and tells all the components relying on it.