action:

```Javascript
import { apiUrl, endpoints } from '../constants/Robin';
import * as types from '../constants/ActionTypes';
import { constructUrl, checkStatus } from '../shared/Utils';

export function getApiData(*args)) {
  return dispatch =>
    fetch(constructUrl(*args))
      .then(checkStatus)
      .then(res => res.json())
      .then(res => dispatch(apiSuccess))
      .catch(error => apiFailure(error));
}

export function apiSuccess(res) {
  return {type: API_SUCCESS, res};
}

export function apiFailure(error) {
  return {type: API_FAILURE, error};
}
```

action type:

```Javascript
export const API_REQUEST = 'API_REQUEST';
export const REQUEST_SUCCESS = 'REQUEST_SUCCESS';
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

export default class COMPONENT extends Component {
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