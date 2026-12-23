---
name: csharp-unions-closed-hierarchies
description: Model closed sets of alternatives with C# 15 union types and closed class hierarchies, and keep switches over them compiler-checked. Use when choosing between a union, a closed record hierarchy, and an enum; designing result types, state machines, commands, events, or actor messages; replacing nullable "bag" results, marker interfaces, or OneOf-style libraries; fixing CS8509, CS8524, CS8655, CS8846, CS8121, or SwitchExpressionException; or serializing unions and closed hierarchies with System.Text.Json.
user-invocable: false
---

# C# 15 Unions and Closed Hierarchies

Both features declare a complete set of alternatives, so a `switch` expression that covers them all needs no default arm. Add an alternative later, and every switch that doesn't handle it produces a compiler warning. That warning is the reason to use either feature. Most of this skill is about not losing it.

```csharp
// Union: composes existing, unrelated types into one value
public readonly union PlaceOrderResult(OrderPlaced, OutOfStock, InvalidOrder);

// Closed hierarchy: a base class whose direct subtypes must live in its own assembly
public closed record PaymentMethod;
public sealed record CreditCard(string Last4) : PaymentMethod;
public sealed record BankTransfer(string AccountNumber) : PaymentMethod;
public sealed record Cash : PaymentMethod;
```

## When to Use This Skill

- Choosing how to model "exactly one of these" in a return type, state, command, event, or message
- Replacing a result type made of `IsSuccess` plus nullable fields, or a `null` that carries meaning
- Reviewing a `switch` with a `_` or `default` arm over a set the code owns
- Diagnosing `SwitchExpressionException`, or a pattern that unexpectedly doesn't match a union
- Serializing, publishing, or versioning one of these types

**Reference file:** [serialization-and-evolution.md](serialization-and-evolution.md) covers System.Text.Json, persisted data, adding cases to a published API, and targeting frameworks older than .NET 11.

