This is for people who are new to ReconJS but already know ReactJS.

# Hello Recon

For our starting point, we have 100% ReactJS code

```jsx
function Greeting ({ children, lang }) {
  if (lang === "en") return <p>Hello Recon</p>
  if (lang === "es") return <p>Hola Recon</p>
  
  throw new Error ("...")
}

function Page () {
  return <Greeting lang="en" />
}
```

## Recon Views

Here we convert `Greeting` to ReconJS.

*NOTE*: In Recon, we use the term 'View' in place of React Component.

```jsx
import recon from "@reconjs/core"
import { View$ } from "@reconjs/react"

const $ = recon ("@/lib/greeting")

const useGreeting$ = $(() => {
  return View$ (({ children, lang }) => {
    if (lang === "en") return <p>Hello Recon</p>
    if (lang === "es") return <p>Hola Recon</p>
  
    throw new Error ("...")
  })
})

function Page () {
  const Greeting = useGreeting$()
  return <Greeting lang="en">World</Greeting>
}
```

### What is a Recon Component?

Recon Components are like a hybrid of React Hooks and React Components.

For the most part, hooks were just an inspiration but Views (like `useGreeting$`) is literally:
- [x] A Recon Component
  - [x] By convention, Recon Components must end with `$`.
- [x] A React Hook
  - [x] By convention, React Hooks must start with `use`.
- [x] A function that returns a React Component.

### What is `$`?

`$` is the Recon Constructor 
- The primary purpose is to create Recon Components.
- Typically, the constructor is initialized by `const $ = recon ("...")`
- It's weird but the alternative was bundler magic so 🤷 

## Composing Recon Components

Now we can convert `Page` to ReconJS and extract `en` to it's own component.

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

### Terminology

**Recon Reference** - `$greeting` - A signal-like way of representing a virtual value.

**Recon Resolver** - `Value$` or `View$` - What kind of Recon Component is this?

**Composition Layer** - before return - the 'meta' portion of the Recon Component.

**Resolution Layer** - inside resolver - the dynamic, unrestricted portion of the Recon Component.

### Recon Resolver

The resolver is the most important part of the component.
1. It determines what the Recon Component will return when invoked
2. It sets the rules for the Resolution Layer.
3. It informs how and when the Resolution Layer will be invoked.
4. What other Recon Components are permissible.

The return type also dictates the naming convention:
- Example #1: `View$` -> `useFoobar$` -> React Component
- Example #2: `Value$` -> `getFoobar$` -> Recon Reference

### Recon References

`$english` is a Recon Reference.
- Conceptually similar to Signals and Jotai atoms.
- They can only be defined in the Composition Layer.
  - Example: `const $foo = getFoo$()`
- They can only be invoked in the Resolution Layer.
  - Example: `const foo = $foo()`

### Composition Layer

*Example*: `Foo = useFoo$()`.

Describes how this component uses other components.
- Invoked immediately and often re-executed.

You (the developer) are expected to write code in a restricted way in the Composition Layer:
- [x] Only invokes Recon Components or library APIs (name ends in `$` by convention)
- [x] No conditional statements or loops.
- [x] Executable in a server environment.
- [x] Executable immediately.
- [x] Executable on demand with consistency.
- [x] Returns a Recon Resolver.

### Resolution Layer

Example: `View$((props) => <div />)`, inside of `View$`

Describes how this component actually functions

- Restrictions and behavior are dependent on the Recon Resolver.
- Invoked lazily.
- Uses local variables from the Composition Layer.