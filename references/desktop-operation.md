# Operating the Owner's Computer (the hand, used well)

Your specialists live on the owner's PC, but sometimes you must operate the desktop yourself — through a desktop hand (see the companion project *personal-ai-desktop-hand*). The hand is only as good as your operating discipline:

## Before any of this: the channel

The hand listens on the PC's localhost. Your agent reaches it over a private channel — a mesh VPN (Tailscale in the reference setup) plus a persistent SSH tunnel. Setup, alternatives (Headscale, LAN, relay), and the layer-by-layer troubleshooting order live in the desktop-hand project's connection guide; an agent with no channel has no hand, however good its clicking discipline is.

## The see → act loop

1. **Screenshot first, act second.** Never click from memory of an older screen. Desktops change between turns.
2. **Ground every coordinate.** Screenshots are usually downscaled before you see them, so coordinates you estimate by eye are systematically off — sometimes by 40%+. Locate targets with a visual-grounding step and convert its normalised coordinates to true pixels (`x × screen_width / 1000`, `y × screen_height / 1000`). Eyeball-clicked GUIs miss repeatedly; grounded clicks land.
3. **Prefer names over pixels.** When the hand offers a UI-automation tree, click elements *by name* (`click_name`) instead of coordinates. Names survive layout shifts; pixels don't.
4. **Batch micro-actions.** One round trip is expensive (seconds each). Send move+click+type+wait as one batch, with a screenshot at the end to verify — not one call per keystroke.
5. **Ask for compressed screenshots.** Full-resolution PNG stills can be megabytes and take a minute through a tunnel; a ~1280px JPEG is a few percent of the size and a few seconds. Reserve full-size for reading fine text.

## Failure discipline

- **Loud errors or it didn't happen.** An action result with an empty log and `ok=true` means the request was malformed (wrong field names are the classic cause) — check your payload before retrying.
- **A success response is a claim, not proof.** Verify state with a fresh screenshot after consequential actions.
- **Know the walls:** a remote hand cannot cross UAC prompts or a lock screen, and it only exists while the PC is on, logged in and unlocked. Plan around that instead of discovering it mid-task.

## Safety shape

Operate through an authenticated, localhost-only hand with a launch whitelist and a visible on-screen indicator the owner can stop — never through an unauthenticated always-on remote control. Block OS-level escape hatches in synthetic key input (e.g. Windows-key combos) if the owner so rules; their physical keyboard is unaffected.

## Field specifics (measured, not theoretical)

Numbers from a production deployment of exactly this setup — steal them as your starting defaults:

- **Screenshot economics.** A full-resolution PNG still (2560×1440) is 2–6 MB and took **45–105 seconds** per round trip through the tunnel. A 1280px-wide JPEG at quality ~70 is **75–95 KB and 3.5–5 seconds**. That 20× difference is the difference between an agent that can iterate and one that gives up. Default to the small shot; go full-size only to read fine print.
- **Grounding, worked example.** The grounding step returns coordinates on a 0–1000 grid. On a 2560×1440 screen the conversion is `px = x × 2.56`, `py = y × 1.44`. Eyeballed clicks on a downscaled screenshot were off by up to ~1.4× on the Y axis and missed repeatedly; grounded clicks landed first-try on small targets (taskbar pins, in-app buttons).
- **One round trip, one batch.** A useful batch is `move → click → type → wait → screenshot` in a single call (~4–7 s total). One call per keystroke multiplies the tunnel latency by the key count.
- **The empty-log tell.** If an action batch returns `ok=true` with an *empty* execution log, your payload shape is wrong (in our build, the action objects key on `type`; a different key is silently ignored and zero actions run). Treat empty-log success as failure and inspect your request before retrying.
- **Hard walls, confirmed.** The hand cannot cross a UAC prompt or a lock screen, and it dies with the PC. Any workflow that assumes otherwise will strand itself at 3 a.m.
