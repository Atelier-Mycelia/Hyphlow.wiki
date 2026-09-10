# Hyphlow Variable Type Architecture (Code-Only)

> This document explains how Hyphlow variable types are structured in code and how to add new ones.
> It intentionally doesn't worry much about how to show those variables in the editor.

---

## Overview

Hyphlow variables are built around a core abstraction:

- **`IVariable`**: common runtime interface for variable-like objects.
- **`Muscariable`**: abstract base implementation of `IVariable` (non-generic root).
- **`Muscariable<T>`**: generic typed base for concrete value types.

Concrete variable types (like IntMuscariable and AudioClipMuscariable) inherit from Muscariable<T>. They also have VariableInfo attributes so Hyphlow can properly register them.

---

## Core Classes and Concepts

## 1) `Muscariable` (non-generic base)

This provides shared variable identity and metadata fields, including:

- Key (string)
  - This also functions as the var's name
- Scope (AccessScope)
  - To help control what can see or change this instance through the visual-scripting interface
- ItemId (byte)
  - This helps uniquely identify the var _in the context of whatever owns it._ This means that a Muscariable with an id of 3 in one Flowchart can be totally separate from another Muscariable with an id of 3 in some other FC.
- BoxedValue (object-level value access through `IVariable` contract)

It also handles:
- semantic equality behavior (base-level `Equals`/operators),
- legacy field migration during deserialization (`OnAfterDeserialize`),
- common construction/copy paths from other `IVariable` instances.

Use this as the common runtime shape for “any variable”.

---

## 2) `Muscariable<T>` (typed base)

This itself is a subclass of the non-generic Muscariable base. This typed version is what almost all concrete types inherit from. It gives you:

- strongly typed Value access (`T`),
- inherited boxed/object access through `IVariable`,
- inherited key/scope/id lifecycle from `Muscariable`,
- default compare/apply/reset behavior (overridable in subclasses).

This is the class you usually inherit when creating a custom variable type.

---

## 3) `VariableInfo` Attribute

Each concrete Muscariable needs one of these so (again) Hyphlow can properly register them. 
You need to pass the following to the VariableInfo constructor:

- category/group name (menu grouping),
- human-readable type name,
- `Type` of the underlying content (`typeof(T)`).

For cases where you don't want a Muscariable to be selectable in visual-scripting, you'd also want to set showInMenu to false.


---

## 4) Factory / conversion pathways

Hyphlow uses type-based creation and conversion helpers (e.g. variable factory + `VarUtils` extensions) so code can move between:

- a general `IVariable`,
- a concrete `Muscariable`,
- or a newly created variable for a requested content type.

Notable utility behavior:
- `ToMuscariable(...)` can convert an `IVariable` into a `Muscariable` instance.
- content-type-based factory creation lets runtime code ask for “variable for `typeof(X)`” and receive the mapped concrete class.

---

## Adding a custom variable type (runtime/code path)

This section is the recommended minimum for code-only type integration.

### Step 1: define the class

Create a serializable class that inherits `Muscariable<TYourType>`.

```csharp name=MyTypeMuscariable.cs
using System;
using AtMycelia.Hyphlow;

[Serializable]
[VariableInfo("Custom", "MyType", typeof(MyType))]
public class MyTypeMuscariable : Muscariable<MyType>
{
    public MyTypeMuscariable() : base() { }
}
```

That is enough for many plain data/object wrapper types.

---

### Step 2: add behavior only if your type needs it

Override base behavior only when default semantics are not sufficient:

- `Apply(...)` for assignment operators that require domain logic.
- `Evaluate(...)` for custom comparison semantics.
- `OnReset()` for cleanup/reset rules.
- `Value` property if setting value must update cached references or derived state.

Example scenarios:
- Unity reference wrappers that cache companion objects.
- physics-like wrappers that only support specific operators.
- value types requiring normalization or validation on assignment.

---

### Step 3: ensure the type is reachable by content-type creation

Your `VariableInfo(..., typeof(MyType))` annotation is the key bridge for type-based creation flows.
If runtime code calls “create variable for content type `MyType`”, Hyphlow can resolve your class when metadata discovery is in place.

---

## Example: minimal vs advanced implementations

### Minimal wrapper type

Use this when the default generic behavior is enough.

```csharp name=TagMuscariable.cs
using System;
using AtMycelia.Hyphlow;

[Serializable]
[VariableInfo("Custom", "Tag", typeof(string))]
public class TagMuscariable : Muscariable<string>
{
    public TagMuscariable() : base() { }
}
```

### Advanced wrapper with custom semantics

Use this when operations must be restricted or specialized.

```csharp name=HealthMuscariable.cs
using System;
using AtMycelia.Hyphlow;
using UnityEngine;

[Serializable]
[VariableInfo("Gameplay", "Health", typeof(float))]
public class HealthMuscariable : Muscariable<float>
{
    public HealthMuscariable() : base() { }

    public override void Apply(SetOperator op, float toApply)
    {
        switch (op)
        {
            case SetOperator.Assign:
                Value = Mathf.Max(0f, toApply);
                break;
            default:
                Debug.LogError($"Unsupported operator {op} for {nameof(HealthMuscariable)}");
                break;
        }
    }

    public override bool Evaluate(CompareOperator op, float other)
    {
        return op switch
        {
            CompareOperator.Equals    => Mathf.Approximately(Value, other),
            CompareOperator.NotEquals => !Mathf.Approximately(Value, other),
            CompareOperator.LessThan  => Value < other,
            CompareOperator.GreaterThan => Value > other,
            _ => false
        };
    }
}
```

---

## Design guidelines

- Prefer inheriting `Muscariable<T>` over implementing `IVariable` from scratch.
- Keep `VariableInfo` aligned with the true content type (`typeof(T)`).
- Override behavior only where domain rules demand it.
- Keep equality/hashcode coherent if you override one.
- If preserving backward compatibility for renamed/moved classes, use Unity migration attributes (`MovedFrom`, `FormerlySerializedAs`) as needed.

---

## Runtime usage patterns

Once registered/discoverable, custom variables can participate in the same runtime APIs used by built-in types, such as:

- adding variables to a `Flowchart`,
- creating new variables by content type,
- resolving by key/id/type through variable manager/source interfaces.

This keeps custom types first-class in runtime systems without special-case plumbing.
