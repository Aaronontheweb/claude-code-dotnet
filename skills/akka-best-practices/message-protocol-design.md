# Message Protocol Design

An actor's protocol is its public API: the commands it accepts, the replies it sends, and the events it persists. `IActorRef` is untyped, so the compiler can't check who sends what. C# 15 closed hierarchies and unions let it check the rest: that each actor handles every message, and each caller handles every reply.

This file needs C# 15 and .NET 11. For the language rules, see [csharp-unions-closed-hierarchies](../csharp-unions-closed-hierarchies/SKILL.md). For earlier versions, see [Before C# 15](#before-c-15).

## Contents

- [Which Type Goes Where](#which-type-goes-where)
- [Commands](#commands)
- [Handling: One Switch per Behavior](#handling-one-switch-per-behavior)
- [Replies and Ask](#replies-and-ask)
- [Private Messages: PipeTo and Timers](#private-messages-pipeto-and-timers)
- [State and Decisions](#state-and-decisions)
- [Persistent Events](#persistent-events)
- [Crossing the Network](#crossing-the-network)
- [Before C# 15](#before-c-15)
- [Checklist](#checklist)

## Which Type Goes Where

**Use a closed hierarchy where values travel as `object`. Use a union where the static type is known from end to end.** For an actor, that means closed hierarchies for what it sends, receives, or persists, and unions inside it.

| Part of the protocol | Use |
|---|---|
| Commands and queries | Closed hierarchy, one per actor type |
| Replies | Closed hierarchy, one per request |
| Persisted events | Closed hierarchy, one per actor type |
| Private messages to `Self` | Private closed hierarchy |
| Actor state | Union, or closed hierarchy if states share data |
| Result of a pure decision function | Union |

`Tell` takes an `object`, and Akka.NET dispatches on the runtime type. A sealed record is still a member of its closed base after that. A union is a wrapper struct, so the sender and receiver must agree on whether the wrapper or the case is sent:

| Sent | `Receive<TUnion>` | `Receive<TCase>` |
|---|---|---|
| The union | Handled | **Unhandled** |
| The bare case | **Unhandled** | Handled |

All four combinations compile. `Persist` has the same trap: `Persist(new OrderPlaced(total), ...)` infers the case type, so `Recover<TUnion>` doesn't match that event later.

A union protocol can work if you wrap `IActorRef` in a typed API that always converts to the union, and use a serializer that supports unions. Without both, use closed hierarchies.

## Commands

Put the entity ID on the base. Every command must then have one, and a shard message extractor needs only one case.

```csharp
public readonly record struct OrderId(Guid Value);

public closed record OrderCommand(OrderId OrderId);

public sealed record PlaceOrder(OrderId OrderId, decimal Total)
    : OrderCommand(OrderId), IRequest<PlaceOrderReply>;

public sealed record CancelOrder(OrderId OrderId, string Reason)
    : OrderCommand(OrderId), IRequest<CancelOrderReply>;

public sealed record GetOrderStatus(OrderId OrderId)
    : OrderCommand(OrderId), IRequest<OrderStatusReply>;
```

`IRequest<TReply>` is explained under [Replies and Ask](#replies-and-ask).

- Messages are immutable: sealed records, immutable collections, value objects for IDs.
- Name commands as instructions (`PlaceOrder`) and events as facts (`OrderPlaced`).
- Don't put `Task`, `CancellationToken`, services, or delegates in a message.
- Keep all direct subtypes in the assembly that declares the base. `closed` requires it.

## Handling: One Switch per Behavior

Register one handler for the base type and switch over it. Adding a command then fails the build in every behavior that doesn't handle it.

```csharp
// BAD: forget one, and it becomes an unhandled message at runtime
Receive<PlaceOrder>(Handle);
Receive<CancelOrder>(Handle);

// GOOD: the compiler reports a missing command (CS8509)
Receive<OrderCommand>(command => command switch
{
    PlaceOrder place => Handle(place),
    CancelOrder cancel => Handle(cancel),
    GetOrderStatus => Reply(new OrderStatusReply(Describe(_state))),
});
```

Each handler returns `bool`, which selects the `Receive<T>(Func<T, bool>)` overload. Returning `false` marks the message as **unhandled**, so Akka.NET publishes an `UnhandledMessage`. Use these on purpose:

```csharp
private void WaitingForWindow() => Receive<DashboardMessage>(message => message switch
{
    WindowReady => AttachWindow(),
    SamplerReading reading => Record(reading),
    Draw or WindowHidden => true,      // expected here, and ignored
    FrameApplied => false,             // a bug if it happens: report as unhandled
});
```

- **Never add `_ => false` or `ReceiveAny`** to cover the actor's own protocol. Both accept messages that don't exist yet.
- With `Become`, each behavior gets its own complete switch. A message that a state ignores is listed by name.
- For asynchronous handlers, use `ReceiveAsync<OrderCommand>(command => command switch { ... })` with a `Task` from each arm.
- Akka.NET's own messages, such as `Terminated` and `ReceiveTimeout`, aren't part of the hierarchy. Give them separate `Receive<T>` handlers.

Make CS8509 an error, as shown in [csharp-unions-closed-hierarchies](../csharp-unions-closed-hierarchies/SKILL.md#requirements). Otherwise a forgotten message is only a warning.

## Replies and Ask

Give each request its own closed reply type. The caller has to handle rejection, and can't get a reply that belongs to a different command.

```csharp
public closed record PlaceOrderReply;
public sealed record PlaceOrderAccepted : PlaceOrderReply;
public sealed record PlaceOrderRejected(string Reason) : PlaceOrderReply;
```

`Ask<T>` checks the reply's type at runtime. This is where a union reply fails:

| Call | Actor sends | Result |
|---|---|---|
| `Ask<PlaceOrderReply>` (closed base) | `new PlaceOrderAccepted()` | Works |
| `Ask<TUnion>` | A bare case | `ArgumentException` |
| `Ask<TCase>` | The union | `ArgumentException` |

A small marker interface lets the compiler infer the reply type, so callers can't ask for the wrong one:

```csharp
public interface IRequest<TReply>;

public static class AskExtensions
{
    public static Task<TReply> AskFor<TReply>(
        this IActorRef actor, IRequest<TReply> request, CancellationToken cancellationToken) =>
        actor.Ask<TReply>(request, cancellationToken);
}

return await orders.AskFor(new PlaceOrder(id, total), ct) switch
{
    PlaceOrderAccepted => Results.Accepted(),
    PlaceOrderRejected rejected => Results.Conflict(rejected.Reason),
};
```

This checks the caller only. In the actor, name the reply type so that a wrong reply doesn't compile:

```csharp
private bool Reply<TReply>(TReply reply) where TReply : notnull
{
    Sender.Tell(reply);
    return true;
}

Reply<PlaceOrderReply>(new PlaceOrderRejected("Already placed."));
```

- Reply to expected failures with a rejection. Don't throw: that restarts the actor, and the caller only sees a timeout.
- Reply to every request in every behavior. An ignored request is also a timeout.
- Don't use one shared `CommandResult(bool Success, string? Error)` for every command. It tells the caller nothing about what can happen.

## Private Messages: PipeTo and Timers

Declare messages that an actor sends to itself in a **separate, private** hierarchy. Other code can't send them, and they don't appear in the public protocol.

```csharp
private closed record PaymentResult;
private sealed record Charged(string ChargeId) : PaymentResult;
private sealed record ChargeFailed(string Reason) : PaymentResult;

private void Charge(decimal total) =>
    _gateway.ChargeAsync(total).PipeTo(
        Self,
        success: id => new Charged(id),
        failure: ex => new ChargeFailed(ex.Message));

Receive<PaymentResult>(result => result switch
{
    Charged charged => Complete(charged.ChargeId),
    ChargeFailed failed => Fail(failed.Reason),
});
```

Always map `failure`. Without it, the actor receives `Status.Failure`, which is outside the hierarchy, so no switch reminds you to handle it.

Don't derive a private case from a public base. Code outside the actor could no longer switch over that base exhaustively. It's fine if the base is internal and only the actor switches over it.

## State and Decisions

State never leaves the actor, so a union works well. Each state holds only the data that is valid in it:

```csharp
public sealed record NotPlaced;
public sealed record AwaitingPayment(decimal Total);
public sealed record Paid(string ChargeId);
public sealed record Closed(string Reason);

public readonly union OrderState(NotPlaced, AwaitingPayment, Paid, Closed);
```

Keep the rules in pure functions that return a union. You can test them without an `ActorSystem`:

```csharp
public sealed record Accept(OrderEvent Event);
public sealed record Reject(string Reason);
public readonly union Decision(Accept, Reject);

public static Decision Cancel(OrderState state, CancelOrder command) => state switch
{
    AwaitingPayment or Paid => new Accept(new OrderCancelled(command.Reason)),
    NotPlaced => new Reject("There is no order to cancel."),
    Closed => new Reject("The order is already closed."),
};
```

The actor then only translates decisions into effects:

```csharp
private OrderState _state = new NotPlaced();   // always initialize: default holds no case

private bool Handle(CancelOrder command) => Order.Cancel(_state, command) switch
{
    Accept accepted => Save(accepted.Event, () => Reply<CancelOrderReply>(new OrderWasCancelled())),
    Reject rejected => Reply<CancelOrderReply>(new CancelRejected(rejected.Reason)),
};
```

Use `Become` when states differ mainly in **which messages** they accept. Use a state union when they differ in **what data** they hold, or when the actor is persistent.

If the state is saved in snapshots, it does leave the actor. Follow [Crossing the Network](#crossing-the-network).

## Persistent Events

Use one closed hierarchy per entity, and one function that applies every event:

```csharp
public closed record OrderEvent;
public sealed record OrderPlaced(decimal Total) : OrderEvent;
public sealed record OrderPaid(string ChargeId) : OrderEvent;
public sealed record OrderCancelled(string Reason) : OrderEvent;

public static OrderState Evolve(OrderState state, OrderEvent @event) => @event switch
{
    OrderPlaced placed => new AwaitingPayment(placed.Total),
    OrderPaid paid => new Paid(paid.ChargeId),
    OrderCancelled cancelled => new Closed(cancelled.Reason),
};

// In the persistent actor
Recover<OrderEvent>(e => _state = Order.Evolve(_state, e));

private bool Save(OrderEvent @event, Action? then = null)
{
    Persist(@event, saved =>
    {
        _state = Order.Evolve(_state, saved);
        then?.Invoke();
    });
    return true;
}
```

Persistence and recovery share `Evolve`, so they can't drift apart. A new event that isn't applied fails the build, instead of being skipped during recovery.

Never delete an event type that may be in a journal. Mark it `[Obsolete]` and keep its arm.

## Crossing the Network

**Don't send or persist a C# union with Akka.NET's default JSON serializer.** It loses the data without an error. The JSON contains the case, but the value read back is an empty union (observed on Akka.NET 1.5.76). This also affects union-typed *properties* of messages, events, and snapshots. Closed records round-trip correctly.

The failure doesn't show up in tests that pass messages by reference. Turn serialization on in tests:

```hocon
akka.actor.serialize-messages = on
```

`serialize-messages` doesn't cover what persistent actors store. Test events and snapshots by round-tripping them through the configured serializer, and check that a union's `Value` isn't null afterwards.

For remoting, clustering, or persistence, prefer a serializer with an explicit schema. See [serialization](../serialization/SKILL.md).

`Akka.Serialization.V2`, the source-generated serializer in Akka.NET 1.6 (in beta as of December 2026), supports both features:

- Each case needs `[AkkaSerializable(Manifest = "...")]`. Omitting it on a case of a hierarchy used as a field is a build error.
- Unions work as message fields. To send or persist a union itself, give the union its own manifest too.
- Changing a top-level message between a union and a closed hierarchy changes its manifest, which requires a migration.

See [Source-Generated MessagePack Serialization](https://github.com/akkadotnet/akka.net/blob/dev/docs/articles/serialization/source-generated-serialization.md#unions).

During a rolling deployment, exhaustive switches don't protect you from a newer node. A message type that an old node doesn't know fails in deserialization, before any switch runs. Deploy readers of a new message everywhere before any node sends it.

## Before C# 15

Use an abstract record with a private constructor and nested cases. The set is closed, but the compiler doesn't know that, so a fallback arm is needed:

```csharp
public abstract record OrderCommand
{
    private OrderCommand(OrderId orderId) => OrderId = orderId;
    public OrderId OrderId { get; }

    public sealed record Place(OrderId Id, decimal Total) : OrderCommand(Id);
    public sealed record Cancel(OrderId Id, string Reason) : OrderCommand(Id);
}

Receive<OrderCommand>(command => command switch
{
    OrderCommand.Place place => Handle(place),
    OrderCommand.Cancel cancel => Handle(cancel),
    _ => false,   // reported as unhandled
});
```

Test that every subtype is handled. When you move to C# 15, change the base to `closed` and delete the `_` arms.

## Checklist

- [ ] Each actor has one closed command hierarchy, with the entity ID on the base
- [ ] Each behavior has one exhaustive switch, with ignored messages listed by name
- [ ] No `_` arm or `ReceiveAny` covers the actor's own protocol
- [ ] Each request has its own closed reply type, including rejections
- [ ] `PipeTo` maps both `success` and `failure` to private cases
- [ ] State unions are initialized where they are declared
- [ ] Persistence and recovery use the same `Evolve` function
- [ ] No union is sent, persisted, or snapshotted unless its round trip is tested with the real serializer
- [ ] CS8509, CS8655, and CS8846 are errors
