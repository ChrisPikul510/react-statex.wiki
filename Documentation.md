# Classes
 * StateX - The global manager (singleton)
 * Component - Individual listening component

## StateX
### Static Function: StateX.initialize(options?<object>, initState?<object>)
 * options - Object, optional
   * debug<boolean> - If true, outputs console.log commands during the state management process (TURN OFF FOR PRODUCTION)
   * slices<boolean> - If true, uses slices mode
 * initState - Object, optional. The initial state object StateX will use to start with.

### Static Function: StateX.registerReducer(actionKey<string>, reducer<function>, sliceKey?<string>)
 * actionKey - String, required. The action constant to listen for
 * reducer - Function, required. The reducer function to call on action
 * sliceKey - String, if using slices. The slice key the reducer will modify (note in slices, the reducer will only be provided the relative slice)

### Static Function: StateX.dispatchAction(actionKey<string>, props?<object>)
 * actionKey - String, required. The constant string action key to invoke
 * props - Object, optional. Any parameters needed by the reducers

## Component - **inherits React.Component**
### Property: watching
String array, defaults to ['*']. Each string in the array maps to a slice. The default wild-card '*' means to listen to the whole thing.

### Function: mapState(state) => object
Function called by StateX when the state/slice is modified. The state parameter given is the whole global state. Returns a pure object representing the translation from global state, to what the component uses. The results of this function get mapped into the `React.Component.setState()` function, so they are referable (and can collide) with the component state 
