# React effects catalog

Animated React components WEBCraft may use, each for one specific job. Read the entry before using a package. The master prompt (Section 12.9) points here; its rules always win, especially "Specific requests win" (Section 6.0), the guardrails (Section 3), and reduced motion (Phase 10).

Every package below was checked by installing it with `npm install <name> --ignore-scripts` in a scratch folder: all are MIT-licensed, need React 18 or newer, and handle reduced motion in the version checked. Several are early releases, so always read the installed README for current props. Do not install any of them in plain HTML, CSS and JavaScript sites.

| Package | Use it for | Limit |
|---|---|---|
| `thinking-orbs` | A real wait: search, AI answer, chatbot reply | While waiting only |
| `border-beam` | Highlighting the one key element (recommended plan, main sign-up) | One per screen |
| `liquid-gooey` | One group of buttons expanding from a single button | One per screen |
| `voice-glow` | Glow around a real voice input while listening | Real voice features only |
| `voice-ring` | The presence of a voice assistant screen | One per screen |
| `distortion-waves` | Revealing a confirmation after a real success | Once per flow |
| `metal-fx` | A premium metal finish where metal fits the brand | One or two elements |

## Waiting states: thinking-orbs

When a React site has a moment where the visitor waits for the system to think or search (a chatbot reply, an AI answer, a search, a long request), show a **thinking orb** from the `thinking-orbs` package instead of a generic spinner:

```jsx
import { ThinkingOrb } from 'thinking-orbs';

<ThinkingOrb state="searching" size={64} />
```

- Install with `npm install thinking-orbs` (MIT, React 18 or newer; checked at version 0.3.2). States seen in that version include `searching`, `working`, `solving`, `listening`, and `weaving`; check the README of the installed version before use, and do not guess.
- Use it only where it is necessary: a real wait that the visitor should see. Never as decoration, and never on a page with nothing loading.
- Match the state to what is happening (for example `searching` while results load), and remove the orb the moment the content arrives.
- Pair it with text for assistive technology, for example a visually hidden `role="status"` message such as "Searching…", and follow the reduced-motion rules (master prompt Phase 10).
- Size it to its context: about 64 px in a main waiting area, smaller inline. For non-React stacks, do not install it; use a CSS equivalent with the same restraint.

## Highlighting one element: border-beam

To draw the eye to a single important element in a React site (the recommended pricing plan, the main sign-up card, a featured product), wrap it in `BorderBeam` from the `border-beam` package, which runs a moving light around its border:

```jsx
import { BorderBeam } from 'border-beam';

<BorderBeam>
  <YourCard>Content</YourCard>
</BorderBeam>
```

- Install with `npm install border-beam` (MIT, React and React DOM 18 or newer; checked at version 1.4.1). Props in that version include `size`, `colorVariant`, `theme`, `strength`, `duration`, `active`, `borderRadius`, and `brightness`; check the installed README before use.
- **One per screen, at most.** It is a highlight: several beams compete and cheapen the page. Never on every card, never as background decoration.
- Match the brand: choose `colorVariant` and `theme` to fit the design tokens, and do not let it introduce a default purple or rainbow glow (master prompt Section 3.1). Keep `strength` and `brightness` modest, and match `borderRadius` to the card's radius token.
- It is a full moving outline, not a one-edge stripe (Section 3.4 still bans those).
- It respects reduced motion in that version; confirm it, and use `active={false}` when the highlight is not needed. For non-React stacks, do not install it.

## Gooey expanding controls: liquid-gooey

For a small group of controls that expand out of one button (a floating action button that opens share, call, and chat buttons; a compact menu), the `liquid-gooey` package makes them separate and merge like liquid:

```jsx
import { Liquid } from 'liquid-gooey'

<Liquid blur={6} contrast={18} fill="#fff" shadow="0 2px 6px rgba(0,0,0,.08)">
  <Liquid.Item x={open ? -54 : 0} y={open ? -34 : 0} transition="bouncy">
    <button className="round-btn" aria-label="Share">…</button>
  </Liquid.Item>
  <Liquid.Item x={0} y={open ? -64 : 0} transition="bouncy" delay={40}>
    <button className="round-btn" aria-label="Call">…</button>
  </Liquid.Item>
</Liquid>
```

- Install with `npm install liquid-gooey` (MIT, React and React DOM 18 or newer; checked at version 0.2.2). `Liquid` takes `blur`, `contrast`, `fill`, and `shadow`; each `Liquid.Item` takes `x`, `y`, `transition` (`bouncy` and `smooth` seen), and `delay`. Check the installed README before use.
- Use it for one expanding control group where the merge explains that the buttons belong together. Not for page sections, text, or decoration, and not more than one per screen.
- Set `fill` and `shadow` from the design tokens, keep the offsets small, and stagger items with `delay` (about 40 ms).
- Every button needs an accessible name, the toggle needs `aria-expanded`, the group must work by keyboard with Escape to close, and closed items must not be focusable. It handles reduced motion in that version; confirm it. For non-React stacks, do not install it.

## Voice input feedback: voice-glow

When a React site has real voice input (a chatbot or search the visitor can speak to), wrap the input in `VoiceBeam` from the `voice-glow` package so it glows with the visitor's voice while the microphone listens:

```jsx
import { VoiceBeam, useMicrophone } from 'voice-glow';

const mic = useMicrophone();

<VoiceBeam stream={mic.stream}>
  <ChatInput />
</VoiceBeam>

<button onClick={mic.start}>Listen</button>
```

- Install with `npm install voice-glow` (MIT, React and React DOM 18 or newer; checked at version 0.5.0). `useMicrophone()` provides `start`, `stop`, and `stream` (and reports errors); `VoiceBeam` has visual tuning props such as `gather`, `stretch`, and `pixelGlow`. Check the installed README before use.
- Only with a genuine voice feature that does something with what the visitor says. Never as decoration, and never on a site without voice input.
- **Microphone privacy:** request access only when the visitor presses the button (never on page load), show clearly when it is listening, give a visible way to stop that calls `mic.stop`, stop the stream when done or when the page is left, and handle a refused permission with a plain message and a typed alternative. Say in the privacy text what happens to the audio.
- The listen button needs an accessible name and `aria-pressed`, and the glow is not the only sign of listening (add text such as "Listening…"). It handles reduced motion in that version; confirm it. For non-React stacks, do not install it.

## Voice assistant presence: voice-ring

When the voice itself is the interface (a voice assistant or voice chatbot screen, not just an input field), use `VoiceRing` from the `voice-ring` package as the assistant's visible presence. Use `voice-glow` (the voice-glow entry) to decorate an input; use `voice-ring` when there is no input to wrap. Do not use both on the same control.

```jsx
import { VoiceRing, useMicrophone } from 'voice-ring';

const mic = useMicrophone();

<VoiceRing size={240} state="listening" stream={mic.stream} />
<button onClick={mic.start}>Listen</button>

// While the assistant answers, drive it from playback (0 to 1, read every frame):
<VoiceRing size={240} state="speaking" level={() => player.level} />
```

