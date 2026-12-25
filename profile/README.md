<img src="https://raw.githubusercontent.com/solid-multiplatform/.github/main/profile/banner.png" alt="Solid Multiplatform. One SolidJS scene for TVs, phones, desktop and the web." width="100%">

Solid Multiplatform is a TypeScript framework for building one app that runs on televisions, phones, desktop and the web. You write the interface once with [SolidJS](https://www.solidjs.com), and the `solid-platform` CLI builds it for each platform.

The interface is not a web page in a wrapper. On native targets there is no HTML: the framework draws the scene itself, or uses Roku's own SceneGraph.

```tsx
import { Button, Screen, Text, createSignal } from '@solid-multiplatform/platform/app';

export default function App() {
  const [count, setCount] = createSignal(0);
  return (
    <Screen>
      <Text size="title">living-room</Text>
      <Button onPress={() => setCount(count() + 1)}>
        {`Pressed ${count()} times`}
      </Button>
    </Screen>
  );
}
```

## Where it runs

| | Targets | How it draws |
| --- | --- | --- |
| **TV** | Roku | Roku SceneGraph, with your JavaScript running on the device in Hermes |
| | Samsung Tizen, LG webOS, Vizio, PlayStation 4 | WebGL, or Canvas 2D on older sets |
| | Android TV, Apple TV | WebGL on a native host |
| **Phone and tablet** | Android, iOS | WebGL on a native host |
| **Desktop** | Linux, Windows, macOS | WebGL on a Rust and Hermes runtime, with no browser and no Node |
| **Web** | Modern browsers | WebGL or Canvas 2D |

Support differs by target. The [feature matrix](https://github.com/solid-multiplatform/platform/blob/main/docs/features.md) says which features are tested on which one, and which are still previews.

## What it is built around

- **Slow TVs come first.** The goal is no missed frames, and nothing scheduled while the screen is still.
- **Every way of using a screen.** Remote, keyboard, mouse and touch, with focus handled by the framework.
- **Room for differences.** When a platform needs its own layout, you add a file beside the shared one instead of forking the app.

## Try it

It is a pre-1.0 beta and is not on npm yet, so start from the repository:

**[solid-multiplatform/platform](https://github.com/solid-multiplatform/platform)** · [Getting started](https://github.com/solid-multiplatform/platform/blob/main/docs/getting-started.md) · [Documentation](https://github.com/solid-multiplatform/platform/tree/main/docs) · [Issues](https://github.com/solid-multiplatform/platform/issues)

Solid Multiplatform is an independent project, licensed under Apache-2.0.
