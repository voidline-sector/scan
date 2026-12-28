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
strip names what the pointer found, and at rest carries the instrument's hint
(or the first sentence, where its corner has no room; below). A key naming the
*kinds* of mark would still be allowed, since it never names a sector, but the
three-row legend was REMOVED on 2026-11-29: the readout names a contact's kind
the moment the pointer finds it, so the legend explained something the
instrument already says, and its corner went to the first sentence.

**No creed in the nameplate (removed 2026-11-29).** The header used to carry
`PASSIVE · SECTORS ANNOUNCE THEMSELVES · RING IS DECLARED, NOT MEASURED, NOT
RANK`. The doctrine it stated is unchanged and is kept by how the page behaves
(nothing is searched, a ring is a field in the data file); the sentence did
nothing for a stranger, was cut off at ordinary laptop widths and hidden below
a 1144px bar. Do not put it back as decoration, and do not fill the bar's
middle with the first sentence: it is one line that disappears on small
windows and the two sentences do not fit it.

## The first sentence

The desktop app opens here at every launch, so for someone who has never
heard of Voidline this page IS the first run, and the instrument is written
entirely in the sector's own vocabulary. So the page carries three plain
lines (settled with the maintainer 2026-11-29):

> Voidline is voice, video and chat for private groups.
> No ads, no feed, no algorithm, and no account: who you are is a key you hold.
> Nothing here is searchable. You usually arrive because someone brought you.

In the desktop app the third line is *Host a room, or paste an invite.*
instead, because there is a way in there that needs nobody. It is drawn by the
same test as the button for it (`CAN_HOST`, see `[ HOST OR JOIN A ROOM ]`
below), so a browser, a phone and an older app never offer what they cannot do.

How to use a link somebody sent is said separately, under the corridor field,
where the link goes (`Sent a link? Paste it here.`).

- **Every word has a reason, and the reasons live with the drafts** ("The
  scan's first-run lines" in the private repo's public-face brief). The short
  version: "private groups" means invite-only, never security (Voidline is
  not end to end encrypted, so nothing near it says secure, encrypted or
  sealed); "usually" stays because an open sector admits a key written at its
  door, so nobody is always brought; "nothing here is searchable" rather than
  "there is no directory", because this page draws the sectors that announce
  themselves; and no promise that data is "not sold", since a friend's sector
  is run by the friend.
- **It is not a tutorial.** §07's no-tutorial rule is about arriving *in a
  sector*, and nobody on the scan is in one. It names no sector, so it is not
  a roster either.
- **It lives in the bottom-left corner, where the legend was, and stays there
  while things are selected.** It was in the readout at rest first (phase 1),
  which put it at the very bottom and hid it the moment anything was
  selected, so you had to know to click empty space to read it again.
- **THE CORNER IS ONLY AS BIG AS THE PICTURE LEAVES IT, AND `fitAbout()`
  MEASURES IT.** On a short wide window ring 05 reaches to within ~200px of
  that corner, and a contact orbiting under a paragraph is the "no clickable
  pixel" bug wearing words. So it tries the block wide and short (up to
  520px), then narrow and tall (wholly left of the rim, at least 240px wide,
  never climbing into the corridor field), against ring 05 plus a label's
  14px at the home view. When neither clears, `.about-tight` moves the lines
  into the readout at rest. Measured 2026-11-29 with the three lines, and
  re-run 2026-11-30 for places (unchanged): the wide attempt at 1920×1080
  (520px), 1440×900 (520) and 1231×1190 (517); the narrow column at 1366×768
  (398), the desktop app's default 1280×800 (343), 1280×680 (388) and
  1100×800 (253); at 1000×1200 the wide attempt at 420px, the only shape the
  arithmetic allows there (the narrow column would be 80px); the readout at
  1000×800 and 901×700. Re-run it when the words, the corner's block or the
  picture's geometry change, after a reload at each size: in a hidden
  browser pane animation frames stop, so a live resize never re-measures.
