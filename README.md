<p align="center">
  <img src=".social/social-preview.png"
       alt="Two displays side by side, an ultrawide and a laptop, with a glowing arrow leaving the laptop's right edge, looping below both, and arriving at the ultrawide's left edge.">
</p>

# cursorwrap

Wraps the mouse pointer around the outer edges of a multi-display macOS desktop.
Push past the rightmost edge, arrive at the leftmost one.

Built for wide setups where reaching the far display means dragging the pointer
the whole way back.

```
        ultrawide                 laptop
 ┌──────────────────────────┬─────────────┐
 │                          │             │
 │            ────────────────────────►   │
 │  ◄───┐                   │        ┌────┼──►
 └──────┼───────────────────┴────────┼────┘
        └────────── wraps ───────────┘
```

Motion carries through the crossing - the pointer arrives still moving, not
parked on the edge.

## Requirements

- macOS 14+
- Xcode Command Line Tools

## Install

```sh
brew install a-grasso/tap/cursorwrap
open -a "$(brew --prefix cursorwrap)/CursorWrap.app"
```

The formula builds from source: the app is signed ad-hoc, and a downloaded
ad-hoc bundle arrives quarantined and Gatekeeper-blocked.

From source instead:

```sh
git clone https://github.com/a-grasso/cursorwrap
cd cursorwrap
./build.sh
open -a "$PWD/CursorWrap.app"
```

Grant Accessibility when prompted, then relaunch - substituting your own
checkout for the brew path if you built from source:

```sh
pkill -f CursorWrap.app
open -a "$(brew --prefix cursorwrap)/CursorWrap.app"
```

The relaunch is required: a process denied at launch caches that answer and
cannot pick up the grant.

`brew install` also puts a `cursorwrap` command on `PATH`. It runs the same
binary in the foreground, which is what `--displays` and `--dry-run` are for;
there the Accessibility grant belongs to your terminal, not to the app bundle.

## Run at login

`~/Library/LaunchAgents/dev.agrasso.cursorwrap.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>dev.agrasso.cursorwrap</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/bin/open</string>
    <string>-a</string>
    <string>/opt/homebrew/opt/cursorwrap/CursorWrap.app</string>
  </array>
  <key>RunAtLoad</key><true/>
</dict>
</plist>
```

```sh
launchctl load ~/Library/LaunchAgents/dev.agrasso.cursorwrap.plist
```

Launch via `open`, not the inner binary - macOS must attribute the Accessibility
grant to the app bundle. Point it at your own checkout if you built from source.

## Options

| Flag | Default | |
|---|---|---|
| `--min-overshoot N` | 6 | travel past the edge needed to cross |
| `--carry-max N` | 0 | land N px past the far edge |
| `--cooldown S` | 0.05 | ignore edges for S after a crossing |
| `--vertical` | off | also wrap top ↔ bottom |
| `--wrap-drag` | off | cross while a button is held |
| `--warp` | off | relocate via `CGWarp` instead of a synthetic move |
| `--displays` | | print display geometry, exit |
| `--version` | | print the version, exit |
| `--dry-run` | | log crossings without moving |
| `--verbose` | | trace crossings |
| `--log PATH` | | mirror output to a file |

Raise `--min-overshoot` if it crosses when you meant to reach something at the
edge; lower it if crossing takes too much force.

## How it works

macOS clamps the pointer to the union of display bounds, so there is no
coordinate space past an outer edge and position simply stops changing. But
mouse events keep delivering deltas.

1. **Detect on the clamping event.** Its location is already pinned to the edge,
   but its delta still gives the position you were heading for. One event, no
   dwell, no accumulator.
2. **Overshoot as intent.** Reaching for a target at the edge means decelerating
   into it, so overshoot is a few px. Heading for the far display overshoots by
   100+. No timer needed.
3. **Relocate by posting a move event** carrying the original deltas, and swallow
   the clamped one. `CGWarpMouseCursorPosition` briefly dissociates the cursor
   and drops those deltas, so the pointer arrives dead.
4. **Wrap within the contiguous run.** The desktop is not a rectangle and, along
   a single axis, need not even be gap-free: displays sit at different offsets,
   get stacked, or touch only through a third screen. So the reachable extent is
   not the whole desktop's - it is the run of displays that actually joins up at
   the pointer's position on the other axis. Both the wall and the display you
   land on come from that same run, which is what makes the wrap adapt to any
   arrangement instead of to one particular desk.
5. **Re-read the arrangement rather than trust being told about it.** The
   geometry is cached, and `CGDisplayRegisterReconfigurationCallback` marks the
   cache stale when displays come and go. That callback has been measured never
   arriving at all: an agent up since a single-display login missed a
   two-monitor attach for five days and kept wrapping inside the laptop panel
   while the pointer was being pushed at the outer edge of a 5896px desktop. So
   a watchdog re-reads the display list once a second, off the hot path, and
   marks the cache stale on any change. The callback only makes it prompter.
6. **Never wrap a wall the pointer is still standing on.** A wrap is a promise
   that the pointer will turn up at the target. When the relocation is dropped
   instead, the pointer is still pinned to the wall it just crossed, so the next
   event describes the same crossing and the wrap re-fires - once per cooldown,
   for as long as you keep pushing, with the pointer welded to the edge. That is
   a livelock, and it reads as frozen input. Each wrap's wall is therefore held
   until an event shows the pointer off it; a relocation that worked clears it
   on the very next event, and one that did not simply stops the wrapping.
   Wrapping degrading to not working beats the pointer degrading to not moving.
7. **Tell a drag from the event, not from a count.** A drag does not wrap unless
   `--wrap-drag` is given. Counting mouse-downs against mouse-ups to know
   whether a button is held drifted by one every time an up went missing, and an
   agent up for weeks ended up treating every move as a drag and never wrapped
   again. macOS already reports motion with a button held as a `*MouseDragged`
   event, so that is what is checked.

Measuring the wall per row but picking the destination from the whole desktop is
what fired the pointer at a far display's clamped corner as soon as the
arrangement stopped being a simple rectangle - and what made the bug show up on
one side only, then swap sides when the displays were rearranged.
[tests/spans.swift](tests/spans.swift) pins the behaviour down across side-by-side,
mirrored, stacked and bridged arrangements; run it with `./tests/run.sh`.

Things that do not work, in case you try them: accumulating push after the
pointer is clamped (it sits motionless at the wall for 150-350ms while you
measure); rewriting `event.location` in a tap (changes only what apps read, the
pointer does not move); carrying momentum onto the far display (changes where you
land, not whether you stop).

## Limitations

- One frame at the wall is unavoidable. macOS clamps before handing over the
  event. Reduced to a single event, not zero.
- Apps that capture the pointer (games, VMs, screen sharing) are not excluded.
- Absolute-mode devices (tablets) have no usable delta accumulation.
- Vertical wrap (`--vertical`) is off by default. Its geometry is covered by
  the tests, but it has had far less real-world use than horizontal.
- Ad-hoc signed, so **every rebuild - including a `brew upgrade` - invalidates
  the Accessibility grant**. Run `tccutil reset Accessibility
  dev.agrasso.cursorwrap` and re-approve. A real signing identity removes this.

## Contributing

Issues and pull requests welcome - see [CONTRIBUTING.md](CONTRIBUTING.md)
for the build loop, what CI enforces, and the open problems worth taking.

## License

MIT
