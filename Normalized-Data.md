```Javascript
const data = normalize(response, arrayOf(schema.user))

state = _.merge(state, data.entities)  
```

this would be an ```entities.js``` file located in the reducers directory

```Javascript
import merge from 'lodash/merge';

const initialState = {
  playlists: {},
  songs: {},
  users: {},
};

export default function entities(state = initialState, action) {
  if (action.entities) {
    return merge({}, state, action.entities);
  }

  return state;
}
```