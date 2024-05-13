ReconJS doesn't manage your state, it just distributes it.

`Hook$` allows us to define a "Recon Hook"
- Recon Hooks are wrappers around React Hooks.
- Recon manages the React Component itself, hoisting it for sharing/dedupe purposes.

`use$ (hook)` creates a React Hook that calls the Recon Hook.
`get$ (hook)` allows us to read the Recon Hook as if it were a Recon Ref.
- NOTE: All functions are replaced with dummy functions.

How do we manage state? With `Hook$` of course!

This automatically creates and hoists a component up the React tree to manage the state.

```jsx
const viaAuth$ = $(() => {
  return Hook$ (() => {
    const [ user, setUser ] = useState (null)

    function logout() {
      return setUser (null)
    }

    function login (newUser) {
      if (user) throw new Error ("Already logged in")
      if (!newUser) throw new Error ("User ID required")
      setUser (newUser)
    }

    return { user, logout, login }
  })
})

const getUser$ = $(() => {
  const $Auth = viaAuth$()
  const $auth = get$ ($Auth)

  return Model$ (USER$, () => {
    const { user } = $auth()
    return $user()
  })
})

const useLogoutButton$ = $(() => {
  const $Auth = viaAuth$()
  const useAuthStore = use$ ($AuthStore)

  return View$ (() => {
    const { onLogout } = useAuthStore()

    return (
      <Button onClick={onLogout}>
        Log Out
      </Button>
    )
  })
})
```

IDEA #2: `Context$` based approach

**`react$` Hooks in Recon**

```jsx
import recon, { Model$ } from "@reconjs/core"
import { createContext } from "react"

const $ = recon ("@/lib/user")

const USER$ = $(class User extends String {})

const AuthContext = createContext (null)

function AuthProvider ({ children }) {
  const [ user, setUser ] = useState (null)

  function onLogout () {
    return setUser (null)
  }

  function onLogin (newUser) {
    if (user) throw new Error ("Already logged in")
    if (!newUser) throw new Error ("User ID required")
    setUser (newUser)
  }

  return (
    <AuthContext value={{ user, logout, login }}>
      {children}
    </AuthContext>
  )
}

const getUser$ = $(() => {
  const $user = react$ (() => {
    const auth = use (AuthContext)
    return auth.user
  })

  return Model$ (USER$, () => {
    return $user()
  })
})
```

**Storing State**

```jsx
import recon, { Model$ } from "@reconjs/core"
import { Context$, hooks } from "@reconjs/react"
import { useState } from "react"

// workaround for React's "use client" checks
const { useState } = hooks (import ("react"))

const $ = recon ("@/lib/user")

const USER$ = $(class User extends String {})

const useAuthContext$ = $(() => {
  return Context$ (() => {
    const [ user, setUser ] = useState (null)

    function logout() {
      return setUser (null)
    }

    function login (newUser) {
      if (user) throw new Error ("Already logged in")
      if (!newUser) throw new Error ("User ID required")
      setUser (newUser)
    }

    return { user, logout, login }
  })
})

const getUser$ = $(() => {
  const AuthContext = useAuthContext$()

  const $user = react$ (() => {
    const auth = use (AuthContext)
    return auth.user
  })

  return Model$ (USER$, () => {
    return $user()
  })
})
```

**Events**

```jsx
const onLogin$ = $(() => {
  const AuthContext = useAuthContext$()

  const onLogin = react$ (() => {
    const auth = use (AuthContext)
    return auth.onLogin
  })

  return Event$ ((newUser) => {
    onLogin (newUser)
  })
})

const useLogoutButton$ = $(() => {
  const onLogout = onLogout$()

  return View$ (() => {
    <Button onClick={onLogout}></Button>
  })
})
```

--- DEPRECATED BELOW ---

**Hoisting State**

Let's say we are building a Menu in our Navbar that is hidden by default.

Here is the React version:

```jsx
const MenuContext = createContext (null)

function MenuProvider ({ children }) {
  const [ showing, setShowing ] = useState (false)

  return (
    <MenuContext value={{ showing, setShowing }}>
      {children}
    </MenuContext>
  )
}

function MenuDrawer () {
  const { showing, setShowing } = use (MenuContext)

  if (!showing) return null

  return (
    <Drawer onClose={() => setShowing (false)}>
      ...
    </Drawer>
  )
}

function AppLayout ({ children }) {
  const { showing, setShowing } = use (MenuContext)
  
  return (
    <Veil active={showing}>
      <header>
        <MenuIcon onClick={() => setShowing (true)}>
        ...
      </header>
      {children}
    </Veil>
  )
}

function App () {
  return (
    <MenuProvider>
      <MenuDrawer />
      <AppLayout>
        ...
      </AppLayout>
    </MenuProvider>
  )
}
```

**`react$` Hooks in Recon**

```jsx
import recon from "@reconjs/core"
import { react$, use$ } from "@reconjs/react"
import { createContext, use } from "react"

// ...

const getMenuShowing$ = $(() => {
  const getShowing = react$ (() => {
    const { showing } = use (MenuContext)
    return showing
  })

  return Value$ (() => {
    return getShowing()
  })
})

const onMenuClose$ = $(() => {
  const setShowing = react$ (() => {
    const { setShowing } = use (MenuContext)
    return setShowing
  })

  return Event$ (() => {
    const showing = $showing()
    setShowing (showing)
  })
})
```

**ReconRoot**

```jsx
// ...
function App () {
  return (
    <MenuProvider>
      <ReconRoot>
        <MenuDrawer />
        <AppLayout>
          ...
        </AppLayout>
      </ReconRoot>
    </MenuProvider>
  )
}
```

**Shared Stores**

What if we wanted to `useState` instead?

```jsx

import { use$ } from "@reconjs/react"

const { useState } = importHooks (() => import ("@/lib/menu"))

const useMenuContext$ = $(() => {
  return use$ (() => {
    const [ showing, setShowing ] = useState (false)
    return { showing, setShowing }
  })
})

const getMenuShowing$ = $(() => {
  const MenuContext = useMenuContext$()

  const getShowing = react$ (() => {
    const { showing } = use (MenuContext)
    return showing
  })

  return Value$ (() => {
    return getShowing()
  })
})

const onMenuChange$ = $(() => {
  const MenuContext = useMenuContext$()

  const setShowing = react$ (() => {
    const { setShowing } = use (MenuContext)
    return setShowing
  })

  return Event$ ((nextShowing: boolean) => {
    setShowing (nextShowing)
  })
})
```

**Scopes Defaults**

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

**Recursion**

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