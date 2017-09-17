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
  * Routes: `/login` and `/signup`
  * State: `errors`


## `Poet`
* `PoetDetail`
  * State: `poets`
* `TopPoemsIndex`
  * State: `poems`

## `Poem`
* `PoemDetail`
  * State: `poems`
* `PoemText`
  * State: `poems`, `annotations`

## `Annotation`
* `AnnotationForm`
* `AnnotationDetail`
  * State: `annotations`
  * `VoteContainer` + `VoteButtons`
  * `CommentIndex`
    * State `comments`
  * `CommentForm`
    * State `errors`





