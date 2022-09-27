# MVC Consideration

## Controller

  * Since **_C_** manipulates **_M_**, it is closely related to **_M_** ... `Controller#setModelProperty()`
  * Don't have a **_V_**
  * `FooController`

  For most platforms View and Controller consist of the same component, so this is an extraction of those. e.g. `SwingController`

## Model

  * **_M_** wants to be a POJO
  * Don't want to have `ViewListener` → AOP?
  * There are also models for screen transitions and screen appearance only (normal models are supposed to be saved data)

## View

  * `ViewListener` should belong to **_V_**
  * Don't take **_C_**