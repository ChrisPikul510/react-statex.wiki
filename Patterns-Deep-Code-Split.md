There's plenty of different ways to build your app. This is just a list of suggestions, or different ways I figure you can use this...

## Deep Codes-Split
The original way I learned redux was to break actions, reducers, and state all apart. You can do this as well. Consider this file structure:
 * src/
   * actions/
     * user.js
     * notifications.js
   * reducers/
     * user.js
     * notifications.js
   * state.js

From here you could then do this pattern:
### actions/user.js
```javascript
import Statex from 'react-statex'

export const USER_CHANGE_NAME = 'USER_CHANGE_NAME' //Use constants pattern

export function ChangeName(newName) {
  StateX.dispatchAction(USER_CHANGE_NAME, {
    name: newName
  })
}
```
### reducers/user.js
```javascript
export function HandleChangeName(state, props) {
  state.name = props.name
  return state
}
```
### src/state.js
```javascript
import StateX from 'react-statex'
import * as Actions from './actions/users'
import * as Reducers from './reducers/users'

StateX.initialize({slices: true})

StateX.registerReducer(Actions.USER_CHANGE_NAME, Reducers.HandleChangeName, 'user')
```
### From component
```javascript
import StateX from 'react-statex'
import {ChangeName} from 'src/actions/user.js'

ChangeName('John Smith')
```