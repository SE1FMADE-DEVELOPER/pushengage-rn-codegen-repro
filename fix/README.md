# The fix, and how to verify it

Two files, either of which works:

| File | Use |
|---|---|
| `NativePushengageReactNative.patch` | unified diff against the published spec |
| `NativePushengageReactNative.ts` | the complete fixed file, to copy over |

Both change **only TypeScript**. See the main [README](../README.md) for why no native code needs
to change.

## Verify the failure first

```bash
npm install
npx expo prebuild --platform ios --clean
```

Expect `Invalid Podfile file` with
`UnsupportedTypeAnnotationParserError: … 'TSTypeLiteral' is unsupported` in the `[Codegen]` output.

## Apply the fix

Simplest — copy the fixed file over the installed one:

```bash
cp fix/NativePushengageReactNative.ts \
   node_modules/@pushengage/pushengage-react-native/src/NativePushengageReactNative.ts
```

Or apply the patch:

```bash
patch -p0 < fix/NativePushengageReactNative.patch
```

## Verify the fix

```bash
npx expo prebuild --platform ios --clean
```

Expect:

```
- Installing CocoaPods...
✔ Installed CocoaPods
```

And confirm the pods resolved:

```bash
grep -i pushengage ios/Podfile.lock
```

```
- PushEngage (1.0.0):
  - PushEngageExtension (= 1.0.0)
- pushengage-react-native (1.0.0):
  - PushEngage (= 1.0.0)
- PushEngageExtension (1.0.0)
```

## Confirm the generated native code is unchanged

This is the claim that makes the fix safe — the freshly generated Objective-C protocol should be
identical to the one PushEngage ships:

```bash
diff \
  <(grep -E '^- \(void\)' ios/Pods/Headers/Private/pushengage-react-native/RNPushengageReactNativeSpec.h) \
  <(grep -E '^- \(void\)' node_modules/@pushengage/pushengage-react-native/ios/generated/RNPushengageReactNativeSpec/RNPushengageReactNativeSpec.h)
```

No output means identical.

## Note if you regenerate the patch yourself

`trackEvent` cannot be fixed with a find-and-replace — its parameter is a union containing a
nested object literal, so a naive regex leaves dangling syntax and produces a Babel
`SyntaxError: Unexpected token, expected ","`. Edit that member by hand.

## Reverting

```bash
rm -rf node_modules && npm install
```

A plain `npm install` will not restore the file — npm treats the existing tree as satisfying the
lockfile.
