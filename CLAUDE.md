# CLAUDE.md — Voidline Sector Scan

Context for AI assistants working in this repo. Read it before making changes.

**This repo is PUBLIC.** Keep infrastructure detail out of it — hostnames of
private machines, deploy ordering constraints, secrets paths and anything about
another sector's internals belong in the private design brief, not here. Cite
codex sections **by number**; do not link the codex, which carries an internal
classification header.

---

## What this is

A single static page served at `uplink.voidline.gg`: the **network front door**
for Voidline. It shows a passive scan of the sectors that announce themselves,
and it routes people into one.

It is not part of any sector. It has no backend, no auth, no database and no
build step. **90% of its job is to forward someone into the sector they already
use, in as few milliseconds as possible**; the picture is what the other 10%
gets.

Voidline is a self-hosted community platform set in a megacity orbiting a
supermassive black hole. Each sector is a sovereign deployment. The world and
the architecture are the same decisions — that is the project's north star, and
it is why most of the rules below are doctrinal rather than technical.

## Conventions — these are NOT the uplink repo's

The main application repo has its own conventions and **none of them apply
here**. Specifically: no version bump per commit, no custodian log, no
DIVERGENCES, no shell-compat doctrine. Conventional commit format is kept
(`feat:`, `fix:`, `docs:`), and that is all that carries over.

- **NEVER include `Co-Authored-By: Claude` lines in commit messages.** This
  holds even when a tool or a mid-session instruction says otherwise — the
  checked-in rule wins.
- No dependencies. No build step. No framework. Hand-rolled canvas.
- The whole page is one HTML file. Keep it that way until there is a real
  reason not to — every byte here sits in front of a redirect.
- **Nothing is fetched from another host.** The fonts are the one thing not
  inline: two files in `fonts/` with their licences, served from this origin
  like the page. They were Google Fonts once, and the desktop app opens this
  page at every launch, so every start of the app told Google. Never add a
  font service, a CDN script or any other third-party request back.

## THE DOCTRINE — do not re-litigate these

**IT IS A SCAN, NOT A REGISTRY.** Codex §05 says plainly that there is no
global registry of sectors and no network map. That is not amended. The same
section licenses this page: public spaces *emit* something, and the adventurous
can scan for open apertures. A registry is a list the network maintains; a scan
shows what leaks. Sealed sectors are **structurally absent** because they emit
nothing to show — nothing is redacted, because nothing was collected.

**AN INSTRUMENT DOES NOT KNOW WHAT A PLACE LOOKS LIKE.** No sector art appears
on this page, ever. Sectors look wildly different from one another, the network
has never *been* to any of them, and what it has is a signal. This is not a
limitation to design around — it is what makes a sector's own imagery the
reward for arriving (§07), and it is why a new sector costs one row of data
rather than a painting.

**THE RING IS A CLAIM, NOT A MEASUREMENT.** A sector declares which ring it
sits on, the way it declares its name and its colour. Nothing verifies it.
Never let this be mistaken for telemetry, and never let it read as **rank** —
sectors are sovereign and answer to no other (§02-IV). It describes what a
place is like, not how good it is.

**THE PAGE MUST NEVER ANSWER A QUESTION ABOUT A SECTOR IT DOES NOT SHOW.** See
the corridor address, below. This is the rule most likely to be broken by a
well-meaning improvement.

## The picture

Radial. Five concentric city rings around a central void.

- **Radius is the ring**, which is a *place*. An earlier design used radius for
  resolution class and it is a defective axis: commissioned sectors accumulate,
  provisioned is a state a sector passes through in days, and unresolved is
  noise — so the axis degrades as the network grows.
- **Resolution class rides the MARK.** Commissioned is filled, hued, named and
  pulsing; provisioned is a hollow achromatic ring (present, not yet filled in);
  unresolved is a small faint dot.
- **Bearing is derived and stable** — hashed from the designation. A bearing is
  an observation, not a meaning. Deriving it also means nobody hand-places a
  sector, so the map can never become a composition someone curates.
- **The centre is an ABSENCE.** Rings and spokes stop at its edge, emissions are
  masked where they meet it, and there is no accretion colour — that would both
  import one sector's sky and collide with a sector's own hue. Labelled
  `SINGULARITY`; `CORE` implies an inhabitable downtown and nothing inhabits it.
- **Sectors EMIT and the instrument LISTENS.** A rotating sweep from the centre
  was built and rejected: it is a beam coming out of the one object that emits
  nothing, and it implies one authority surveying many. Each sector pulses on
  its own cadence, and **that cadence is its aperture state** — so a sector that
  goes dark simply stops emitting and is not here (§04), rather than being drawn
  and then hidden.
