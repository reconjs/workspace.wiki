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

export function onTodoChecked$ () {
  const $CheckedStore = viaCheckedStore$ ()
  return on$ ($CheckedStore, "setChecked")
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

  const $isChecked = getTodoIsChecked$()
  const onChecked = onTodoChecked$()

  const $text = getTodoText$()

  return View$ ((props) => {
    const text = $text()
    const isChecked = $isChecked()

    const Container = props.as ?? "div"
    return (
      <Container>
        <div>
          <Checkbox value={isChecked} onChecked={onChecked} />
          <span>{text}<span>
        <div>
        <ul>
          <List as="li" />
        </ul>
      </Container>
    )
  }
})
```