## Basic syntax

In `inputman`, there are two types of "binding groups" which can be used separately or mixed and matched. These are "simultaneous" and "sequential" bindings. Simultaneous bindings require all keys in the binding group to be pressed simultaneously to trigger, while sequential bindings require that keys are pressed in a sequence but *not held together*. 

For example, if I were to create an `inputman` binding using the builtin `createBinding` (arguments: `string`) function like so:

```typescript
const binding = createBinding("ShiftLeft + KeyD > KeyE"])
```

we would get a binding with two inner simultaneous groups. The first is a group of `ShiftLeft` and `KeyD` (indicated by the `+`), and the other is a group of `KeyE`, contained in an outer sequential group of both created by the `>`.

We can also create groups of bindings using curly braces. 

Note that because `inputman` currently only supports bindings by Javascript KeyEvent codes (alongside the custom codes it provides for mouse and controller events), it has no escape character. All of the special characters used in binding strings are uppercase characters.

This also has an implication for binding to certain characters. If we want to bind to `+`, we would create a simultaneous binding of `ShiftLeft` and `Equal`.

## Errors
`inputman` does not throw errors for invalid bindings. This is intentional, and not going to be changed. Instead, it returns a simple `true` or `false`, where `true` indicates the binding was successfully created. 