- **Lines are balanced** (`text-wrap: balance`), so a short line never strands
  its last word; that moves words between lines and never adds one, so the
  measured fit holds.
- **Below the breakpoint the readout carries it**, since there are no corners
  and the readout's fixed height costs the picture nothing. All three lines
  fit at 11px from 701px to 900px; below 700px the readout holds six lines and
  the three need seven, so the middle one (what it does not do to you) goes
  and the first and third stay. Measured from 320px.
- **One string, two places.** `ABOUT_WHAT`, `ABOUT_WHY` and `ABOUT_HOW` fill
  both the corner and the readout, so they cannot drift apart.
- **Sentence case, the only running text on the page that is not in
  capitals,** on purpose: it is not the instrument talking. The corridor's
  invitation line follows the same rule for the same reason.
- **The words are the public drafts', not written here.** Change them there
  first.
- **No link to `voidline.gg` yet.** That page still dresses as one sector and
  explains nothing, so a link would be a dead end with an arrow on it. It
  joins the corner when that page says what Voidline is.

## Select, then tune

A click SELECTS and a second click on the same contact (or TUNE) ROUTES. The
two steps stay: on a touch screen there is no hover, so the first tap has to
mean "which one", and a route's beat is not a cancellable timer, so a
one-click tune would turn every stray click into leaving.

**THE SECOND STEP IS SAID WHERE THE POINTER IS.** People clicked once, saw
almost nothing change, and stopped: hover already drew the ring and filled
the readout, TUNE included, so the click added only four faint breathing
arcs. Since 2026-11-29 a held commissioned contact gets a `[ TUNE ▶ ]` button
beside it on the map (`placeCue()`), in the sector's own colour, 30px right
of the mark (clear of the brackets and the label), flipped to the left near
the canvas edge, hidden during a route and for anything that cannot be tuned.
It is a real button, so a keyboard and a screen reader reach it. The
readout's TUNE answers the click too: quiet (`.pre`) on hover, lit with one
ring of light (`.armed`) when the selection lands, without re-rendering the
row (the settle would replay over facts already read).

**THE HEAD CORNERS SIT ABOVE THE CANVAS (`z-index: 1`), AND WITHOUT IT
NOTHING IN THEM CAN BE PRESSED.** The cue made the canvas's wrapper
positioned, and positioned boxes paint in source order; the corridor field
and the corner beside it come first in the source (they come first in
reading order), so on a wide stage the canvas lay over both and took every
click, from 2026-11-29 until the fix the next day. Only the keyboard reached
the field, and the certification notes tell a reviewer to type into it. The
foot's corners come after the canvas and were never covered. Anything new
placed over the stage in the head needs the same.

## Places you have been

