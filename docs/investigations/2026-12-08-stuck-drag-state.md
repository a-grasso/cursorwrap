# cursorwrap stopped wrapping for five days - investigation (2026-12-08)

Status: **ROOT CAUSE FOUND AND FIXED** in v0.2.3 by telling a drag from the
event type instead of counting mouse-downs against mouse-ups.

## The report

"Is it broken?" Pushing the pointer past an outer edge did nothing. The pointer
moved normally everywhere else; nothing froze.

## What the flight recorder showed

Two agents were running: the Homebrew 0.2.2 build, up 29 days, and a stray dev
build of the same commit, up 11 days. Both wrote to the shared trail. The last
`wrap` from either was 2026-12-03 13:57:20. After it came days of heartbeats
with `(+0)` crossings, `tap-disables=0`, `lost-relocations=0`, and a correct
`displays=` count through every dock and undock, where the week before had
logged about twenty wraps a day.

So the display cache was fresh, the taps were never disabled, and no relocation
was refused. A `kill -USR1` showed the tap still being called for mouse moves,
downs, ups and drags, each in under 5 µs. The process was healthy and receiving
events; it was choosing not to wrap.

## Proof

Of the state `decide()` carries between events, only `buttonsDown` could hold
wrapping off indefinitely: the cooldown expires, `lastLoc` is rewritten by
every event, and `wrappedWall` clears as soon as the pointer is seen anywhere
else. Driven against the live agents with synthetic events posted at the HID
tap:

| step | dev agent | Homebrew agent |
| --- | --- | --- |
| two moves against the right wall, dx=+30 | no wrap | no wrap |
| after one stray mouse-up (button 20) | **wraps** | no wrap |
| after five more | - | **wraps** |

The counters had drifted to 1 and 6. The Homebrew agent had lost six mouse-ups
in 29 days, all without a tap timeout, so the earlier assumption that a missed
up needs the tap to be disabled between down and up was too narrow. Whatever
drops them, the counter only has to be wrong once, and it never recovers.

With the counter back at 0, the old build fails the field case exactly: a plain
push wraps, a push after one unmatched mouse-down does not, and a push after
the matching up wraps again.

## The fix

`decide()` takes the event type and treats anything but `.mouseMoved` as a
drag. macOS reports motion with a button held as `*MouseDragged`, so the event
already says whether a button is down. The counter, and the tap's subscription
to downs and ups, are gone. The same three-step probe against the new build
wraps on all three.

Regression tests in `tests/spans.swift`: a mouse-down with no mouse-up followed
by a plain push must wrap, a drag must not by default, and a drag must with
`--wrap-drag`. The first fails (33/34) when the old counting is moved into
`decide()`, where the tests can reach it; in 0.2.2 it lived in the tap
callback, which they cannot drive.

## Also fixed

`kill -USR1` is documented as spilling the whole in-memory ring, but it reset
the reader to `max(tail, head - flightCapacity)`, which is always `tail`: it
spilled only what had arrived since the last 0.5 s drain. It now starts from
the oldest record the ring still holds.

## Still open

What drops the mouse-ups is unknown. It no longer matters to wrapping.