**Related skills:**
- [modern-csharp-coding-standards](../csharp-coding-standards/SKILL.md): records, value objects, and general pattern matching. Its [result type guidance](../csharp-coding-standards/composition-and-error-handling.md#result-type-pattern) covers result versus exception, and the record form to use before C# 15
- [api-design](../csharp-api-design/SKILL.md): compatibility rules for published types
- [serialization](../serialization/SKILL.md): choosing a wire format
- [akka-net-best-practices](../akka-best-practices/message-protocol-design.md): actor commands, replies, events, and state

## Requirements

Target `net11.0` with the .NET 11 SDK. C# 15 is the default language version there, so `<LangVersion>preview</LangVersion>` isn't needed.

Make incomplete switches fail the build. They are only warnings by default:

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>$(WarningsAsErrors);CS8509;CS8655;CS8846</WarningsAsErrors>
  <NoWarn>$(NoWarn);CS8524</NoWarn>
</PropertyGroup>
```

| Diagnostic | Meaning | Response |
|---|---|---|
| CS8509 | A case is missing | Add the named case |
| CS8655 | `null` is possible and unhandled | Add a `null` arm, or stop the value being nullable |
| CS8846 | A case is only handled under a `when` guard | Add an unguarded arm for the same case |
| CS8524 | An enum switch doesn't handle unnamed values such as `(Status)42` | Suppress it, as above |

Suppressing CS8524 matters in projects that set `TreatWarningsAsErrors`. Otherwise every enum switch needs a `_` arm, and that arm also hides CS8509 when someone adds an enum member.

## Choosing Between Them

Take the first row that applies:

| Situation | Use |
|---|---|
| The alternatives carry no data | `enum` |
| Other assemblies must add alternatives | Open interface or abstract class. Exhaustiveness isn't available |
| Values travel as `object` or are dispatched by runtime type: actor messages, mediator handlers, event buses | **Closed hierarchy** |
| A case is a type you don't own, a primitive, or a member of more than one set | **Union** |
| Cases share data or behavior, or you want to match a subgroup with one arm | **Closed hierarchy** |
| You own a new JSON contract with several object-shaped cases | **Closed hierarchy** with a discriminator |
| A method returns one of several outcomes, or a type holds one of several states | **Union** |

The main difference is identity. A closed hierarchy is ordinary inheritance: a `CreditCard` **is** a `PaymentMethod`, even when boxed as `object`. A union is a separate struct that **holds** an `OrderPlaced`. The compiler unwraps it only where it can see the union's static type.

### Union: a result whose cases have nothing in common

`Gone` belongs to two unions. Single inheritance couldn't express that without an artificial base class.

```csharp
internal readonly union VolumeReadResult(VolumeCounters, Gone);
internal readonly union ProcessReadResult(ProcessCounters, Gone);

// A case with no data needs only one instance
internal sealed record Gone
{
    public static Gone Instance { get; } = new();
}

VolumeReadResult ReadVolume(string id) =>
    TryRead(id, out var counters) ? counters : Gone.Instance;   // implicit conversion

string text = reader.ReadVolume(id) switch
{
    VolumeCounters v => $"{v.UsedBytes}/{v.TotalBytes}",
    Gone => "removed",
};
```

Compared with returning `VolumeCounters?`, the union names what the missing value means, and the caller can't forget to handle it.

### Closed hierarchy: messages with subgroups

An intermediate `closed` type lets a switch handle a whole subgroup in one arm, or handle its members one by one. The compiler checks both forms.

```csharp
internal closed record DashboardMessage;
internal closed record SamplerReading : DashboardMessage;          // a closed subgroup
internal sealed record CpuReading(double Percent) : SamplerReading;
internal sealed record MemoryReading(ulong Bytes) : SamplerReading;
internal sealed record Draw : DashboardMessage;
internal sealed record WindowHidden : DashboardMessage;
internal sealed record WindowShown : DashboardMessage;

// One exhaustive switch per actor behavior
private void Hidden() => Receive<DashboardMessage>(message => message switch
{
    SamplerReading reading => Record(reading),
    WindowShown => Show(),
    Draw or WindowHidden => Ignore(),     // decided, not forgotten
});
```

A new message now fails the build until every behavior decides what to do with it. With one `Receive<T>` per message type, a forgotten handler only shows up at runtime as an unhandled message.

### Using both together

A union can have a closed hierarchy as a case. Switches can match the base or its leaves, and both are exhaustive:

```csharp
public readonly union PaymentLookup(PaymentMethod, NotFound);

lookup switch { PaymentMethod p => Show(p), NotFound => Missing() };
lookup switch { CreditCard c => ..., BankTransfer b => ..., Cash => ..., NotFound => ... };
```

A union nested in another union isn't flattened this way. Match the inner union first, then switch on it. Matching an inner case directly is error CS8121.

## Declaration Rules

- **Seal the leaves.** `closed` restricts only *direct* subtypes. Another assembly can still derive from an unsealed leaf. Mark each subtype `sealed` or `closed`.
- **Don't write `closed abstract`.** Closed types are already abstract, and the combination is error CS9384.
- **Keep every leaf as accessible as its base.** If a subtype isn't visible where the switch is written, that switch can't be exhaustive without a `_` or base-type arm. A `private` subtype is fine when only its containing type switches over the base, such as an actor's own timer message.
- **Write `readonly union`.** A plain `union` struct isn't marked `readonly`.
- **Use records as cases.** The union stores its content in one `object?` field, so value-type cases are boxed. If profiling shows that matters, see [custom union types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union#custom-union-types).
- **Give each case its own type.** Prefer `union Result(OrderId, RejectionReason)` to `union Result(string, int)`. Types are the only labels that cases have.
- **Name unions for the domain.** `PlaceOrderResult(OrderPlaced, OutOfStock, InvalidOrder)` tells the caller more than `Result<Order, Error>`.

A union can have members, which is a good place for logic that applies to every case:

```csharp
public readonly record struct Meters(double Value);
public readonly record struct Feet(double Value);

public readonly union Length(Meters, Feet)
{
    public double TotalMeters => this switch
    {
        Meters m => m.Value,
        Feet f => f.Value * 0.3048,
    };
}
```

## Keeping Switches Exhaustive

### 1. No catch-all arms

`_`, `var x`, and `default` accept cases that don't exist yet, so they turn the check off permanently.

```csharp
// BAD: adding PaymentPending compiles, and is reported as a decline
result switch
{
    PaymentAccepted a => Ship(a),
    _ => NotifyDeclined(),
};

// GOOD: list ignored cases with `or`
message switch
{
    WindowShown => Show(),
    Draw or WindowHidden => Ignore(),
};
```

The compiler doesn't report a `_` arm added after every case is already handled, so look for these in review. If the code only cares about one case, use `if (result is PaymentAccepted a)` and don't write a switch at all.

A catch-all is still correct for open sets: strings, numbers, `object`, exceptions, and hierarchies that aren't closed.

### 2. Switch expressions, not switch statements

The compiler **never warns** about a missing case in a `switch` statement, even over a union or closed type.

```csharp
// Compiles without a warning. BankTransfer and Cash are silently skipped.
switch (method)
{
    case CreditCard card: Charge(card); break;
}
```

For side effects, have each handler return a value so the dispatch can be an expression. The actor example above returns `bool` from every handler. For asynchronous work, return `Task` from each arm and await the switch.

If it has to be a statement, return from every `case` and include `case null`. A missing case is then error CS0161, "not all code paths return a value". Without `case null`, even a complete statement gets that error.

### 3. Tuples for state machines

Switch over `(state, event)` and the compiler reports the missing pair by name:

```csharp
(state, fact) switch
{
    (Reserving, Reserved r) => Next(new Charging(r)),
    (Charging, Declined d) => Next(new Undoing(d)),
    (_, Cancelled c) => Next(new Undoing(c)),                          // fine: one side is open
    (Reserving, Declined) or (Charging, Reserved) => Unexpected(),     // named, not swallowed
};
```

A wildcard on one side is a decision about one event. `(_, _)` is a catch-all.

### 4. Check that the check works

After introducing one of these types, delete an arm and confirm the build fails. This catches a missing `WarningsAsErrors`, a leftover `_`, and an inaccessible subtype.

## Union Pitfalls

These all come from the union being a wrapper struct. Closed hierarchies have none of them.

### `default` holds no case

`default(TUnion)` has a null `Value`. It matches no case, so an exhaustive switch throws `SwitchExpressionException`. **The compiler usually doesn't warn.** It comes from uninitialized fields, array elements, `GetValueOrDefault`, `FirstOrDefault`, and JSON `null`.

Reject it once, where the value enters your code:

```csharp
if (result is null)     // tests the content, although the union is a struct
    throw new InvalidOperationException("VolumeReadResult holds no case.");
```

If an empty value can legitimately reach a switch, add a `null =>` arm. Never use `_` for this: `null` keeps CS8509 working. Don't test with `result is { }`, which is always true for a struct union.

### Boxing hides the case

```csharp
PaymentResult result = new PaymentAccepted(5m);
object boxed = result;

boxed is PaymentAccepted   // False: the object is a PaymentResult
boxed is PaymentResult     // True

object bare = new PaymentAccepted(5m);
bare is PaymentResult      // False: no conversion happened
```

So `actor.Tell(result)` doesn't reach a `Receive<PaymentAccepted>` handler, and `actor.Tell(new PaymentAccepted(5m))` doesn't reach `Receive<PaymentResult>`. The same applies to mediator and event-bus dispatch, `GetType()`, and test assertions such as `Assert.IsType<T>`. Use a closed hierarchy on these paths, or pass `result.Value` deliberately.

### Type inference picks the case

```csharp
Task<PaymentResult> Wrong() => Task.FromResult(new PaymentAccepted(5m));                  // CS0029
Task<PaymentResult> Right() => Task.FromResult<PaymentResult>(new PaymentAccepted(5m));

Publish(new PaymentAccepted(5m));                  // T is PaymentAccepted: compiles, wrong type
Publish<PaymentResult>(new PaymentAccepted(5m));   // T is the union
```

The second pair is the dangerous one, because it compiles. When designing an API, take the union as a concrete parameter type so that the conversion happens at the call site. `async` methods and target-typed `?:` and `switch` convert without help.

### `ToString` and equality

- `ToString()` and string interpolation return the union's **type name**, not its content. Log `result.Value`, or override `ToString` in the union body.
- `==` isn't defined (CS0019). `Equals` compares the contents, so record cases compare by value, but a union never equals a bare case.

### Generic infrastructure code

Code that handles arbitrary `T`, such as serializers, loggers, and test helpers, can detect any union through `IUnion` in `System.Runtime.CompilerServices`:

```csharp
// Loop, because a union's case can itself be a union
static object? Unwrap(object? value)
{
    while (value is IUnion union)
        value = union.Value;
    return value;
}

static T RequireCase<T>(T value) =>
    value is null or IUnion { Value: null }
        ? throw new InvalidOperationException($"{typeof(T).Name} holds no case.")
        : value;
```

Keep this out of application code, where the static type is known and a `switch` is checked.

## Refactoring Existing Code

| Existing code | Change to |
|---|---|
| `IsSuccess` + nullable `Value` + nullable `Error` | Union of success and failure records |
| `null` meaning "not found", "denied", or "gone" | Union with a named case for each meaning |
| `enum Kind` plus fields valid only for some kinds | Closed hierarchy, or a union of records |
| Marker interface used only for pattern matching | Union, or closed hierarchy if values travel as `object` |
| `abstract record` with a private constructor and nested cases | `closed record`. Remove `abstract` and the private constructor |
| `OneOf<A, B>` and `.Match(...)` | Named union and a `switch` expression |
| `_ => throw new UnreachableException()` over a closed set | Delete the arm |

Change the type first, then delete the catch-all arms. Each new CS8509 is a case that the old code handled by accident, so decide what it should do instead of restoring the `_`.

Don't convert everything. A `T?` with one obvious meaning is fine, and so is an enum with no associated data. Throw exceptions for failures that the caller can't act on.

## Review Checklist

- [ ] CS8509, CS8655, and CS8846 are errors
- [ ] No `_`, `var`, or `default` arm over a union, closed type, or owned enum
- [ ] Dispatch uses switch expressions. Any statement returns from every case and has `case null`
- [ ] Types sent as `object` are closed hierarchies, not unions
- [ ] Closed leaves are `sealed` and as accessible as the base
- [ ] Union values from arrays, lookups, or deserialization are checked for `null` on entry
- [ ] Generic calls name the union type explicitly
- [ ] Logs use `.Value` or an overridden `ToString`
- [ ] JSON round trips are tested for every case, through the base or union type

## Resources

- [Union types (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union)
- [closed modifier (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/closed)
- [Closed hierarchy patterns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#closed-hierarchy-patterns)
- [Union and closed hierarchy compiler errors](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/union-declaration-errors)
- [aktop](https://github.com/Aaronontheweb/aktop): closed actor messages, and unions for reader results
