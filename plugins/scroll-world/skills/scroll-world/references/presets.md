# Presets — ready-to-run brand kits & journeys

Starting points you can hand to the interview (SKILL Step 1) instead of building from cold.
Everything here is **editable** — a preset only pre-fills the answers; confirm or change each
one. Pair with `references/integrations.md` for the analytics/GHL/audio wiring.

> **On brand language:** the copy beats below are **placeholders that describe a decision
> journey generically.** Do NOT treat them as canonical framework language — swap the
> eyebrows/titles/body for your own binding terminology from your canonical sources before
> shipping. The preset gets you a running world fast; the words are yours to make exact.

---

## Preset A — The Discernment Coach / TCC ("decision spaces")

A calm, premium walk through the *rooms where decisions get made* — from noise to clarity to
control. Consulting/coaching reads best **photoreal**, not clay-diorama: the world should feel
like real, quiet, high-end spaces you move through, not a toy. (Architecture B's "zoom out to
the map" pull-outs read as a stutter in a grounded walkthrough — use **architecture A, the
continuous forward take**. SKILL Step 4.)

**Brand kit** (proposal — adjust to your live palette):
- Name: `Total Control Consulting` (or `The Discernment Coach`)
- Palette: `ink #14131A, plum #3A2E48, warm-gold #C8A25A, calm-teal #4F7D77, bone #EDE7DC`
- Background (full-bleed, dark = premium): `ink #14131A`
- Accent: `warm-gold #C8A25A`
- Tone: composed, exact, high-trust

**Art direction (style preamble — photoreal, full-bleed):**
```
Ultra-photorealistic architectural photography of a single cohesive calm modern space,
cinematic wide-angle, warm low light, natural materials (oak, stone, brushed brass), a
few restrained furnishings, deep shadows, editorial magazine quality, shallow depth of
field, no people, no text.
```
Full-bleed photoreal → **skip the knockout (Step 3)**, use a dark page background, and the
"dive" glides *through a doorway / along a table* rather than opening a roof. Do **not** pass
an `--image` anchor reference for photoreal (it clones the same room); cohesion comes from the
identical preamble. Expect interior NSFW false-positives on Seedance — budget re-rolls and
keep the `kling3_0` fallback ready (SKILL Gotchas).

**Journey (lean 4-scene to start — validate the gates, then expand to 6):**
| # | Scene subject (what's in frame) | Eyebrow (placeholder) | Title (placeholder) |
|---|---|---|---|
| 1 | a cluttered desk / many open doors, low light — the moment of overwhelm | The problem | Too many open doors. |
| 2 | a still, empty room, one chair, a single shaft of light — the pause | The pause | Before you choose, you stop. |
| 3 | a clean table with one framed plan laid out — the frame/criteria | The frame | See the decision clearly. |
| 4 | a wide calm office at golden hour, one open path forward — control | The payoff | Move with control. |

Scene 4 is the hero + CTA. Give scenes 2 and 4 a higher `scroll` (~1.8) and some `linger`
(~0.4) so the copy lands while the camera settles.

**Drop-in config** (fill the `G-…` and GHL URLs; see integrations.md):
```js
mountScrollWorld(document.getElementById('world'), {
  brand: { name: 'Total Control Consulting', href: '#top' },
  hint: 'scroll to move through',
  diveScroll: 1.5, connScroll: 0.9,
  analytics: { ga4: 'G-XXXXXXX' },        // your GA4 measurement id
  cta: { label: 'Book a call', href: '#book' },   // any #book CTA opens the booking modal
  capture: {                              // → BOOKING MODAL (full-size, whole calendar shows)
    heading: 'Book a discovery call',
    mode: 'embed',                        // GHL calendar/form widget
    embedUrl: 'https://api.leadconnectorhq.com/widget/booking/XXXX',
    // — or inline → inbound webhook:
    // mode:'inline', webhookUrl:'https://services.leadconnectorhq.com/hooks/…',
    // source:'scroll_world_tcc', thankYou:'Got it — we’ll be in touch.',
  },
  // audio: { unmuteLabel:'Play', onLabel:'Mute', entry:'assets/aud/entry.mp3' },  // + per-scene `audio` (bed) & `sfx:[…]` (one-shots)
  sections: [
    { id:'noise',   label:'The problem', still:'assets/noise.webp',  poster:'assets/noise-poster.webp',
      clip:'assets/vid/noise.mp4',  accent:'#C8A25A', scroll:1.4,
      eyebrow:'THE PROBLEM', title:'Too many open doors.', body:'Every option looks urgent. None of them is a decision.' },
    { id:'pause',   label:'The pause',   still:'assets/pause.webp',  poster:'assets/pause-poster.webp',
      clip:'assets/vid/pause.mp4',  accent:'#4F7D77', scroll:1.8, linger:0.4,
      eyebrow:'THE PAUSE', title:'Before you choose, you stop.', body:'Discernment starts the moment you refuse to react.' },
    { id:'frame',   label:'The frame',   still:'assets/frame.webp',  poster:'assets/frame-poster.webp',
      clip:'assets/vid/frame.mp4',  accent:'#C8A25A', scroll:1.5,
      eyebrow:'THE FRAME', title:'See the decision clearly.', body:'One plan, laid out — the criteria that actually matter.' },
    { id:'control', label:'The payoff',  still:'assets/control.webp', poster:'assets/control-poster.webp',
      clip:'assets/vid/control.mp4', accent:'#C8A25A', scroll:1.8, linger:0.35,
      eyebrow:'THE PAYOFF', title:'Move with control.', body:'You leave with the decision made — and the next one easier.',
      cta:{ primary:{ label:'Book a call', href:'#book' } } },
  ],
  connectors: [],   // architecture A: legs chain directly (no connectors)
});
```
Budget: this is a **lean, arch-A** run (4 stills + 4 legs ≈ 8 generations). Ship it, watch G1
(completion) and G2 (call-booked rate) per integrations.md, then spend the showcase budget on
a 6-scene cut only once the 4-scene world proves the gates.

---

## Preset B — Interactive experience / creator launch

For launching an interactive book, course, or app (the "browse-the-experience" hero). Clay
diorama or glossy-toy art direction reads playful and inviting; architecture B (diorama
dives + aerial hops) is on-aesthetic here.

- Palette: lead with the product's own colors; pick the lightest as the scene background.
- Journey = the arc of the experience itself (the chapters/modules as rooms), finale = the
  product + a single CTA into your funnel (GHL form or a checkout/booking link).
- Wire `analytics` + `capture` exactly as Preset A. If the experience has narration, this is
  where **ElevenLabs scroll audio** (integrations.md §3) earns its keep — one short VO line
  per room, fading with the flight.

---

## After you generate

1. `analytics.ga4` set, `capture` pointed at a **real** GHL widget/webhook, `data-sw-seo`
   block mirrors the copy — before deploy, not after.
2. Deploy: `vercel --prod` from the page dir (or drop the engine into a Lovable/Next route —
   integrations.md "Deploy & framework drop-in").
3. Fire one live test lead and confirm it lands as a tagged contact in the right pipeline.
4. Watch the two gates; expand scenes only when they clear.
