# Ref Hooks

Refs are React's escape hatch from rendering: a mutable box whose changes do not trigger a re-render. Use them for DOM nodes, timers, and imperative APIs, not for data the UI must display.

---

## `useRef`

### Signature

```ts
function useRef<T>(initialValue: T): RefObject<T>;
function useRef<T>(initialValue: T | null): RefObject<T | null>;
function useRef<T = undefined>(): RefObject<T | undefined>;

interface RefObject<T> {
  current: T;
}
```

In React 19's types, `current` is mutable. `MutableRefObject` is no longer needed.

### Purpose

Holds a value for the full lifetime of the component without causing renders.

```tsx
export function SearchBox() {
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <form
      role="search"
      onSubmit={(event) => {
        event.preventDefault();
        inputRef.current?.focus();
      }}
    >
      <input ref={inputRef} type="search" aria-label="Search" />
      <button type="submit">Focus</button>
    </form>
  );
}
```

### The two common uses

| Use           | Example                                   | Note                              |
| ------------- | ----------------------------------------- | --------------------------------- |
| DOM node      | `useRef<HTMLButtonElement>(null)`         | React sets `current` after commit |
| Mutable value | `useRef<numbernull>(null)` for a timer id | Changing it does not render       |

```tsx
function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const timerRef = useRef<number | null>(null);

  function start() {
    if (timerRef.current !== null) return;
    timerRef.current = window.setInterval(() => setSeconds((s) => s + 1), 1000);
  }

  function stop() {
    if (timerRef.current === null) return;
    window.clearInterval(timerRef.current);
    timerRef.current = null;
  }

  useEffect(
    () => () => {
      if (timerRef.current !== null) window.clearInterval(timerRef.current);
    },
    [],
  ); // clear on unmount without depending on `stop`

  return (
    <div>
      <output>{seconds}s</output>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

### Lazy initialization

The argument is evaluated on every render but only used on the first. For an expensive value, initialize in an effect or use a lazy state:

```tsx
const analyticsRef = useRef<Analytics | null>(null);

useEffect(() => {
  analyticsRef.current ??= createAnalytics();
}, []);
```

### Rules

- **Never read or write `ref.current` during render**, except to initialize it.
- Do not use a ref to hold something the UI renders; use state.
- Do not use a ref to "fix" a stale closure; use an updater function or `useEffectEvent`.
- A ref created in render belongs to that component instance. In StrictMode, React creates it twice in development and discards one; keep the component pure.

### Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| `ref.current` is `null` | Reading before commit | Read in an event/effect, not render |
| UI does not update | Value stored in a ref | Use state |
| Ref changes every render | New object created in render | `useRef` once |
| Type error on `ref` prop | Wrong element type | Match `HTMLInputElement`, `HTMLDivElement`, etc. |

---

## `useImperativeHandle`

### Signature

```ts
function useImperativeHandle<T, R extends T>(
  ref: Ref<T> | undefined,
  createHandle: () => R,
  dependencies?: DependencyList,
): void;
```

### Purpose

Replaces the DOM node a parent receives through `ref` with a smaller, custom API. It is for focus, playback, scrolling, canvas, and third-party widgets. It is not a general communication channel; props are.

```tsx
export type VideoPlayerHandle = {
  play: () => void;
  pause: () => void;
  seek: (seconds: number) => void;
};

type VideoPlayerProps = {
  src: string;
  ref?: React.Ref<VideoPlayerHandle>;
};

export function VideoPlayer({ src, ref }: VideoPlayerProps) {
  const videoRef = useRef<HTMLVideoElement>(null);

  useImperativeHandle(
    ref,
    () => ({
      play: () => void videoRef.current?.play(),
      pause: () => videoRef.current?.pause(),
      seek: (seconds) => {
        if (videoRef.current) videoRef.current.currentTime = seconds;
      },
    }),
    [],
  );

  return <video ref={videoRef} src={src} controls />;
}
```

Parent:

```tsx
function Lesson() {
  const playerRef = useRef<VideoPlayerHandle>(null);

  return (
    <>
      <VideoPlayer ref={playerRef} src="/lesson.mp4" />
      <button onClick={() => playerRef.current?.pause()}>Pause</button>
    </>
  );
}
```

### Rules

- Keep the handle minimal: only methods the parent genuinely needs.
- Include every reactive value used by `createHandle` in the dependency array.
- Prefer controlled props; expose an imperative handle only when the behaviour is inherently imperative.
- Do not expose internal state setters.

### When not to use it

| Goal | Better tool |
|---|---|
| Parent changes a value | Prop + callback |
| Parent needs the DOM node | `ref` prop directly |
| Parent needs form data | `FormData` / controlled form |
| Sibling communication | Lift state |

## Decision table

| Need | Hook |
|---|---|
| DOM node | `useRef` |
| Timer/listener id | `useRef` |
| Previous value | `useRef` |
| Custom `focus`/`play`/`scroll` API | `useImperativeHandle` |
| Value shown in UI | `useState` |
| Value derived from props/state | Compute during render |

## Testing

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { useRef } from "react";
import { expect, test, vi } from "vitest";
import { VideoPlayer, type VideoPlayerHandle } from "./VideoPlayer";

function Harness() {
  const ref = useRef<VideoPlayerHandle>(null);
  return (
    <>
      <VideoPlayer ref={ref} src="/lesson.mp4" />
      <button type="button" onClick={() => ref.current?.play()}>Play</button>
    </>
  );
}

test("exposes play through the handle", async () => {
  const play = vi.spyOn(HTMLMediaElement.prototype, "play").mockResolvedValue(undefined);
  render(<Harness />);

  await userEvent.click(screen.getByRole("button", { name: /play/i }));
  expect(play).toHaveBeenCalled();
});
```

Prefer asserting user-visible behaviour over the handle itself. Test the handle only when it is the public contract.

## Exercise

Build a `SearchDialog` that opens with a keyboard shortcut. Use a ref to focus the input when it opens, and expose `open()`/`close()` through `useImperativeHandle`. Then replace the imperative API with an `isOpen` prop and explain which version is easier to test.

## Sources

- [react.dev · useRef](https://react.dev/reference/react/useRef)
- [react.dev · useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)
- [react.dev · Referencing Values with Refs](https://react.dev/learn/referencing-values-with-refs)
- [react.dev · Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)
- [react.dev · React 19 · ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop)

Verified 2026-12-09.