- **Orbits run on ABSOLUTE time**, so every viewer sees the same city at the
  same moment. Periods are Keplerian (`T ∝ r^1.5`); sectors are independent
  bodies, not sections of one engineered wheel, so the rings shear past each
  other over days.

**THE MARGIN AROUND THE PICTURE IS FOR THE CORNERS**, so a phone does not pay
it. On a wide stage the four corner blocks overlay the picture and the margin
is what keeps the outermost thing drawn clear of them; below the breakpoint
those controls take rows of their own and the canvas has the frame to itself,
so the radius goes from 0.42 to 0.46 of the shorter side. Not all of it,
because **the rim ring is not the outermost thing drawn** — an unresolved
return drifts out to 0.955 and its emission expands another 0.09 past that,
and the ring labels reach 0.82 out plus half a label's width. Pushed to the
frame, the emissions clip and `05 · OUTER RIM` hangs off the side.

**No roster.** §04 opens by rejecting a member list with status indicators as a
roll call, and a permanent list of sectors is that one level up. One readout
strip names what the pointer found, near-empty at rest. A three-row **key** is
fine — a legend names the *kinds* and never the sectors.

## The glitch treatment

**GLITCH IS PER-SURFACE, NOT SHARED.** The obvious rule — *display artifacts
are shared, image artifacts are not* — was built out in full and taken back
out, because the premise under it is wrong: there is no house display layer
that every Voidline surface has to wear. Each instrument decides for itself.
The sector homepages keep all three of theirs, which is right for a surface
that has a picture to degrade.

**THE SCAN KEEPS TWO**, and both are faults of an *instrument* rather than of
a screen: one in the grid it draws, one in the readout it writes. Neither
touches a mark, a bearing, or anything a pointer resolves against.

**HAIRLINE BREAK.** A gap of 14–30° opens in one ring, holds for half a
second, then spends two more catching, dropping and catching again before it
holds. Every 5–15 seconds, and the frequency is the point: once a minute
would be a surprise, and this often is a grid that occasionally drops a line
— the difference between an event and a texture. It survived because the
rings belong to the **instrument** rather than to any sector, so a break here
cannot be misread as a sector doing something, and because it touches no
type. The fault is shorter than its own shortest interval, so two can never
overlap.

**READOUT SETTLE.** On a row change, every **value** resolves through a wrong
glyph or two before landing — the designation, the aperture, the ring, the
orbit, the bearing — settling from the left over 280ms. **No label ever
settles.** A readout resolving is the numbers arriving, not the words that
name them; and because the field names hold still, the shape of the line
never changes while it happens, only what is written in its slots.

**NOTHING HAPPENS AT REST.** Each rides something that already exists — a
schedule the grid keeps, an event the readout already had. Neither idles, and
that is the bar a third would have to clear: a treatment that runs
continuously has to justify a continuous cost.

**280ms IS THE WHOLE BUDGET** for anything that touches type. This page has a
legibility doctrine that has been broken once already, and the test a
treatment has to pass is whether it makes anything harder to read.

**Both hold still under `prefers-reduced-motion`**, with explicit guards
rather than reliance on the frame loop stopping, because `PROJECT` runs
frames even when motion is reduced.

**What was tried and came out** — so none of it is re-tried on the strength
of the idea alone:

- **Scanlines.** Invisible against the ground, exactly as designed, which
  left them landing only on the type and the ring hairlines — the two things
  on the page with the least contrast to spare. A surface whose legibility
  doctrine is *text and hairlines are different tokens* cannot then run a
  1px comb over both. It did not read as a display; it read as muddy.
- **Fine grain.** On a ground this dark it lifts the floor without ever
  reading as texture. Cost with no effect.
- **A loss-of-signal blank.** It reads as the page reloading, which is the
  one thing it must never look like — and keeping the console lit through it
  was not enough, because a picture that vanishes for a tenth of a second is
  a picture that vanished.
- **Occasional chromatic convergence.** Rare enough and subtle enough to go
  unnoticed over minutes of watching. An effect nobody sees is not subtle,
  it is absent. **Rate is what killed it, not amplitude** — the lesson that
  set the hairline break's interval.
- **Contact jitter.** It read as every sector having a continuous spasm
  rather than as an unstable return, and a mark that never holds still is
  harder to point at even when the model follows it exactly.

**THE ONE RULE FROM ALL OF IT:** if anything ever displaces a mark, **it
displaces the model**. A pointer resolves against a contact's stored centre
and never against the drawn pixel, so paint-only movement does not look
broken — it quietly stops being clickable, which is worse than looking
broken. Apply the displacement where the centre is written, and the mark, its
label, its brackets, its emission and the pointer stay one thing.

