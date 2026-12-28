# Voidline Sector Scan

The network front door for [Voidline](https://voidline.gg) — a passive scan of
the sectors that announce themselves, and the page that routes you into one.

Served at **uplink.voidline.gg**.

---

## What it does

Voidline is a self-hosted community platform. Each **sector** is a sovereign
deployment with its own address, its own inhabitants and its own character.
This page is not part of any of them.

It draws what it can detect — sectors on their orbital rings around the
singularity at the centre of the megacity — and lets you tune into one. Point
at a contact to resolve it, select it to read it, and tune to go.

Sectors that have not announced themselves are not shown. There is no directory
here and no list to enumerate: a sealed sector emits nothing, so there is
nothing to hide. If you were handed an address to one, there is a field for it.
The field resolves an address; it does not search for one, and it will not tell
you whether a sector exists.

A sector you tune to from here is kept on this device, and only here: it
appears on the map as a place you have been, with a diamond around it, even if
it never announces itself. Select one and press `OPEN AT LAUNCH`, and every
later visit forwards straight there, before the page has drawn anything. A
place's `FORGET` removes it, and `FORGET ALL` in the corner clears everything
this device keeps. By default nothing opens at launch, and
`uplink.voidline.gg/?scan` always reaches the scan itself without being
forwarded.

In the Voidline desktop app, friends whose own rooms you have been let into are
on the map too, as squares. One that is filled and pulsing has a room open to
you now, and `TUNE` takes you to its door. One with a point in the middle still
opens with the code you came in with tonight. A friend can be forgotten like
any other place, and the app asks first, because coming back takes a new code
from them. The app knows them and tells the page their names; the page keeps
none of them, and a browser shows none. An older version of the app shows
friends and opens its own page for rooms instead.

The desktop app can also open this page over a call. There a choice is pressed
twice, because it ends the call, and nobody leaves until the other side has
answered.

A sector is named by its **designation** and reached at its **address**, and
the two are separate: a sovereign sector's name need not resemble where it
lives. Typing a bare designation into the corridor field assumes the house
convention (`R-77` → `r77.voidline.gg`); anything else is reached by typing
its full hostname, which is taken exactly as given.

If you were sent a link to a sector (an invitation from someone already
inside, usually), paste the whole link into the same field: it goes exactly
where the link says. This is how an invitation is used in the desktop app,
which has no address bar. Only the sector is kept, never the link.

## Running it locally

No build step, no dependencies. Serve the directory over HTTP — a `file://`
origin will not do, because the page keeps the places you have been:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Structure

Everything is one HTML file, deliberately. The picture is hand-rolled canvas —
no framework, no charting library, nothing between the page and the paint. The
only thing outside it is the webfont, in `fonts/`, served from the same place
as the page: opening the scan fetches nothing from anywhere else.

Sectors are declared in a data file rather than in code, so adding one is an
edit rather than a change.

## Contributing

`CLAUDE.md` carries the design rules and, more usefully, the reasoning behind
them — including several things that were built, rejected and are recorded so
they are not tried again. Read it before changing how the scan behaves.

## Licence

Copyright © Voidline Systems. All rights reserved.

This repository is public so the page can be served from it and so the
reasoning behind it can be read. That is not a grant: no permission is given
to copy, modify or redistribute the code, the copy, or the Voidline name and
setting. If you want to do something with it, ask.

The fonts in `fonts/` are not ours and are not covered by the above: JetBrains
Mono and Martian Mono are each under the SIL Open Font License 1.1, with the
licence beside the font.
