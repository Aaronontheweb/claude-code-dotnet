# Feature Switches as Trimming Guards

A library that has reflection-based features it cannot make trimming-safe, such as assembly scanning, loading types by name, or runtime code generation, can put them behind one **positive feature switch** that is also a **feature guard**. The switch decides whether the features exist in the published app. The linker removes the guarded code when the switch is `false`, and the analyzer accepts calls to `[RequiresUnreferencedCode]` members inside the guard without call-site suppressions.

## Contents

1. [Why not `IsDynamicCodeSupported` or a plain switch](#why-not-isdynamiccodesupported-or-a-plain-switch)
2. [Declare the switch](#declare-the-switch)
3. [Guard the reflection-based code](#guard-the-reflection-based-code)
4. [Turn the switch off in the package's build targets](#turn-the-switch-off-in-the-packages-build-targets)
5. [Guard shapes the linker removes](#guard-shapes-the-linker-removes)
6. [Design rules](#design-rules)
7. [Older target frameworks](#older-target-frameworks)
8. [Testing the switch](#testing-the-switch)
9. [Verifying that guarded code is removed](#verifying-that-guarded-code-is-removed)

---

## Why not `IsDynamicCodeSupported` or a plain switch

- `RuntimeFeature.IsDynamicCodeSupported` is `true` in a trimmed JIT app. An `IL2026` suppression justified by it runs the reflection unchecked under trimming.
- `[FeatureSwitchDefinition]` alone lets the linker substitute the property's value, but the analyzer still reports `IL2026` at every guarded call.
- `[FeatureGuard]` alone (without `[FeatureSwitchDefinition]`) only covers `RequiresUnreferencedCode`, and only when the linker already treats that feature as unavailable.

Use both attributes (.NET 9+, `System.Diagnostics.CodeAnalysis`).

## Declare the switch

```csharp
internal static class MyLibraryFeatures
{
    internal const string ReflectionEnabledSwitchName = "MyLibrary.IsReflectionEnabled";

    [FeatureSwitchDefinition(ReflectionEnabledSwitchName)]
    [FeatureGuard(typeof(RequiresUnreferencedCodeAttribute))]
#pragma warning disable IL4000 // MyLibrary.targets turns the switch off for trimmed and Native AOT publishing.
    internal static bool IsReflectionEnabled =>
        !AppContext.TryGetSwitch(ReflectionEnabledSwitchName, out var enabled) || enabled;
#pragma warning restore IL4000
}
```

- `[FeatureSwitchDefinition]` binds the property to the runtime switch so the linker can substitute its value. `[FeatureGuard]` names the .NET attribute that marks the guarded code: `typeof(RequiresUnreferencedCodeAttribute)`, `typeof(RequiresDynamicCodeAttribute)`, or `typeof(RequiresAssemblyFilesAttribute)`.
- The analyzer reports `IL4000` because an `AppContext.TryGetSwitch` body cannot prove it returns `false` when the feature is unavailable. dotnet/runtime silences it with `#pragma` on `DefaultValueAttribute.IsSupported` and `TypeDescriptor.IsComObjectDescriptorSupported`. Newtonsoft.Json uses `[UnconditionalSuppressMessage("Trimming", "IL4000", Justification = "...")]` on `JToken.SerializationIsSupported`, which also records the reason in IL. Either is acceptable here because `IL4000` concerns the guard declaration and the build targets own the value.
- Keep the body a plain expression without a caching field, so tests can change the switch with `AppContext.SetSwitch`.
- Default to `true` when unset so JIT apps keep their behavior. With `[FeatureSwitchDefinition]`, the tools treat the feature as off only when the switch is explicitly `false`.

**Guarding dynamic code too.** `[FeatureGuard]` allows multiple instances. Newtonsoft.Json puts both `[FeatureGuard(typeof(RequiresUnreferencedCodeAttribute))]` and `[FeatureGuard(typeof(RequiresDynamicCodeAttribute))]` on one switch. Add the `RequiresDynamicCode` guard only if the switch is `false` whenever dynamic code is unavailable. If users can opt back in under Native AOT, the guard would claim dynamic code exists when it does not. Check `RuntimeFeature.IsDynamicCodeSupported` separately at the call site instead. Do not fold that check into the property body: when the linker substitutes the switch value, the body is not evaluated.

## Guard the reflection-based code

Mark each reflection-based member `[RequiresUnreferencedCode]` (and `[RequiresDynamicCode]` where it emits code), call it only inside the guard, and remove the suppression that used to protect it.

```csharp
public Type? ResolveMessageType(string typeName)
{
    if (registry.TryGet(typeName, out var registered))
    {
        return registered;
    }

    if (MyLibraryFeatures.IsReflectionEnabled)
    {
        return LoadType(typeName);
    }

    throw new InvalidOperationException(
        $"'{typeName}' is not registered. Register it with AddMessageType<T>().");
}

[RequiresUnreferencedCode("Loading a type by name requires its members to be preserved.")]
static Type? LoadType(string typeName) => Type.GetType(typeName, throwOnError: false);
```

For a path that also needs runtime code generation, nest the checks:

```csharp
if (MyLibraryFeatures.IsReflectionEnabled)
{
    if (RuntimeFeature.IsDynamicCodeSupported)
    {
        return CompileWithEmit(expression);
    }
}

return expression.Compile(); // not annotated; falls back to the interpreter under Native AOT
```

## Turn the switch off in the package's build targets

Ship the default in the package's `buildTransitive` targets and let users opt back in with an MSBuild property. `Trim="true"` passes the value to the linker and the Native AOT compiler as well as to the runtime configuration.

```xml
<PropertyGroup Condition="('$(OutputType)' == 'Exe' Or '$(OutputType)' == 'WinExe') And ('$(PublishTrimmed)' == 'true' Or '$(PublishAot)' == 'true')">
  <MyLibraryReflectionEnabled Condition="'$(MyLibraryReflectionEnabled)' == ''">false</MyLibraryReflectionEnabled>
</PropertyGroup>

<ItemGroup Condition="'$(MyLibraryReflectionEnabled)' != ''">
  <RuntimeHostConfigurationOption Include="MyLibrary.IsReflectionEnabled"
                                  Value="$(MyLibraryReflectionEnabled)"
                                  Trim="true" />
</ItemGroup>
```

Condition on executables so the setting does not leak into referenced library projects when `PublishTrimmed` flows as a global property.

## Guard shapes the linker removes

From dotnet/runtime [feature-checks.md](https://github.com/dotnet/runtime/blob/main/docs/design/tools/illink/feature-checks.md):

- Supported: `if (Feature.IsEnabled) { Call(); }`, `if (!Feature.IsEnabled) { throw ...; }` or `return;` followed by the call, and the conditional operator `Feature.IsEnabled ? Call() : fallback`.
- Not supported by ILLink/ILC, although the analyzer accepts them, so they can warn at publish:
  - `&&`/`||` with another condition, such as `if (Feature.IsEnabled && other)`. The short-circuit can compile to a temporary local the linker does not fold. Nest the `if` statements instead.
  - A `[DoesNotReturn]` helper alone: `if (!Feature.IsEnabled) ThrowHelper(); Call();`. Put the call inside the positive branch, or add an explicit `throw`/`return` after the helper.
  - Guards inside `async` methods and iterators, because of the compiler-generated state machine. Move the guarded call into a synchronous helper.

## Design rules

- **Separate availability from policy.** The switch is application-wide and decides what code exists. Per-instance settings, such as "disable dynamic type loading" on one endpoint, can only narrow behavior inside the guard. Never put `[FeatureGuard]` on a property computed from instance state: the tools cannot relate it to a publish-time switch.
- **Make the switch the only condition for availability.** If whether reflection runs is computed from a switch together with other settings, for example a negative "strict mode" switch combined with "scanning disabled", the computed value is not a constant the linker can fold, so the reflection stays in every trimmed app. A negative switch also cannot carry `[FeatureGuard]`, which means "available when `true`". Strict behavior is the positive switch being off.
- **Name it after the capability.** A guard means "available when `true`". System.Text.Json's `JsonSerializer.IsReflectionEnabledByDefault` is the closest precedent; drop `ByDefault` when no setting below the switch can re-enable the features.
- **Fail loudly when the switch is off.** A configuration that needs a removed feature, for example assembly scanning, should throw at startup with the fix: the trimming-safe alternative first, the MSBuild opt-in second.
- **Document what opting back in means.** Setting the MSBuild property to `true` keeps the code and brings back the `IL2026` warnings. It does not make dynamic code available under Native AOT. With `TrimMode=full`, the SDK default, the app's own assemblies are trimmed too, so types reached only through scanning or by name can be removed; the app must preserve them, for example with `<TrimmerRootAssembly Include="..." />` or annotations. Present the opt-in as a migration path.
- **Resolve names from registered, annotated types.** Replace `Type.GetType` on stored names with a registry of types registered through annotated generic APIs, stored in a `readonly record struct` whose `Type` property carries `[DynamicallyAccessedMembers]`. Compare against the registered type's real names rather than names parsed back out of keys, because type names can contain escaped commas. Distinct types from different `AssemblyLoadContext`s can share an assembly-qualified name; treat such a name as ambiguous instead of returning the first registration.
- **Weigh behavior changes against your compatibility promise.** Replacing silent misbehavior under trimming with an actionable failure is easier to justify before the library claims trimming or AOT compatibility. After the claim, making an existing API throw under trimming is a breaking change.

## Older target frameworks

`FeatureGuardAttribute` and `FeatureSwitchDefinitionAttribute` ship in .NET 9. A library that also targets `netstandard2.0`, .NET Framework, or .NET 8 can declare internal copies in the `System.Diagnostics.CodeAnalysis` namespace under `#if !NET9_0_OR_GREATER`, as Newtonsoft.Json and MSBuild do, or take them from a polyfill package, so one source compiles for every target. MSBuild's polyfills note that the trimmer recognizes these attributes by full type name. Verify the guards with trimmed and AOT publishes against the SDK versions your consumers use, rather than assuming analyzer or linker behavior on older targets.

## Testing the switch

- Tests that need the switch off call `AppContext.SetSwitch(name, false)`, restore it in `finally` or teardown, and must not run in parallel with tests that read it.
- `AppContext` cannot unset a switch, so restoring `true` is not the same as "unset". Cover the unset default by reading the property before any test sets it, for example in an assembly-level setup fixture, or in a separate process.

## Verifying that guarded code is removed

A zero-warning publish shows the guards are understood, not that the code is gone. Assert removal directly and non-vacuously.

- **Import the package's targets.** A `ProjectReference` does not import the library's `buildTransitive` targets, so the switch stays unset (`true`). Test with a packed `PackageReference`, or import the targets explicitly in the test app.
- **Publish three ways.**
  - A trimmed publish that roots the library (`TrimmerRootAssembly`) must produce no `IL` warnings; match `warning IL\d{4}:` so the `IL4xxx` range counts. Rooting analyzes every path but keeps the members, so it cannot show removal.
  - An unrooted trimmed publish of a consumer with the default switch (`false`) must not contain the guarded members.
  - An opt-in publish (`true`) must keep them and report `IL2026` at exactly the expected call sites. The consumer must reach each guarded call site, because an enabled switch does not root anything by itself.
- **Check removal in the trimmed managed output.** Load the published assembly with `System.Reflection.Metadata` and assert the guarded type or method names are absent. First assert the same names exist in the untrimmed or packed assembly so a rename cannot make the test pass vacuously. This applies to `PublishTrimmed` output, not to a Native AOT executable.
- **Match the opt-in warnings exactly.** Compare caller and callee names of the `IL2026` warnings against an expected list without parameter lists, and update the list when you add a guarded member.
- **Use a separate project directory per switch value.** Re-publishing with only a different switch value and the same `obj/` can reuse the previous linker output. Changing only `-o` is not enough.
- **Set `DOTNET_CLI_UI_LANGUAGE=en-US`** on spawned `dotnet publish` processes when parsing warning text; the test's culture does not flow to the SDK.
- **Set `TrimmerSingleWarn=false`** so warnings point at members instead of one summary per assembly.
- **Attribute warnings in source packages.** Code from source-only packages (`contentFiles`) compiles into your assembly, and the linker reports it under the package's path. Include those paths when filtering warnings to your assembly.
- **Run the published app** through the paths the guard affects: a configuration that must fail at startup, and a feature that must still work through its trimming-safe implementation. Reproduce such paths with correct semantics rather than with fakes that misbehave.