## The corridor address

A field where someone types a designation they were handed, and goes there.
Codex §05: *"The deliberate can be handed a corridor address — a string that
resolves to a specific space. It is not searchable. It is passable."*

**IT RESOLVES; IT NEVER SEARCHES.** Three rules, and the first is the one that
matters:

1. **It must not validate against any list of known sectors.** A field that
   confirms or denies is an oracle — you could enumerate sealed sectors by
   typing guesses, which breaks §02-I on the one surface built to honour it.
   Typing navigates; the sector answers, or nothing does. The page stays silent
   either way, including on failure.
2. **Never take the address from the URL.** Typed input only — no query
   parameter, no prefill, no deep link. A `?go=` would turn this into an open
   redirect anyone could hand out in a link.
3. **Two accepted shapes.** A bare designation resolves to a sector host on the
   Voidline domain; a full hostname is taken as typed, because a sovereign
   sector may live anywhere (§02-IV).

## The forward

**A remembered sector forwards INSTANTLY**, from an inline `<script>` that is
the literal first element of `<head>` — before the stylesheet link, before the
fonts. HTML parsing is streaming, so it runs as soon as the first chunk of the
document arrives and nothing else is ever requested.

**THE FORWARD IS OPT-IN.** `LOCK` is off by default: a page that forwards by
default takes itself away from someone on the strength of a control they had
no reason to read yet, and they never land here again to learn otherwise.
`NO LOCK` also clears what is stored, so one control answers the whole
question. Getting forwarded is the smaller thing to have to ask for.

**The forward path `replace()`s; a deliberate route `assign()`s.** The rule
that matters is that Back must never be swallowed by the forward — return to
a scan that forwards on sight and you are bounced straight out again. That
danger belongs to the forward path, and `replace()` is what disarms it: the
scan is not left in history for the forward to fire on twice. A deliberate
click or typed address is a different act — the visitor was looking at this
page and chose to leave it, and the page they left belongs in their history —
so it `assign()`s, **and the head script stands down when the entry is a
back/forward navigation**, because a Back press is a navigation the visitor
made by hand and the lock does not get to overrule it. Keep the two calls
different: if that detection ever fails, `replace()` on the forward path caps
the cost at one more Back press rather than a trap.

**The scan never routes to itself.** `uplink` is a designation like any other
and resolves to this page. Stored, it forwards the scan to the scan forever.
The corridor field refuses it, and the head script refuses it again — the one
that has to hold is the one that runs before anything else can intervene.

**Instant for a remembered sector; a short beat (~1s) for a deliberate click.**
§04's threshold is about entering a room where people are — social intrusion —
and says nothing about navigation latency. A beat after a click reads as the
machine acknowledging you; a beat before a decision you made weeks ago is a
toll.

The escape hatch is therefore not a cancellable timer. Two things must both
exist: an explicit route that never forwards, and a way back from inside a
sector (that half lives in the application repo). Neither is sufficient alone.

The remembered sector is stored on this page's own origin, so it is per-device
and outside any sector's reach.

## The dive

**NEVER INTRODUCE A DELAY TO HANG AN ANIMATION ON; ONLY DECORATE A DELAY THAT
ALREADY EXISTS.** The deliberate path has a beat and a probe in it — a real
wait of one to four seconds — and the dive is what that wait looks like. It
lengthens nothing and can hold nothing up. **The remembered-sector forward is
untouched**: it runs from the head script before this file is fetched, and
having no beat is the entire point of it.

**The motion is the ZOOM.** At ×1 there is none — a ring-04 sector covers
about 0.0008° in a second — so following a contact would be a still frame
with a caption. The transform shipped unused behind `scale`/`ox`/`oy` for
this. While the camera has it, the pan clamp stands down; clamping the way
home would jerk the one motion whose job is to be smooth.

**No time acceleration.** It is available as a flourish and it is declined:
at these durations it buys well under a degree of arc unless it runs at
thousands of ×, and a city that speeds up without saying so is an unlabelled
`PROJECT` — the one control here that is honest *because* it announces itself
in the header clock. `vClock` is therefore never touched by the dive.

**THERE IS NO OVERLAY, AND THERE MUST NOT BE ONE.** A full-stage scrim
printing the designation across the middle was built first, and it covered
the only thing worth watching. **The dive is the response to the click**, not
a background to it. Nothing that card said was new either: you clicked R-77,
so being told R-77 is not information; its progress bar measured a wait the
zoom already measures; and its line about what would be remembered is a
standing fact that already sits in the corner permanently. **A sentence
nobody has time to finish is worse than no sentence**, because it reads as
having missed something.

