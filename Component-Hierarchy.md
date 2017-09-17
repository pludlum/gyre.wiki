# React Component Hierarchy

## Functional Component Hierarchy

* `Root` 
  * `App` 
    * `NavBar`
    * `Mainpage`

## `NavBar`
* `NavBar`
  * Components:
    * `SessionButtonContainer` + `SessionButtons`
      * State: `session`
    * `Logo`
      * State: `ui`

## `Session`

* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: 'errors'


