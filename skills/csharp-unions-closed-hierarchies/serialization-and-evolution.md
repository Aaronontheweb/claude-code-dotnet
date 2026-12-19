# Serialization and Evolution

How unions and closed hierarchies behave once they leave the process or the assembly.

## Contents

- [System.Text.Json: Closed Hierarchies](#systemtextjson-closed-hierarchies)
- [System.Text.Json: Unions](#systemtextjson-unions)
- [Persisted Events and Messages](#persisted-events-and-messages)
- [Adding a Case to a Published API](#adding-a-case-to-a-published-api)
- [Targeting Frameworks Older Than .NET 11](#targeting-frameworks-older-than-net-11)

## System.Text.Json: Closed Hierarchies

Prefer this for a JSON contract that you own. A discriminator identifies the case, so cases can have the same properties and change independently.

**`closed` alone adds no discriminator.** Without opting in, serializing through the base type silently loses all the data:

```csharp
public closed record OrderEvent;
public sealed record Created(int Id) : OrderEvent;
public sealed record Deleted(int Id) : OrderEvent;

JsonSerializer.Serialize<OrderEvent>(new Created(42));   // {}    no exception
```

Opt in on the type:

```csharp
[JsonPolymorphic(InferClosedTypePolymorphism = true)]
public closed record OrderEvent;

JsonSerializer.Serialize<OrderEvent>(new Created(42));   // {"$type":"Created","Id":42}
```

Or opt in for a source-generated context:

```csharp
[JsonSourceGenerationOptions(InferClosedTypePolymorphism = true)]
[JsonSerializable(typeof(OrderEvent))]
internal partial class AppJsonContext : JsonSerializerContext;
```

Set it on the attribute when using source generation. The runtime option on `JsonSerializerOptions` can't add metadata that the generator didn't emit.

- **Serialize through the base type.** `Serialize(new Created(42))` infers `Created` and writes no `$type`, so it can't be read back as an `OrderEvent`.
- **Inferred discriminators are type names.** Renaming a type breaks stored and in-flight JSON. For long-lived data, use explicit names. Explicit registrations *replace* inference, so list every case:

```csharp
[JsonDerivedType(typeof(Created), "created")]
[JsonDerivedType(typeof(Deleted), "deleted")]
public closed record OrderEvent;
```

With an explicit list, the compiler doesn't notice a case you forgot to register. Cover it with a round-trip test for each case.

## System.Text.Json: Unions

A union serializes as its content only, with no wrapper or discriminator. That suits an existing contract whose cases have different JSON shapes, such as "a number or a string".

```csharp
public readonly union Limit(int, string);

JsonSerializer.Serialize<Limit>(5);        // 5
JsonSerializer.Serialize<Limit>("25%");    // "25%"
```

By default, the reader picks the case from the JSON token type. Two record cases are both JSON objects, so **writing succeeds and reading throws** a `JsonException`. Source generation warns about this at build time with SYSLIB1227. Reflection-based serialization doesn't.

For object cases with different property names, select the structural classifier:

```csharp
[JsonUnion(TypeClassifier = typeof(JsonUnionTypeStructuralClassifier))]
public readonly union PaymentResult(PaymentAccepted, PaymentDeclined);
```

- It chooses by root property names, so adding or renaming a property can change which case is selected. If you own the contract, use a closed hierarchy.
- It can't tell apart cases with the same properties, and it doesn't support nested unions or polymorphic cases.
- `JsonSerializerOptions.Web` allows numbers to be read from strings, so a JSON string is ambiguous for a union of `int` and `string`. Write a custom classifier for that.
- JSON `null` deserializes to the empty default union when no case is nullable. Check for it after reading.

See [Serialize union types with System.Text.Json](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/union-types) for custom classifiers, and [Unions and closed hierarchies in ASP.NET Core](https://devblogs.microsoft.com/dotnet/unions-and-closed-hierarchies-in-aspnetcore/) for minimal APIs, OpenAPI, and SignalR.

## Persisted Events and Messages

Check that a serializer supports unions before persisting one. A serializer that dispatches on `GetType()` sees the union struct, not its case. One that returns the bare case on read breaks code expecting the union. Test the round trip through the real serializer, not only an in-memory journal.

**The failure can be silent.** Newtonsoft.Json, as configured by default in Akka.NET 1.5, writes the case but reads back an empty union, with no exception. Assert that `Value` isn't null after the round trip.

For journals, queues, and any other long-lived format:

- **Give every case an explicit, stable manifest or discriminator.** Never reuse one.
- **Never remove a case that may already be stored.** Mark it `[Obsolete]`, stop writing it, and keep handling it on read.
- **Deploy readers before writers.** Every node must understand a new case before any node sends it.
- **Treat switching between a union and a closed hierarchy as a migration.** The C# code looks similar, but the top-level type that a serializer records can change.

Exhaustive switches help here: a retired event can't lose its handler without breaking the build.

## Adding a Case to a Published API

Adding a case to a public union or closed hierarchy affects consumers in two ways:

| Consumer | Effect |
|---|---|
| Recompiles against the new version | CS8509 on each exhaustive switch. This is the intended signal, but it breaks builds that treat warnings as errors |
| Runs against the new version without recompiling | `SwitchExpressionException` when the new case arrives |

The second can happen through a transitive dependency upgrade, with no warning to anyone. So for a public type:

- Treat a new case as a breaking change. Ship it in a major version, and name the case in the release notes.
- Publish a union or closed type only when the set is expected to be stable. If it will grow often, use an open hierarchy, which makes consumers write a fallback arm from the start.
- Adding `closed` to an existing public class is also breaking, because external subtypes stop compiling (CS9382).

Inside one solution, where everything compiles together, adding a case is safe and the compiler gives you the to-do list.

## Targeting Frameworks Older Than .NET 11

The default language version for `net10.0` is C# 14, so `union` and `closed` don't compile there. Prefer targeting `net11.0`.

With the .NET 11 SDK, `<LangVersion>15</LangVersion>`, and the types below, the code does compile for `net10.0`. Microsoft doesn't support a language version newer than the target framework's default, and the `net10.0` runtime libraries don't know about either feature.

```csharp
#if !NET11_0_OR_GREATER
namespace System.Runtime.CompilerServices;

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Struct, AllowMultiple = false)]
internal sealed class UnionAttribute : Attribute;

internal interface IUnion { object? Value { get; } }

[AttributeUsage(AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
internal sealed class IsClosedTypeAttribute : Attribute;
#endif
```

Keep them `internal`. Public copies collide with the real types in consumers that target .NET 11.

Without C# 15, the closest pattern is an abstract record with a private constructor:

```csharp
public abstract record PaymentMethod
{
    private PaymentMethod() { }
    public sealed record CreditCard(string Last4) : PaymentMethod;
    public sealed record Cash : PaymentMethod;
}
```

Nobody outside can add a case, but the compiler doesn't use that fact. Every switch still needs `_ => throw new UnreachableException()`, and a new case fails at runtime instead of at build time. Cover those switches with a test for each case, and change the base to `closed` when you move to .NET 11.
