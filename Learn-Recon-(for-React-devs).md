This is for people who are new to ReconJS but already know ReactJS.

# Hello World

For our starting point, we have 100% ReactJS code

```jsx
function Greeting ({ children, lang }) {
  if (lang === "en") return <p>Hello World</p>
  if (lang === "es") return <p>Hola World</p>
  
  throw new Error ("...")
}

function Page () {
  return <Greeting lang="en" />
}
```

## Converting `Greeting` to ReconJS?

NOTE: When you see "View" that's equivalent to React Component.

```jsx
import recon from "@reconjs/core"
import { View$ } from "@reconjs/react"

const $ = recon ("@/lib/greeting")

const useGreeting$ = $(() => {
  return View$ (({ children, lang }) => {
    if (lang === "en") return <p>Hello World</p>
    if (lang === "es") return <p>Hola Mundo</p>
  
    throw new Error ("...")
  })
})

function Page () {
  const Greeting = useGreeting$()
  return <Greeting lang="en">World</Greeting>
}
```

As you can see, Recon Components are similar to React Hooks. In the case of `useGreeting$` it's both:
- By convention, React Hooks must start with `use`.
- By convention, Recon Components are named with the pattern `fooBar$` where `foo` is a verb.
- Recon Components are created by `$(() => ...)`

NOTE: I know `$` is a bit of a "magical" API but it's better than the alternative: bundler magic!

## Converting `Page` to ReconJS?

```jsx
// ...

const usePage$ = $(() => {
  const Greeting = useGreeting$()

  return View$ (() => {
    return <Greeting lang="en" />
  })
})
```



Recon Components are defined in three sequential parts:
1. Composition Layer (before return) 
  - Describes how this component uses other components.
  - Example: `Foo = useFoo$()`
  - Invoked eagerly, heavy restrictions.
2. Recon Resolver (return wrapper) 
  - Describes how this component can be used by others.
  - Only used with return.
  - Example: `View$` is a Recon Resolver.
3. Resolution Layer (return body)
  - Describes how this component functions
  - Example: `(props) => <div />`
  - Invoked lazily, depends on the Recon Resolver.
  - Uses local variables from the Composition Layer.

You (the developer) are expected to follow certain rules in the Composition Layer:
- [x] Only invokes Recon Components or library APIs (name ends in `$` by convention)
- [x] No conditional statements or loops.
- [x] Executable in a server environment.
- [x] Executable immediately.
- [x] Executable on demand with consistency.
- [x] Returns a Recon Resolver.

## Converting `"en"` to ReconJS.

We might be going a little overboard...

```jsx
import { Value$ } from "@reconjs/core"

// ...

const getEnglish$ = $(() => {
  return Value$ (() => {
    return "en"
  })
})

const usePage$ = $(() => {
  const Greeting = useGreeting$()
  const $english = getEnglish$()

  return View$ (() => {
    const lang = $english()
    return <Greeting lang={lang} />
  })
})
```

### `$english` is a Recon Reference.
Virtual values. Conceptually similar to Signals and Jotai atoms.
- They can only be defined in the Composition Layer.
  - Example: `const $foo = getFoo$()`
- They can only be invoked in the Resolution Layer.
  - Example: `const foo = $foo()`

### The Recon Resolver effects return type of the Recon Component.
Subsequently, the return type dictates the naming convention:
- Example #1: `View$` -> `useFoobar$` -> React Component
- Example #2: `Value$` -> `getFoobar$` -> Recon Reference
- Example #3: `Model$` -> `getFoobar$` -> Recon Reference

# Passing Arguments

```jsx
const LANG$ =
```

Now we're going to change `usePage$` to show both the Spanish and English greetings!

```jsx
import recon from "@reconjs/core"
import { View$ } from "@reconjs/react"

const $ = recon ("@/lib/greeting")

const useGreeting$ = $(() => {
  return View$ (({ children, lang }) => {
    if (lang === "en") return <p>Hello World</p>
    if (lang === "es") return <p>Hola Mundo</p>
  
    throw new Error ("...")
  })
})

const usePage$ = $(() => {
  const Greeting = useGreeting$()
  return View$
})
```