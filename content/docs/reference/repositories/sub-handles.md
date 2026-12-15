---
title: Sub-handles
template: docs
---

Sometimes it is useful to "deep link" to a specific part of a document. For
example, if you want to attach comments to a text document, it's useful to store
those comments outside the document: the commenter may not have edit
permissions, or you may want to keep different commenters from editing each
other's comments.

Automerge supports this with **sub-handles**. A sub-handle is a `DocHandle`
scoped to a path or text range inside a document, created via `handle.sub(...)`:

```typescript
const handle = await repo.create({
  todos: [
    { title: "First", done: false },
    { title: "Second", done: true },
  ],
})

const doneSub = handle.sub("todos", 0, "done")
// Logs false
console.log("first todo done:", doneSub.doc())
```

Calling `handle.sub(...)` with the same path returns the same `DocHandle`
instance (`handle.sub("todos", 0) === handle.sub("todos", 0)`).

## Making changes

Sub-handles let you write directly to the subsection they point to. To replace a
value (such as a primitive), pass the new value directly to `change()`:

```typescript
await doneSub.change(true)
// Logs true
console.log("first todo done:", doneSub.doc())
```

When a sub-handle points to an object or array, pass a callback to mutate it in
place (just like a root `DocHandle`; return values from callbacks are ignored):

```typescript
const firstTodoSub = handle.sub("todos", 0)
await firstTodoSub.change(todo => {
  todo.done = true
})
// Logs { title: "First", done: true }
console.log("first todo:", firstTodoSub.doc())
```

## Text ranges with `cursor()`

Sub-handles can use `cursor(start, end)` to reference a specific range inside a
collaborative string:

```typescript
import { cursor } from "@automerge/automerge-repo"

const handle = await repo.create({
  message: "Hello world",
})

const rangeSub = handle.sub("message", cursor(0, 5))
// Logs "Hello"
console.log(rangeSub.doc())

await rangeSub.change("Hi")
// The text is replaced at the range; logs "Hi world"
console.log(handle.fullDoc().message)
```

Use `rangeSub.range` and `rangeSub.rangePositions()` to inspect the underlying
cursor range and its current `[startIndex, endIndex]` positions.

## Removing values

`remove()` deletes the property, substring, or array element a sub-handle points
to:

```typescript
const handle = await repo.create({
  user: {
    name: "Alice",
    age: 30,
    hobbies: ["biking", "spelunking", "weaving"],
  },
})

const ageSub = handle.sub("user", "age")
await ageSub.remove()
// Logs undefined
console.log("age is", handle.fullDoc().user.age)

const nameSub = handle.sub("user", "name", cursor(2, 5))
await nameSub.remove()
// Logs "Al"
console.log("name is", handle.fullDoc().user.name)

const bikingHobbySub = handle.sub("user", "hobbies", 0)
await bikingHobbySub.remove()
// Logs ["spelunking", "weaving"]
console.log("hobbies are", handle.fullDoc().user.hobbies)
```

## Pattern matching

Instead of hardcoding array indices, sub-handles can match array elements by
property values:

```typescript
const handle = await repo.create({
  users: [
    { id: "a", name: "Alice" },
    { id: "b", name: "Bob" },
    { id: "c", name: "Charlie" },
  ],
})

const bobSub = handle.sub("users", { id: "b" })
await bobSub.remove()

// Logs the objects for Alice and Charlie
console.log(handle.fullDoc().users)
```

## URLs and Events

Every sub-handle has a `url` property encoding both the document ID and the
scoped path/range. You can share this URL like any other Automerge URL and open
it directly with `repo.query()` or `repo.find()`:

```typescript
const foundSub = await repo.find(firstTodoSub.url)
console.log(foundSub.doc())
```

Sub-handles also emit `"change"` events scoped to their path (with `doc` and
`patches` relative to the sub-handle, and `scopeReplaced: true` when the entire
subtree was replaced or removed), and expose `sub.path` and `sub.contains(other)`
for path introspection.

The sub-handles API is currently experimental and may change in a future
release.