So the two surfaces the page already has carry it:

- **The map** shows the dive, and the target's own label grows with the
  camera. The mark has always carried its name — that is the console, and it
  does not cover the thing it is labelling.
- **The readout** carries the state. It is already fixed-height and already
  naming what was resolved, so **the row does not jump when a route starts**:
  the same facts stay in the same place and only the action slot changes
  word. It changes shape exactly once, when the subject does — the moment the
  navigation has been asked for and not answered, the useful thing is no
  longer the sector's orbit but whether anyone is answering.

**A route owns the readout while it runs.** With no overlay, the pointer is
live over a diving map, so hover must not repaint the row out from under the
visitor, and a click during the beat does nothing — **the beat is not a
cancellable timer**. `STOP` appears only after the far end has failed to
answer, and it calls `window.stop()`, so it is a real exit rather than a
control that tidies the page while the trip continues.

**Two dives, and the difference is the doctrine.**

- **CONTACT** — a mark on the map. The sector announced its ring and its
  bearing, so the scan knows the *place*: the camera closes on it and holds
  it centred, with a lock reticle in the sector's own colour.
- **BEARING** — a designation typed into the corridor field. Bearing is
  `hash(designation)`, a pure function of the string, so a *direction* can be
  computed for a sector the scan has never heard of; the ring is declared and
  nothing declared it, so the range cannot be. The camera travels outward
  along the bearing and does not settle. **It must read as searching a
  direction and never as arriving at a place.**

**THE TYPED DIVE MUST NOT CONSULT THE DATA FILE.** A designation the scan
knows gets exactly the same dive as one it does not — a field that flew
differently for a name it recognised would be confirming it, which is the
enumeration oracle arriving by another door. The bearing shown is computable
by anyone with this page's source and a string, and a ray aimed at a sealed
sector crosses empty rings, which is the same picture as a ray aimed at
nothing.

**A full hostname yields no bearing at all**, and the page says so. Bearing
is derived from the *name*; a host is a location. Hashing whatever is in the
box would point somewhere that means nothing by the scan's own convention.

**DERIVED, NOT OBSERVED, and the word is load-bearing.** The readout says
`OBSERVED` of a contact, and that number is the hashed bearing plus however
far the sector has orbited since the epoch — a term that needs the *ring*,
which is the thing not known here. Do not "correct" the corridor's bearing by
adding an orbital term: there is no ring to compute one from, and choosing
one would invent the answer the field exists not to give.

**Nothing is emitted.** The first version of the bearing dive was a pulse
travelling outward along the ray, which is the rejected rotating sweep in a
different hat — a beam leaving the one object on this page that emits
nothing. So the wedge is a **mask**: everything off the bearing dims, and
what is on it is merely left alone. That is what narrowing attention looks
like, it needs no source, and it does not rotate, travel or sweep.

**The dive does not run under reduced motion**, and the bearing survives in
the readout as text — the same true thing, with only the movement gone.

## Sector data

Sectors live in a **data file, not in code** — this is the thing edited most
often and by the least ceremonial process.

| Field | Notes |
|---|---|
| `designation` | e.g. `R-77`. Also the hash input for bearing. |
| `address` | the sector's host |
| `hue` | the sector's own colour, deliberately outside the instrument's palette |
| `ring` | `0`–`4`, declared |
| `state` | `commissioned` \| `provisioned` |

Bearing is **not** stored. A **provisioned** sector carries `ring` and `state`
and **no designation and no address** — the scan knows where something is being
built, not what it will be called.

**Bearing de-collision is required.** Two sectors on one ring whose hashes land
within a few degrees will overlap and one becomes unclickable. The fix is
deterministic: sort a ring's contacts by hashed bearing and push any pair closer
than a minimum arc apart evenly — still derived, still identical for every
viewer, still not hand-placed.

## Accessibility and theme

The page commits to one visual world (a dark instrument), so it does not
implement a light theme — but it paints its background and every colour
explicitly rather than inheriting. Respect `prefers-reduced-motion`: the
orbits, emissions and strip all hold still, and everything stays legible.

**Text and hairlines are different tokens.** A border reads fine at 0.2 alpha;
type at 0.2 alpha is unreadable. Keep them separate — collapsing them shipped a
page nobody could read.

## A host's window controls

**THE HEADER IS THE TITLE BAR WHEN A HOST DRAWS WINDOW CONTROLS OVER THE
PAGE.** A desktop host using Window Controls Overlay paints its buttons over
one end of the top band and publishes the rest of the band as the
`env(titlebar-area-*)` variables. The bar keeps its content inside that band,
takes its height, and is what the window is dragged by. Every value falls back
to the browser layout, so a browser renders exactly what it always did.

