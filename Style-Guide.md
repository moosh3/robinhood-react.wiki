action:

```Javascript
import { apiUrl, endpoints } from '../constants/Robin';
import * as types from '../constants/ActionTypes';
import { constructUrl, checkStatus } from '../shared/Utils';


export function requestApiData(*args) {
  return {type: REQUEST_API_DATA, *args};
}

export function recieveApiData(*args) {
  return {type: RECEIVE_API_DATA, *args: json.data};
}

function fetchApiData(*args)) {
  return dispatch =>
    fetch(constructUrl(*args))
      .then(checkStatus)
      .then(response => response.json())
      .then(json => dispatch(recieveApiData))
      .catch(error => console.log(error));
}

function shouldFetchApiData(*args) {
  const data = state.apiData[*arg]
  if (!data) {
    return true
  }
  if (data.isFetching) {
    return false
  }
  return true
}

function fetchApiDataIfNeeded(*args) {
  return (dispatch, getState) => {
    if (shouldFetchApiData(getState(), *args)) {
      return dispatch(fetchApiData(*args))
    }
  }
}
```

action type:

```Javascript
export const RECIEVE_API_DATA = 'RECIEVE_API_DATA';
export const REQUEST_API_DATA = 'REQUEST_API_DATA';
export const REQUEST_FAILURE = 'REQUEST_FAILURE';
```

reducer:

```Javascript
import * as types from '../constants/ActionTypes';

const initialState = {
  isLoggedIn: false,
  *args = {
    ...
  }
}

const _reducer = (state = initialState, action) => {
  switch (action.type) {
    case types.API_REQUEST:
      return {
        ...state,
      };
    case types.REQUEST_SUCCESS:
      return {
        ...state,
      };
    case types.REQUEST_FAILURE:
      return {
        ...state,
      };
    case default:
      return state;
  }
}

export default _Reducer;
```

component:

```Javascript
import React, { Component, PropTypes } from 'react';
import { apiAction, apiActionIfNeeded } from '../actions/ApiActions';

const propTypes = {
  authed: PropTypes.object.isRequired,
  dispatch: PropTypes.func.isRequired,
};

class COMPONENT extends Component {
  componentWillMount() {
    const { dispatch, apiVar } = this.props;
    dispatch(apiActionIfNeeded(apiVar));
  }

  classMethod() {
    const { dispatch, apiVar, ... } = this.props;
    const ... = ...[...];
    if (!...) {
      return;
    }

  render() {
    const { authed, dispatch, ... } = this.props;
    const ... = ...[...];
    if (!...) {
      return <Loading />;
    }

    const isActive = // etc, you get the idea. 

    return (
      <div className=''>
        <...
        />
      </div>
    );
  }
}

COMPONENT.propTypes = propTypes;

export default COMPONENT;
```

container:

```Javascript
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { COMPONENT } from '../components/COMPONENT';

class COMPONENTContainer extends Component {
  render() {
    return <COMPONENT {...this.props} />;
  }
}

function mapStateToProps(state) {
  const { authed, entities, path, ... } = state;
  const { ..., ... } = entities;
  const { path } = navigator.route;

  return {
    authed,
    entities,
  };
}

export default connect(mapStateToProps)(COMPONENTContainer)
```