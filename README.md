# PushEngage React Native SDK — codegen failure on New Architecture

Minimal reproduction: **`@pushengage/pushengage-react-native@1.0.0` fails React Native codegen on
the New Architecture.** Codegen runs during `pod install`, and the failure aborts it for the
entire project, so the iOS app cannot be built.

## Reproduce

```bash
git clone https://github.com/SE1FMADE-DEVELOPER/pushengage-rn-codegen-repro
cd pushengage-rn-codegen-repro
npm install
npx expo prebuild --platform ios --clean
```

Requires macOS with Xcode and CocoaPods.

## Error

```
- Installing CocoaPods...
⚠️  Something went wrong running `pod install` in the `ios` directory.
Command `pod install` failed.
└─ Cause: Invalid `Podfile` file: [!] node ./../node_modules/react-native/scripts/generate-codegen-artifacts.js …

[Codegen] Analyzing package.json
[Codegen] Searching for codegen-enabled libraries in the app.
[Codegen] The "codegenConfig" field is not defined in package.json. Assuming there is nothing to generate at the app level.
[Codegen] Searching for codegen-enabled libraries in react-native.config.js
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

Note that the surface error is `Invalid Podfile file` at `use_react_native!`, which does not
mention PushEngage — the cause is in the `[Codegen]` output above it.

### Reproducing the parse error alone

Without CocoaPods, the failing spec can be passed straight to the codegen CLI:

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
    at translateTypeAnnotation (.../@react-native/codegen/lib/parsers/typescript/modules/index.js:315:29)
    at guard (.../@react-native/codegen/lib/parsers/utils.js:30:14)
    at translateFunctionTypeAnnotation (.../@react-native/codegen/lib/parsers/parsers-commons.js:276:25)
    at buildPropertySchema (.../@react-native/codegen/lib/parsers/parsers-commons.js:389:7)
```

The first reported node is at `src/NativePushengageReactNative.ts:395` (`trackEvent`). It is
raised as `parsingErrors[0]`, so it is the first of several rather than the only one.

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

The **only** changes are `@pushengage/pushengage-react-native@1.0.0` added to `dependencies`
(pinned exactly), and this `README.md`. Everything else — including `src/`, `scripts/`,
`.vscode/`, `AGENTS.md`, `CLAUDE.md` and `.claude/` — is exactly as the template generates it, so
the tree can be diffed against a fresh scaffold. `ios/` and `android/` are gitignored because Expo
regenerates them (Continuous Native Generation).

One cosmetic edit: `ios.bundleIdentifier` in `app.json` is set to `com.example.perepro`.
`expo prebuild` generates that value from whichever account is logged in, so it is normalised here
rather than carrying ours. It has no bearing on the failure.

---

Published by [SE1FMADE](https://se1fmade.io) so the failure can be reproduced independently.
Verified 2026-08-03 against `@pushengage/pushengage-react-native@1.0.0`.
