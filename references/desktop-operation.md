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
