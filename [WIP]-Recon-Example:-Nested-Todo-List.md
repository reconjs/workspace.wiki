```jsx
import recon, { get$, provide$, Model$, Scope$ } from "@reconjs/core"

const $ = recon ("@/todo/type")

const TODO$ = $(class Todo extends String {})

const getRootTodo$ = $(() => {
  return Model$ (TODO$, () => "")
})

const viaTodo$ = $(() => {
  const $todo = getRootTodo$()
  return Scope$ (TODO$, $todo)
})

export function getTodo$() {
  const $Todo = viaTodo$()
  return get$ ($Todo)
}

export function provideTodo$ ($todo) {
  const $Todo = viaTodo$()
  provide$ ($Todo, $todo)
}
```

***

```jsx
"use server"

import $, { exportServer, Data$, Stream$ } from "@reconjs/server"

import { Todo$, getTodo$ } from "@/todo/type"

const getTodoText$ = $(() => {
  const $todo = getTodo$()

  return Data$ (Todo$, async () => {
    const id = $todo()
    return fetchChildTodos (id)
  })
})

const forChildTodos$ = $(() => {
  const $todo = getTodo$()

  return Stream$ (Todo$, async () => {
    const id = $todo()
    return fetchChildTodos (id)
  })
})

export default exportServer ({
  getTodoText$,
  forChildTodos$,
})
```

```jsx
const recon from "@reconjs/core"

export const {
  getTodoText$,
  forChildTodo$,
} = recon ("@/todo/server", () => import ("@/todo/server"))
```

***

```jsx
import recon, { get$ } from "@reconjs/core"
import { Store$, importHooks } from "@reconjs/react"

import { getTodo$ } from "@/todo/type"

const { useState } = importHooks (() => import ("react"))

const $ = recon ("@/todo/checked")

const viaCheckedStore$ = $(() => {
  const $todo = getTodo$()

  return Store$ (() => {
    const [ checked, setChecked ] = useState (false)
    return { checked, setChecked }
  })
})

export function getTodoIsChecked$ () {
  const $CheckedStore = viaCheckedStore$ ()
  return get$ ($CheckedStore, "checked")
}

export function actTodoIsChecked$ () {
  const $CheckedStore = viaCheckedStore$ ()
  return act$ ($CheckedStore, "setChecked")
}
```

***

```jsx
export const useTodo$ = $(() => {
  const $Todos = forChildTodos$ ()

  const List = useList$ ($Todos, ($todo) => {
    provideTodo$ ($todo)
    return useTodo$ ()
  })

  const $text = getTodoText$()

  return View$ (() => (
    <div>
      {$text()}
      <ul>
        <List />
      </ul>
    </div>
  ))
})
```