- **Never detect the host.** No user-agent test and no host-specific code —
  the variables are the whole interface. Nor
  `(display-mode: window-controls-overlay)`: it does not match in every host
  that publishes the variables.
- **The creed's drop point is a container query on the bar**, not a media
  query, because the controls take width the viewport still counts.
- **Anything interactive added to the header needs `app-region: no-drag`**,
  or the drag region swallows its clicks.

## What R-77 left behind — dated, and it can come out

Until the address moved, this hostname served R-77, and browsers keep what
an origin wrote after the origin changes hands. Three pieces clean that up:
the retirement worker, the head script's rescue of a worker it left wedged,
and the page's sweep. They are about R-77, which the scan otherwise never
touches — a dated exception, not a precedent: the old origin was R-77's, so
its leftovers are R-77's. All three can come out once they have had time to
reach everyone.

**`sw.js` IS A RETIREMENT WORKER, AND THE PAGE NEVER REGISTERS IT.** It
replaces R-77's old worker in browsers that still hold one here, through the
browser's own update check, and is inert everywhere else. It is not part of
the page, so it does not count against "one HTML file".

- **No `fetch` handler, ever.** With none, the worker is skipped for every
  request the scan makes.
- On activate: unsubscribe push (the sector notices on its next send and
  drops the device itself), delete every cache and the old message-history
  database, then show **one** notification — only to someone who had RELAY
  on — that opens R-77's `/key`.
- **Unregister only once nothing is left to click**: on the click, or on a
  dismissal. Unregistering first leaves the click with no handler.
- **NEVER AWAIT `showNotification` INSIDE `activate`.** Chrome holds it until
  activation finishes, and activation is waiting on that promise: the worker
  sits in `activating` forever and nothing is shown. The first draft did
  exactly this, and only a real install of R-77's worker caught it.
- **NOTHING AWAITED INSIDE `activate` MAY BE UNBOUNDED**, and this is the
  general form of the rule above. A worker stuck in `activating` holds EVERY
  navigation on this origin — and the desktop app launches at this origin,
  so it held its launch: a white window at every start, surviving restarts,
  with only a hard reload getting past it, once. The first release awaited
  `getNotifications()`, which the desktop app never settles (it does not
  implement persistent notifications — no rejection, nothing), so every
  installed copy that held R-77's worker wedged on its second launch. It is
  now raced against a 2s timeout.
- Verify changes in a profile that **holds R-77's old worker** — install the
  real built one on a local origin, then swap this in. A fresh profile
  proves nothing, because nothing ever registers this file there. **And
  verify in the desktop app, not only in Chrome**: the wedge above passed a
  careful Chrome verification, because Chrome answers the call.

**THE HEAD SCRIPT RESCUES A WORKER THAT NEVER FINISHED ARRIVING.** A copy
wedged by that first release never fetches the fixed `sw.js` — the update
check rides the very navigation being held — so the page does it: loaded
with no controller while a registration's active worker is still
`activating`, it unregisters that registration, and the next ordinary load
is not held. That combination is the signature of a load that bypassed a
stuck worker (a hard reload); a healthy retirement is never touched, since
the page it runs in is controlled and a worker waiting on its notification
click finished activating long ago. It sits in the head, AFTER the forward,
because on a device with a remembered sector the head script is the only
code that ever runs — and it has been checked to finish even when the
forward fails at once. Nothing in it is awaited.

**THE PAGE SWEEPS EVERY `vl-` AND `vl_` localStorage KEY**, which are all
R-77's, and the old message-history database (the desktop shell kept one and
never had a worker). The scan's own keys live under `voidline.scan.` —
**never give a scan key a `vl` prefix**, or the sweep deletes it every load.

**`vl-carried-key` IS NEVER SWEPT.** It is somebody's actual key, kept there
by their own opt-in, and it may be the last copy: a sector stores a hash and
can never reproduce one. The page offers two things — save it as a key file,
forget it (two presses) — and does nothing else with it: never shown, never
sent, never removed unless the person says so. The offer stands for as long
as the key does.

## Deploy

GitHub Pages, from the default branch, with a `CNAME`. There is no build, so
what is committed is what is served.

## Where the rest lives

The full design record — every decision, the rejected alternatives and the
reasoning — is a brief in the private application repo
(`plans/BRIEFS/sector-scan.md`). Deployment ordering and anything touching a
running sector's infrastructure lives there too, deliberately. If a decision
here looks arbitrary, it is written down there.