The sectors this device has tuned to from here are drawn ON THE MAP, as
contacts, not listed beside it (settled with the maintainer 2026-11-29: the
launch plan is pocket rooms for the public and maybe never public sectors,
so a scan of announced sectors alone may stay nearly empty for a long time,
and a list beside the map pulls the eye off the page's whole point). They
are bookmarks one device keeps and never syncs, which is what separates
them from the registry the codex rules out: nothing was collected, only
remembered by the device that went there.

- **Stored: a list of HOSTS, nothing else** (`voidline.scan.places`, at most
  24, first-visit order). Never a link (an invitation is a capability), never
  a label, never a time. Everything drawn is derived from the host.
- **Kept only by the scan, only when the door ANSWERED** the tune's probe
  (`verdict === "ok"`). A timeout still routes and keeps nothing; a failure
  keeps nothing and says so (`NOTHING WAS KEPT`, or `STILL KEPT ON THIS
  DEVICE` for a place it already had). The scan cannot see an admission,
  only that something answered at that origin. A sector can never write to
  this list. The new mark is drawn when the route ends or the page comes
  back, never mid-dive on a page that is leaving.
- **The name follows the application's rule**: `r79.voidline.gg` is R-79,
  `haven.voidline.gg` is HAVEN, any other host is itself (cut to 18
  characters on the map; the readout prints it whole). Where the host also
  announces itself, the corner names it by its declared designation.
- **The ring AND the bearing are hashed from that name**, so places spread
  over all five rings and orbit at their rings' own speeds. One "yours" ring
  was refused: a crowded ring beside four empty ones is the emptiness
  problem in miniature. **The readout says `DERIVED`** for the ring and the
  bearing, where an announced sector says `DECLARED` and `OBSERVED`: the scan
  never claims a sector said something it did not. A place's kind reads
  `VISITED` and its aperture `NOT ANNOUNCED`.
- **Seated around the declared, never the other way.** Declared contacts sit
  where every viewer sees them; a place takes the nearest free bearing on its
  ring (`MIN_ARC` from everything already there, searching a degree at a time
  both ways), in first-visit order, so a new place never moves an older one.
  On a small ring two places 16° apart can still overlap LABELS on a phone;
  the readout names whatever the pointer found.
- **Its own colour, from its host**, out of `PLACE_HUES` (eight, chosen to
  avoid the instrument's cyan and the error red). Two hosts can share a slot,
  which is the arithmetic of a small palette; a colour that depended on the
  device's other places would stop being "derived from its host".
- **"Yours" is a SHAPE, never a colour**: a diamond around the mark, in the
  place's own colour. One shared "yours" colour would make every place look
  like the same one, and structure cannot be mistaken for a colour somebody
  picked.
- **A place that also announces itself is ONE contact**: its declared mark,
  pulse and ring, plus the diamond, and `COMMISSIONED · VISITED`.
- **NO PULSE, AND NOTHING ASKS IT** (settled with the maintainer). A pulse is
  an aperture, and finding one out would mean contacting every place on
  every load. A place holds still at a steady brightness; the only contact
  is the probe a TUNE already makes. Opening the scan contacts no sector.
  (Friends are asked about, by the desktop app: below.)
- **The typed dive does not consult the places either.** A designation that
  matches a place you have been flies the same bearing dive as any other
  (the data-file rule, for the same reason).
- **On a shared screen the map shows where this device has been, sealed
  sectors included**, so forgetting is part of the feature: a kept place's
  readout ends with `[ OPEN AT LAUNCH ]` and `[ FORGET ]` (one press each,
  disabled but still drawn through a route's beat so the row does not move),
  and the top-right corner says what is kept, with `[ FORGET ALL ]` (one
  press, the launch included, unless friends go with it: then the app asks). The corner is ABSENT until something is kept,
  so a stranger's first run has one corner fewer, and once shown it stays for
  the visit, so a FORGET ALL does not re-lay the stage under the press.
- **The corner is held to about 250 by 80px** on a wide stage, because it
  overlays the picture: at 901×700 ring 05 plus a label comes within ~250px
  of its inner edge. A name in its note is cut at 10 characters for that.
  Measured 2026-11-30 at the ten sizes below with five places and a long host
  at launch (the worst case): it clears ring 05 plus a label by 15px at
  901×700 and by more everywhere else; a typical name clears by 27px there.
  With the room's door above it, measured again 2026-12-27 at twelve sizes: 10px
  at 901×700 in the worst case, 18px at 901×900, over 40 from 1000px up.
- **Another tab's changes arrive** through the `storage` event, and a page
  restored from the back/forward cache re-reads the list.

## Friends who have let you in

The people whose own rooms this person has been let into are drawn in the
orbit with the sectors, and a friend with a LIVE room pulses (settled with the
maintainer 2026-12-27, built 2026-12-28). Public sectors may stay rare, and a
map that is empty for somebody who has friends is a map of the wrong thing.
**This replaced a rule that said the scan never lists such rooms or the people
who host them**: the maintainer said yes to the names, on the terms below.

- **Only the desktop app knows them**, and it tells this page a name, what
  answered, and a word for each friend (`ref`) that means something to that app
  alone and only until it closes (`getPocketFriends`). No id, address or code,
  so nothing here could be used to come in from anywhere else. **Each method is
  its own test** (`CAN_ASK`, `CAN_VISIT`, `CAN_DROP`), never a version: a
  browser and an app without them are asked nothing, and an app that can only
  list its friends gets the older behaviour named in each rule below.
- **THE NAMES STAY ON THE SCREEN.** Never write one to storage, a log or an
  address. The app keeps the list and is asked again on every visit.
- **A SQUARE, because everything round here is a sector or a signal.** Hollow
  while no LIVE room answered, filled and pulsing when one did. A friend's
  room is in no sector, so it must never be drawn as one: no dot, no diamond.
- **HOLLOW WITH A POINT IN THE MIDDLE, and no pulse, is a room that opens with
  your code**: no LIVE room answered, but one of theirs still takes the code
  this person came in with tonight (`ROOM OPENS WITH YOUR CODE`). **Never call
  it DARK.** A host who took them off the list with the room LIVE looks exactly
  the same, and the word would tell them something nobody said.
- **NO ANSWER IS ONE ANSWER.** Away, DARK and "took you off their list" look
  the same from here, so the row says `LIVE ROOM NONE ANSWERED`. Never write
  "offline", and never let a sentence guess which it was.
- **Ring, bearing and colour come from the name**, salted so that a friend
  called HAVEN is not drawn where the corridor would point for a sector called
  HAVEN, and the row says `DERIVED`. Two friends may share a name: two marks
  side by side, and which is which cannot be known here. They are seated after
  the places, so a friend never moves one, in an order of their names' own,
  because the app lists whoever was met last first.
- **TUNE GOES TO THAT FRIEND'S DOOR** (`openPocketFriend`, `beginVisit()`):
  the app finds the room and shows its threshold in this window, and going in
  is pressed there. The contact dive runs while the app looks and its page
  loads. **No beat is added** (the dive's own rule: decorate a wait, never make
  one; on one computer it is a fifth of a second), and there is **no STOP**,
  because this page asked the browser for nothing it could call off and the app
  gives up by itself in seconds. A failure is about the attempt, never about
  the friend: `NO ROOM ANSWERED`, `WHY IS NOT KNOWN FROM HERE`. An app without
  the method opens its page for rooms instead, at once and with no dive.
- A friend with nothing to visit has `[ NO LIVE ROOM ]` in the action slot,
  disabled, as a provisioned mark has.
- **A FRIEND IS A PLACE YOU HAVE BEEN, AND CAN BE FORGOTTEN AS ONE** (settled
  with the maintainer 2026-12-27). Friends are counted in the corner's
  `N PLACES`, have `[ FORGET ]` in their readout, and go with `[ FORGET ALL ]`.
  **The app asks first, in a box of its own**, and only the app takes anybody
  off the list: a forgotten sector comes back with a TUNE, and a forgotten
  friend has to send a new code. FORGET ALL is all or nothing, so a no leaves
  the sectors too (`NOTHING WAS FORGOTTEN`). An app without the method keeps
  them: no FORGET, not counted, and the corner answers a FORGET ALL with
  `FRIENDS ARE KEPT BY THE APP`.
- **No OPEN AT LAUNCH on a friend.** The launch is a sector's address, and a
  friend's room has none.
- **ASKING IS NOT FREE.** It is the one thing here that contacts anybody before
  a press: the app looks for each friend's computer. So it is asked on opening
  and 15 seconds after each answer, never while the page is hidden or a route
  is running. Once per visit was refused, because a room that has ended would
  go on pulsing.
- **Only the first look is said**, as `FINDING FRIENDS` in the header's own
  word, once it has taken 300ms (a friend with no LIVE room takes about two
  seconds to be sure of). Nothing longer fits: `LOOKING FOR FRIENDS` wrapped
  the header at the app's smallest window, 800×600, and moved the picture.
- **At most 24, rooms that can be visited first**, so the cap never hides one.
- **Walk it with a stand-in**: a page served from this machine is not given the
  methods, so define `window.electronAPI` before the page's scripts run. For the
  real app, answer this page's own address with the working copy over the
  browser's debugging protocol, so nothing is published to try it.
  Measured 2026-12-28 at ten sizes from 800×600 to 1920×1080, with a 48-letter
  name, with FORGET in the row and without: the facts fit the readout's height
  at every one (by one pixel at 800×600, which is why a row with FORGET does not
  also say `KEPT BY THE APP`), a long name is cut at 30vw, and the corner clears
  ring 05 as before (11px at 901×700).

## Open at launch

**LOCK IS RETIRED (2026-11-30); A PLACE CAN BE OPENED AT LAUNCH.** LOCK was a
mode set BEFORE the act it applied to (lock, then tune, then the next visit
forwards), which nobody could predict. With places on the map it is a mark on
one of them, set while looking at it: `[ OPEN AT LAUNCH ]` in a kept place's
readout (lit when on; pressed on another place it moves; pressed again it
comes off), the same control beside the held mark (below), the brackets and `AT LAUNCH` on the map, and the corner's
`OPENS R-77 AT LAUNCH` with `[ CLEAR ]`. It is the same stored key the head
script has always read (`voidline.scan.sector`), so the forward itself did
not change. On the first load after the change a stored sector carries over
as the launch and becomes a place; LOCK armed with nothing chosen yet is
dropped; `voidline.scan.lock` and `voidline.scan.label` are deleted.

**A tune never sets it.** Routing alone must not conscript the device: a tune
keeps the place (you went there, and the map shows it), never the launch. An
invitation pasted in the desktop app therefore no longer opens that sector
from the next launch by itself; the next launch shows the scan with the place
on it, one press away.

**IT HANGS UNDER THE MARK'S OWN `[ TUNE ▶ ]` (2026-12-27).** In the readout it
was at the far end of the page from the sector it is about, and the
maintainer's friends used the scan for months without learning that it could
remember theirs. Its check is the map's launch mark, small: brackets, with the
diamond in them once it is on. Both copies and the corner go through
`setLaunch()`, so they cannot disagree.

**There it is offered before the first visit too**, which the readout's is not.
Most people meet the scan once, on the way to their sector, and an offer that
waits for a second visit is one they never see. This is not LOCK again: LOCK was
a mode with no object, and this is a mark on the sector being looked at.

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
3. **Three accepted shapes.** A bare designation resolves to a sector host on
   the Voidline domain; a full hostname is taken as typed, because a sovereign
   sector may live anywhere (§02-IV); and a full `https://` link goes exactly
   where it says, path and fragment and all.

**THE LINK IS FOR THE INVITATION.** Someone brought in by somebody already
inside is handed a link (`https://<sector>/enter#invite=…`), and the sector's
door reads the fragment on arrival. In a browser it simply opens; the desktop
app has no address bar, so before this shape an invitation could not be used
in the app at all. It is allowed because the three rules above still hold: it
is typed or pasted, never taken from the URL; it is checked against nothing;
and a link to this page under any path is refused like `uplink`. The rules
that keep it narrow:

- **Taken exactly as given.** It is parsed BEFORE anything is lowercased (an
  invitation's token is case-sensitive, and the other two shapes lowercase
  everything), and what is navigated to is the very URL the browser parsed,
  so the string checked is the string followed. `assign()`, like every
  deliberate route.
- **`https:` only, on the default port, to a name** (never an address
  literal, never credentials). Anything that opens with a scheme is a link
  or nothing, so `javascript:`, `data:` and the rest are refused there. The
  one exception is development: while the page is itself served from
  `localhost`/`127.0.0.1`, a link to a sector on this machine may be `http`,
  on any port.
- **NEVER STORED.** A link with uses left on it is a capability handed to one
  person. A place keeps the host it pointed at and nothing else; the link lives
  in the route's memory for the length of the trip, and the field is emptied
  once the navigation is asked for, because this document can come back out
  of the back/forward cache with the field as it was. A link that does not
  answer stays in the field, so a typo can be fixed.
- **The readout names the host, never the path or the fragment.** The probe
  asks the host's front door, never the link.
- **The self-check compares `host`, port included**: on the deployed page
  that is the hostname; in development it lets a sector on another port of
  this machine be somewhere else.

The placeholder names two shapes (`DESIGNATION OR LINK`) because all three
clipped mid-word at the corner's width; a host still works when typed.

**The note under the field says where an invitation goes**: `Sent a link?
Paste it here.` in the plain voice (sentence case, 11px), then the
instrument's `NOT SEARCHABLE · THE SECTOR ANSWERS OR NOTHING DOES` at `.1em`
so the clause fits the field's 330px on one line. `TYPED ONLY` was dropped
from it (2026-11-29): beside "paste it here" it reads as a contradiction to a
stranger, and the rule it named (an address never comes from the URL) is the
page's to keep, not the visitor's to know. Below 620px the note still hides
at rest, since a phone opens a link where it was sent.

## The door to a room with no sector

The desktop app can host a room on somebody's own computer, and come into one a
friend hosts. Such a room is in no sector and announces nothing; what the map
draws is the friend ("Friends who have let you in", above).
`[ HOST OR JOIN A ROOM ]`, at the head of the top-right corner,
opens the app's own page for it. (It began under the corridor field, on the day
it was built, where it read as part of the field's own note.)

- **Drawn only when `window.electronAPI.openPocketPage` exists.** That is the
  whole test: a browser, an older app and one without such rooms offer
  nothing, and see nothing. Never test a version, and never draw it disabled.
- **It takes and tells nothing.** A room's code is pasted on the app's page,
  never here: this page is on the public web, and a code is a way into
  somebody's home. Pasted into the corridor field it is refused before
  anything is looked up (it is longer than a name can be), and where the
  button is drawn the note says where it goes.
- **It leads its corner** because it is always there where the app has it, and
  what this device keeps comes and goes under it. That block then starts 45px
  lower, so with the door above it (`.has-room`) its widest line goes up and
  the narrow `[ FORGET ALL ]` goes last, or the note runs under ring 05 at
  901px. Without the door nothing about the corner changed.
- It works after a route has failed, like everything else in the corners. Only
  a route still running ignores it.

## The forward

**A remembered sector forwards INSTANTLY**, from an inline `<script>` that is
the literal first element of `<head>` — before the stylesheet link, before the
fonts. HTML parsing is streaming, so it runs as soon as the first chunk of the
document arrives and nothing else is ever requested.

**THE FORWARD IS OPT-IN.** Nothing opens at launch by default: a page that
forwards by default takes itself away from someone on the strength of a
control they had no reason to read yet, and they never land here again to
learn otherwise. Getting forwarded is the smaller thing to have to ask for,
and since 2026-11-30 it is asked for on the place itself (`[ OPEN AT
LAUNCH ]`, "Open at launch" above), never as a mode set before a tune.

**The forward path `replace()`s; a deliberate route `assign()`s.** The rule
that matters is that Back must never be swallowed by the forward — return to
a scan that forwards on sight and you are bounced straight out again. That
danger belongs to the forward path, and `replace()` is what disarms it: the
scan is not left in history for the forward to fire on twice. A deliberate
click or typed address is a different act — the visitor was looking at this
page and chose to leave it, and the page they left belongs in their history —
so it `assign()`s, **and the head script stands down when the entry is a
back/forward navigation**, because a Back press is a navigation the visitor
made by hand and the launch choice does not get to overrule it. Keep the two calls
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

**WHAT IS STORED IS AN ORIGIN, NEVER A LINK.** `voidline.scan.sector` (the
place opened at launch) holds a bare hostname, and the head script
re-validates it as one and forwards to its front door; `voidline.scan.places`
holds hosts the same way. Its one other branch is development: on a page served from a
loopback name, a stored `localhost:<port>` (or `127.0.0.1:<port>`) forwards
over plain `http`. That branch cannot fire on the deployed page, whose
hostname is not a loopback name, and nothing on the deployed page can store
such a value, because the corridor field refuses `http` there.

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

**A full hostname yields no bearing at all**, nor does a link, and the page
says so. Bearing is derived from the *name*; a host is a location. Hashing
whatever is in the box would point somewhere that means nothing by the
scan's own convention.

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

## Over a room

The desktop app can lay this page over a call somebody is in, as a page of the
room's own. Looking around ends nothing; choosing somewhere ends the call, so a
choice is pressed twice, and the app moves its window only once the other side
has answered. **Everything here is behind `IN_ROOM`**, and out of a room the
page is what it was, but for its scrollbar.

- **The test is a method** (`window.electronAPI.leaveRoomFor`), which the app
  offers to this one view and to no other page. It is asked in the head script,
  so the page is never painted with the wrong layout. No address, no version,
  and nothing said about which room: the warning says THIS ROOM.
- **ARMING IS `chosen()`, AND EVERY WAY OUT GOES THROUGH IT**: a mark, the
  readout's `[ TUNE ]`, `[ RETRY ]`, the corridor field and
  `[ HOST OR JOIN A ROOM ]` (not drawn for somebody hosting, whose own room is
  behind that door). `LEAVES THIS ROOM`, or `ENDS THIS ROOM` for a host, in
  red; the four seconds are stated and never counted down. A held Enter is one
  press, because a browser repeats it as a click.
- **NOTHING LOADS HERE.** `leaveRoomFor` asks the app to move the window, and
  it may answer `kept`: a host with people inside is asked, and said no. The
  place is written before asking and put back if nobody left.
- **A TIMEOUT IS A NO.** Alone, a probe that times out goes ahead, because the
  sector may only be slow. Here there is a call to lose, so it fails, and the
  row says `YOU ARE STILL IN YOUR ROOM` first.
- **THE KEYS GO BACK.** While this page has the keyboard the room's own keys
  would do nothing, so a letter it has no use for is passed on
  (`passKeyToRoom`), and never one typed in the field. The app is told while
  somebody is writing (`setTypingOverRoom`), so a talk key that is also a
  letter does not open their microphone. A press on the map is not writing.
  Escape clears what there is to clear, then closes the page. If this
  page ever gets a letter key of its own, leave it out there, or the room hears
  it too.
- **The layout** (`html.in-room`): no header, no 660px floor, no first
  sentence, which is for somebody who has never heard of Voidline. The clock and
  `FINDING FRIENDS` take the sentence's corner, or the looking is said nowhere.
  Up to 900px wide the corners go too, because there they take rows from the
  picture (at 798 by 588 the map is 394px without them and 275 with).
- **Being put aside is `document.hidden`**, and a menu of the room's does it for
  a second. Coming back within 15 seconds of the last answer waits out the rest,
  so opening menus does not ask everybody's computer again.

**The scrollbar is the page's own everywhere.** Under 660px tall the page
scrolls, which the desktop app's smallest window is.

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
- **The bar no longer has a middle item or a container query** (the creed
  that used them was removed). Anything added to the bar's middle must still
  drop on the BAR's width, not the viewport's, because the controls take width
  the viewport still counts.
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
never had a worker). The scan's own keys live under `voidline.scan.`
(`places` and `sector` since 2026-11-30) — **never give a scan key a `vl`
prefix**, or the sweep deletes it every load.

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
