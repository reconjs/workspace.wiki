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

This is how we render it:

```jsx
import recon, { get$ } from "@reconjs/core"
import { ReactStore$, importHooks } from "@reconjs/react"

import { getTodo$ } from "@/todo/type"
import { getText$, forChildTodos$ } from "@/todo/server"
import { useCheckedState } from "@/todo/checked"

const { useEffect, useState } = importHooks (() => import ("react"))

const $ = recon ("@/todo/view")

export const useTodo$ = $(() => {
  const $Todos = forChildTodos$()

  const List = useList$ ($Todos, ($todo) => {
    provideTodo$ ($todo)
    return useTodo$()
  })

  const $text = getTodoText$()

  return View$ ((props) => {
    const Container = props.as ?? "div"

    const text = $text()
    const { checked, setChecked } = useCheckedState()

    return (
      <Container>
        <div>{text}<div>
        <ul>
          <List as="li" />
        </ul>
      </Container>
    )
  }
})
```

***

```jsx
import recon, { get$ } from "@reconjs/core"
import { ReactStore$, importHooks } from "@reconjs/react"

import { getTodo$ } from "@/todo/type"

const { useEffect, useState } = importHooks (() => import ("react"))

const $ = recon ("@/todo/checked")

export const useCheckedState$ = $(() => {
  const $todo = getTodo$()

  return ReactStore$ (() => {
    const todo = $todo()

    const key = `checked?todo=${todo}`
    const getStorage = () => localStorage.getItem (key) ?? false

    const [ checked, setChecked ] = useState (false)

    useEffect (() => {
      setChecked (getStorage())
    }, [ todo ])

    useEffect (() => {
      if (checked !== getStorage()) {
        localStorage.setItem (key, val)
      }
    }, [ checked ])

    return { checked, setChecked }
  })
})
```

Now we add the Checkbox

```jsx
import recon, { get$ } from "@reconjs/core"
import { ReactStore$, importHooks } from "@reconjs/react"

import { getTodo$ } from "@/todo/type"

const { useEffect, useState } = importHooks (() => import ("react"))

const $ = recon ("@/todo/view")

export const useTodo$ = $(() => {
  const $Todos = forChildTodos$ ()

  const useCheckedState = useCheckedState$()

  const List = useList$ ($Todos, ($todo) => {
    provideTodo$ ($todo)
    return useTodo$ ()
  })

  const $text = getTodoText$()

  return View$ ((props) => {
    const Container = props.as ?? "div"

    const text = $text()
    const { checked, setChecked } = useCheckedState()

    return (
      <Container>
        <div>
          <Checkbox value={checked} onChange={setChecked} />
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