# PushEngage React Native SDK — codegen failure on New Architecture

Minimal reproduction: **`@pushengage/pushengage-react-native@1.0.0` cannot be built in any React
Native app using the New Architecture.** Its TurboModule spec uses index-signature object types,
which React Native's codegen cannot represent. Codegen runs during `pod install`, so the failure
is fatal for the **entire project** — not just for PushEngage — and the iOS app becomes
unbuildable.

**A TypeScript-only fix is included and verified.** Replacing 12 type annotations with codegen's
`UnsafeObject` makes `pod install` succeed. The generated Objective-C protocol comes out
**byte-identical** to the one PushEngage already ships, so no native code needs to change.

This repo exists so both the problem and the fix can be verified independently, in three commands.

---

## Reproduce

```bash
git clone https://github.com/SE1FMADE-DEVELOPER/pushengage-rn-codegen-repro
cd pushengage-rn-codegen-repro
npm install
npx expo prebuild --platform ios --clean
```

Requires macOS with Xcode and CocoaPods.

### Expected failure

```
- Installing CocoaPods...
⚠️  Something went wrong running `pod install` in the `ios` directory.
Command `pod install` failed.
└─ Cause: Invalid `Podfile` file: [!] node ./../node_modules/react-native/scripts/generate-codegen-artifacts.js …

[Codegen] Found @pushengage/pushengage-react-native
[Codegen] Found react-native-gesture-handler
[Codegen] Found react-native-reanimated
[Codegen] Found react-native-safe-area-context
[Codegen] Found react-native-screens
[Codegen] Found react-native-worklets
[Codegen] Processing RNPushengageReactNativeSpec
[Codegen] Searching for podspec in the project dependencies.
[Codegen] Supported Apple platforms: ios for RNPushengageReactNativeSpec
[Codegen] UnsupportedTypeAnnotationParserError: Module NativePushengageReactNative: TypeScript type annotation 'TSTypeLiteral' is unsupported in NativeModule specs.
[Codegen] Done.

 #  from ios/Podfile:53
 #  -------------------------------------------
 #
 >    use_react_native!(
 #      :path => config[:reactNativePath],
 #  -------------------------------------------

pod install --repo-update --ansi exited with non-zero code: 1
```

### Note the misleading surface error

The failure is reported as **`Invalid Podfile file` at `use_react_native!`**, with no indication
that PushEngage is involved — the real cause is buried in the `[Codegen]` output above it. This
cost us a lot of time to trace and is worth improving in its own right.

### Reproducing the parse alone (no CocoaPods needed)

```bash
node node_modules/@react-native/codegen/lib/cli/combine/combine-js-to-schema-cli.js \
  /tmp/schema.json \
  node_modules/@pushengage/pushengage-react-native/src/NativePushengageReactNative.ts
```

```
UnsupportedTypeAnnotationParserError: Module NativePushengageReactNative:
TypeScript type annotation 'TSTypeLiteral' is unsupported in NativeModule specs.
    at .../@react-native/codegen/lib/parsers/parsers-primitives.js:354:15
    at Array.map (<anonymous>)
    at emitUnion (.../@react-native/codegen/lib/parsers/parsers-primitives.js:332:43)
    at translateTypeAnnotation (.../@react-native/codegen/lib/parsers/typescript/modules/index.js:383:14)
```

---

## Environment

| | |
|---|---|
| `@pushengage/pushengage-react-native` | **1.0.0** (latest; unchanged since 2026-07-08) |
| Expo SDK | 57.0.9 — stock `default@sdk-57` template |
| React Native | 0.86.2 |
| New Architecture | enabled (the default since RN 0.76) |
| Package manager | npm, clean install, no workspace or monorepo |
| Host | macOS, Xcode, CocoaPods |

## This repo is the unmodified Expo template

Scaffolded with:

```bash
npx create-expo-app@latest --template default@sdk-57
```

The **only** changes are:

1. `@pushengage/pushengage-react-native@1.0.0` added to `dependencies` (pinned exactly)
2. this `README.md`
3. the `fix/` directory

