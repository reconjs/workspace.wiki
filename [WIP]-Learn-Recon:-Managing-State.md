# The User Cookie

```jsx
import recon from "@reconjs/core"
import { ReactValue$ } from "@reconjs/react"
import { useCookieState } from "..."
```

# Scopes Defaults

```jsx
import recon, { get$, provide$, Model$, Scope$, Cookie$ } from "@reconjs/core"
import { ReactModel$ } from "@reconjs/react"
import { useCookieState } from "..."

const $ = recon ("@/lib/person")

const PERSON$ = $(class Person extends String {})

export const getUser$ = $(() => {
  return ReactModel$ (PERSON$, () => {
    const [ user ] = useCookieState ("user")
    if (!user) throw new Error ("No user!")
    return user.id
  })
})

const viaPerson$ = $(() => {
  const $person = getUser$()
  return Scope$ ($person)
})

// just for convenience:

export function getPerson$() {
  const $Person = getPerson$()
  return get$ ($Person)
}

export function providePerson$ ($person) {
  const $Person = viaPerson$()
  provide$ ($Person, $person)
}
```

Here we make some manual API calls:

```jsx
import recon from "@reconjs/core"
import { cache, use } from "react"
import { ReactValue$ } from "@reconjs/react"

const $ = recon ("@/todo/data")

const fetchTodos = cache (async () => {
  // ...
})

const getTodoText$ = $(() => {
  const $todo = useTodo$()

  return ReactValue$ (() => {
    const id = $todo ()
    const todos = use (fetchTodos())
    const { text } = todos.find (t => t.id === id)
    return text
  })
})

const forTodos$ = $(() => {
  const $todo = useTodo$()
  const $todo = useTodo$()
})
```

## Recursion

```jsx
import recon from "@reconjs/core"

import { getTodo$ } from "@/todo/type"
import { getText$, forChildTodos$ } from "@/todo/server"

const $ = recon ("@/todo/view")

const useTodo$ = $(() => {
  const $text = getTodoText$()
  const $Todos = forChildTodos$()

  const TodoCheckbox = useTodoCheckbox$()

  const List = useList$ ($Todos, ($todo) => {
    provideTodo$ ($todo)
    return useTodo$()
  })

  return View$ ((props) => {
    const text = $text()

    return (
      <li>
        <div>
          <TodoCheckbox />
          {text}
        <div>
        <ul>
          <List />
        </ul>
      </li>
    )
  }
})

export const useTodoList$ = $(() => {
  const $Todos = forChildTodos$()

  const List = useList$ ($Todos, ($todo) => {
    return 
  })
})
```

***

```jsx
import recon, { get$ } from "@reconjs/core"
import { ReactStore$, importHooks } from "@reconjs/react"

import { getTodo$ } from "@/todo/type"
import { Checkbox } from "..."

const { useEffect, useState } = importHooks (() => import ("react"))
const { useStruct } = importHooks (() => import ("...")

const $ = recon ("@/todo/checked")

const useCheckedState$ = $(() => {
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

    return useStruct ({
      checked, 
      setChecked,
    })
  })
})

export const useTodoCheckbox$ = $(() => {
  const useCheckedState = useCheckedState$()

  return View$ (() => {
    const { checked, setChecked } = useCheckedState()

    const onChange = useCallback (() => {})

    return <Checkbox value={checked} onChange={setChecked} />
  })
})
```

***

```jsx
import $ from "recon"

import {} from "@/todo/checked"

```