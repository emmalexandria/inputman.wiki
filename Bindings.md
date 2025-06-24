# Basic Usage Syntax

In `inputman`, there are two types of "binding groups" which can be used separately or mixed and matched. These are "simultaneous" and "sequential" bindings. Simultaneous bindings require all keys in the binding group to be pressed simultaneously to trigger, while sequential bindings require that keys are pressed in a sequence but *not held together*. 

Unfortunately, `inputman` currently only supports bindings which go "one layer deep". This is because internally bindings are stored as a 2 dimensional string array. Changing this is on the roadmap however.

Registering a basic binding on the input manager looks like the following:

```typescript
const inputMan = new InputMan(window);

const success = inputMan.registerBinding("ShiftLeft + KeyD > KeyE", () => console.log("Pressed!"))
```

For this, we would get a binding with two inner simultaneous groups. The first is a group of `ShiftLeft` and `KeyD` (indicated by the `+`), and the other is a group of `KeyE`. This binding will trigger when `ShiftLeft` and and `KeyD` are pressed together, followed by both being released and `KeyE` being pressed. Please note that if only `KeyD` for example was released, then pressing `KeyE` would register as `ShiftLeft+KeyE` and not trigger the binding.

Note that because `inputman` currently only supports bindings by Javascript KeyEvent codes (alongside the custom codes it provides for mouse and controller events), it has no escape character. All of the special characters used in binding strings are uppercase characters.

This also has an implication for binding to certain characters. If we want to bind to `+`, we would create a simultaneous binding of `ShiftLeft` and `Equal`.

## Errors
`inputman` does not throw errors for invalid bindings. This is intentional, and not going to be changed. Instead, it returns a simple `true` or `false`, where `true` indicates the binding was successfully created. 

# Internal Docs
**These docs are for those who intend to contribute to the library.**

In `inputman`, we store bindings as 2D string arrays (called a `BindingDescriptor`).

The binding system is very simple, with most of the heavy lifting being done by `parseBinding` and `Inputs.toBindingDescriptor`. All a `Binding` is in `inputman` is a class which stores the `BindingDescriptor` it matches, with a function to check if it does match. `parseBinding` parses a binding string like that shown above into a `BindingDescriptor`, and `Inputs.toBindingDescriptor` does the same with the sequence of input presses and releases.

This simplicity has its benefit in that it makes it easy to bind across input modes. Binding to ShiftLeft+Mouse0 is as simple as literally binding to ShiftLeft and Mouse0. Managing bindings is one of the main functions of the `InputMan` class itself outside of initialising and holding the different [[layers|Layers]].