Everything else — including `src/`, `scripts/`, `.vscode/`, `AGENTS.md`, `CLAUDE.md` and
`.claude/` — is exactly as the template generates it. Nothing was tidied, so the tree can be
diffed against a fresh scaffold. `ios/` and `android/` are gitignored because Expo regenerates
them (Continuous Native Generation).

One cosmetic edit: `ios.bundleIdentifier` in `app.json` is set to `com.example.perepro`.
`expo prebuild` generates that value from whichever account is logged in, so it is normalised here
rather than carrying ours. It has no bearing on the failure.

---

## Root cause

React Native's codegen has no representation for index-signature object types
(`{ [key: string]: string }`), nor for inline object literals nested inside unions. Both appear
throughout `src/NativePushengageReactNative.ts`. The first failing node is in `trackEvent`, whose
parameter is a union containing a nested object — but the parser throws `parsingErrors[0]`, so it
is the first of several rather than the only one.

**12 affected members:**

`onValueChanged` · `onFcmConfigError` · `sendTriggerEvent` · `sendGoal` · `addAlert` ·
`getSubscriberDetails` · `getInitialNotification` · `getSubscriberAttributes` ·
`addSubscriberAttributes` · `setSubscriberAttributes` · `identify` · `trackEvent`

## Why the two apparent workarounds do not apply

Both were investigated by reading React Native 0.86's own build scripts. Neither works — noted
here so the issue isn't mistakenly considered already-handled.

### 1. `codegenConfig.includesGeneratedCode: true`

The package **already sets this** and ships `ios/generated/` and `android/generated/`. It does not
help.

In `react-native/scripts/codegen/generate-artifacts-executor/index.js`:

```js
const schemaInfos = generateSchemaInfos(libraries);        // parses EVERY spec
generateNativeCode(
  reactCodegenOutputPath,
  schemaInfos.filter(schemaInfo =>
    mustGenerateNativeCode(projectRoot, schemaInfo),        // skip check runs AFTER
  ),
  …
);
```

`generateSchemaInfos()` parses every codegen-enabled library unconditionally; only then does the
filter decide which ones to emit code for. The parse throws before the flag is ever consulted.
The flag skips *code generation*, not *schema parsing*.

The build log above confirms it empirically — `[Codegen] Processing RNPushengageReactNativeSpec`
appears despite the flag being set.

### 2. Disabling the library in `react-native.config.js`

Setting `platforms: { ios: null, android: null }` does stop the crash, but
`findDisabledLibrariesByPlatform` (`utils.js:466`) keys off exactly the same switch that controls
autolinking:

```js
return Object.keys(dependencies).filter(
  dependency => dependencies[dependency].platforms?.[platform] === null,
);
```

So the build succeeds with the native module **unlinked** and the SDK silently does nothing. That
is a quieter failure, not a workaround.

---

## Verified fix — TypeScript only

Patch in [`fix/`](fix/). Applying it makes `pod install` complete:

```
- Installing CocoaPods...
✔ Installed CocoaPods
```

with all three pods resolving in `Podfile.lock`:

```
- PushEngage (1.0.0)
- PushEngageExtension (1.0.0)
- pushengage-react-native (1.0.0)
```

The change replaces every index-signature object type with codegen's `UnsafeObject`, in one file:

```diff
-import type { EventEmitter } from 'react-native/Libraries/Types/CodegenTypes';
+import type { EventEmitter, UnsafeObject } from 'react-native/Libraries/Types/CodegenTypes';

   readonly onValueChanged: EventEmitter<{
     deepLink: string;
-    data: { [key: string]: string };
+    data: UnsafeObject;
   }>;

-  sendTriggerEvent: (trigger: {
-    [key: string]: string;
-  }) => Promise<string | null>;
+  sendTriggerEvent: (trigger: UnsafeObject) => Promise<string | null>;

-  sendGoal: (goal: {
-    [key: string]: string | number;
-  }) => Promise<string | null>;
+  sendGoal: (goal: UnsafeObject) => Promise<string | null>;

-  addAlert: (alert: {
-    [key: string]: string | number | undefined;
-  }) => Promise<string | null>;
+  addAlert: (alert: UnsafeObject) => Promise<string | null>;

   getSubscriberDetails: (
     values: string[] | null
-  ) => Promise<{ [key: string]: string | number | boolean } | null>;
+  ) => Promise<UnsafeObject | null>;

-  getSubscriberAttributes: () => Promise<{
-    [key: string]: string | number | boolean;
-  } | null>;
+  getSubscriberAttributes: () => Promise<UnsafeObject | null>;

-  addSubscriberAttributes: (attributes: {
-    [key: string]: string;
-  }) => Promise<string | null>;
+  addSubscriberAttributes: (attributes: UnsafeObject) => Promise<string | null>;

-  setSubscriberAttributes: (attributes: {
-    [key: string]: string;
-  }) => Promise<string | null>;
+  setSubscriberAttributes: (attributes: UnsafeObject) => Promise<string | null>;

-  identify: (fields: {
-    [key: string]: string | number | boolean;
-  }) => Promise<void>;
+  identify: (fields: UnsafeObject) => Promise<void>;

-  trackEvent: (event: {
-    [key: string]:
-      | string
-      | { [key: string]: string | number | boolean }
-      | undefined;
-  }) => Promise<void>;
+  trackEvent: (event: UnsafeObject) => Promise<void>;
```

(`getInitialNotification` and `onFcmConfigError` take the same treatment for their `data` field.)

`EventEmitter<{ deepLink: string; data: UnsafeObject }>` parses fine — no named type alias is
required, though one would read better.

### No native code needs to change

We diffed the freshly generated protocol against the one shipped in
`ios/generated/RNPushengageReactNativeSpec/RNPushengageReactNativeSpec.h`. They are **identical**:

```objc
- (void)sendTriggerEvent:(NSDictionary *)trigger
- (void)getSubscriberDetails:(NSArray * _Nullable)values
- (void)addDynamicSegment:(NSArray *)segments
- (void)identify:(NSDictionary *)fields
- (void)trackEvent:(NSDictionary *)event
```

`UnsafeObject` maps to `NSDictionary *` / `NSArray *` — exactly what the existing Objective-C and
Kotlin implementations already expect. So this is a TypeScript-only change with no behavioural or
ABI impact.

### Trade-off

`UnsafeObject` gives up compile-time typing at the bridge. If PushEngage would rather keep the
types, the alternative is named type aliases with explicitly declared fields — codegen supports
object types with declared members; it is only *index signatures* it cannot represent. Either way
the fix is confined to this one file.

### Verify it yourself

See [`fix/README.md`](fix/README.md).

---

## Two asks

### 1. Publish a codegen-compatible spec

The SDK's README badges **React Native >= 0.78** and lists **"New Architecture Ready — supports
React Native's Turbo Modules"** as a feature. On RN 0.78+ the New Architecture is the default, so
as published the SDK cannot be used in any configuration it advertises support for. Version
`0.0.1` (pre-TurboModule) is the only installable alternative and is documented as being for
RN 0.77 and below — so there is currently no working combination.

A clearer codegen error would also help, given the misleading `Invalid Podfile file` surface.

### 2. An official Expo config plugin

The [Expo guide](https://www.pushengage.com/api/mobile-sdk/react-native/expo-guide) offers a
sample local plugin that sets one `Info.plist` key and one Android permission, and states that
native capabilities require manual configuration after `expo prebuild`.

That is not viable for Continuous Native Generation projects — the default for Expo apps — where
`ios/` and `android/` are gitignored and regenerated on every cloud build. Manual native edits are
silently discarded, with no error.

An official config plugin generating the iOS Notification Service Extension target, the App Group,
and the `aps-environment` entitlement (comparable to `onesignal-expo-plugin`) would make the SDK
usable on Expo/EAS without every adopter reimplementing it.

---

## Why we published this

We evaluated PushEngage specifically for its HubSpot integration, which our marketing workflows
require. We were unable to ship it and have removed push notifications from our v1 release. We
would prefer to use PushEngage and will re-evaluate once the spec is codegen-compatible.

Maintained by [SE1FMADE](https://se1fmade.io). Everything above was verified on 2026-08-03 against
`@pushengage/pushengage-react-native@1.0.0`.