- Install with `npm install voice-ring` (MIT, React and React DOM 18 or newer; checked at version 0.2.0). States: `idle`, `listening`, `speaking` (the assistant's playback), `processing`. It also accepts `level` (a function returning 0 to 1), `emotion` and `direction` from your own models, and a `type` (the light ring, or a `mono` grey-tube style per its documentation). Check the installed README for exact values.
- Keep `state` truthful: `listening` only while the microphone is live, `processing` while waiting for the answer (or use `thinking-orbs`, the thinking-orbs entry, not both), `speaking` only during real playback, `idle` otherwise. Pass `emotion` or `direction` only from a real model, never invented.
- One ring per screen, sized to the layout (about 240 px as the focal point, smaller in a corner). Choose `type` to fit the design tokens; `mono` suits restrained, monochrome designs.
- The microphone privacy and accessibility rules in the voice-glow entry apply in full, plus a text status that mirrors the state ("Listening…", "Thinking…", "Speaking…") for screen readers. It handles reduced motion in that version; confirm it. For non-React stacks, do not install it.

## Confirmation reveals: distortion-waves

For one decisive moment where an action turns one view into another (confirming a transfer, payment, booking, or submission, then revealing the receipt or confirmation), `DistortionWave` from the `distortion-waves` package ripples a wave out of the button that was pressed and reveals the new content:

```jsx
import { useRef, useState } from "react";
import { DistortionWave } from "distortion-waves";

function Transfer() {
  const [sent, setSent] = useState(false);
  const button = useRef(null);
  return (
    <DistortionWave
      revealed={sent}
      source={button}
      revealedContent={<Receipt />}
      overlay={<button ref={button} onClick={() => setSent(true)}>Confirm</button>}
      style={{ width: 620, borderRadius: 28, overflow: "hidden" }}
    >
      <Review />
    </DistortionWave>
  );
}
// Setting revealed back to false collapses the wave into the source.
```

- Install with `npm install distortion-waves` (MIT, React and React DOM 18 or newer; checked at version 0.1.0, an early release). Props in that version: `children` (the view before), `revealedContent` (the view after), `overlay`, `revealed`, `source` (element, ref, or box), `type`, `focus`, `palette`, `waveStyle`, `scale`, `cornerRadius`, `scrub`. It renders with WebGL. Check the installed README before use.
- Only for a real state change that completes a task, once per flow. Never as decoration, on page load, or on ordinary links.
- **Set `revealed` only after the action truly succeeds** (the payment, booking, or message was confirmed by the server); on failure, keep the original view and show the error. The animation must never claim something happened that did not (master prompt Section 5).
- Choose `palette` and `waveStyle` to fit the design tokens (no default purple or rainbow), and match `cornerRadius` to the card's radius token.
- Move keyboard focus to the revealed content's heading and announce it with a `role="status"` message. It handles reduced motion in that version; confirm it, and make sure the page still works if WebGL is unavailable (the revealed content must appear regardless). For non-React stacks, do not install it.

## Premium metal finish: metal-fx

For a single premium touch where a metallic finish fits the brand (the "Upgrade to Pro" button, a premium tier name, a luxury product label), the `metal-fx` package renders live metal surfaces:

```jsx
import { MetalFx, MetalText, MetalBadge } from 'metal-fx';

<MetalFx preset="chromatic" strength={1}>
  <button>Upgrade to Pro</button>
</MetalFx>

<MetalText font="500 24px/1.2 Inter" color="#E2E2E2">Pro</MetalText>
<MetalBadge>New</MetalBadge>
```

- Install with `npm install metal-fx` (MIT, React and React DOM 18 or newer; checked at version 2.0.11). Presets seen in that version: `chromatic`, `gold`, `silver`. It renders with WebGL. Check the installed README before use.
- **Only when metal belongs to the brand** (premium tiers, luxury, hardware, jewellery, automotive), and only on one or two elements per page. Never on body text, navigation, or every button.
- Choose the preset from the palette: `silver` or `gold` for restrained brands, `chromatic` only where its colour shift suits the identity, never as a default purple or rainbow sheen (master prompt Section 3.1). Set `MetalText` `font` to the site's own type tokens.
- `MetalBadge` follows the badge guardrail (master prompt Section 3.2): only for information the visitor needs ("New" on a genuinely new feature), never decorative.
- The wrapped button must stay a real, accessible button; metal text must keep readable contrast and remain real text for screen readers. It handles reduced motion in that version; confirm it, and make sure the elements still look and work without WebGL. For non-React stacks, do not install it.
