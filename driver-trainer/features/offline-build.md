# The offline single-file build

**Who uses it:** coaches, drivers at events with bad internet
**Part of:** Driver Trainer
**Builds on:** nothing

## Why it exists

The place students most want to practice is often a venue with no usable
wifi: a pit, a school bus, a gym. The trainer is a static website, so it can be
saved as a single file that opens by double-clicking, with no server and no
network.

## What it does

- A build step produces one file with every script and style inside it.
- Copy it to a laptop or a USB stick and open it in a browser. The gamepad
  works from a file opened this way.
- The offline file hides the saving controls and never contacts the team
  portal.
- It shows the flat field image where the full 3D structures would be, since
  those load from a separate file.

## How it flows

1. A mentor builds the project.
2. They copy the single file to the drive station laptop.
3. A driver opens it, plugs in a pad, and drives.

## Rules and edge cases

- **Nothing in the app may need a server.** Every feature works from the page's
  own files, except saved runs (which need the portal) and the 3D structures.
- **Settings are in the browser, per computer.** A different browser starts
  fresh.
- **The size has a budget.** The single file is kept well under a few
  megabytes, so large assets stay outside it.
- **The hosted site works the same.** The live version is the same files on a
  normal host under the team's own domain, because some school networks block
  the default hosting address.

## What it needs to remember

Nothing beyond the browser's own settings.

## What the screen looks like

The same as the live site, with no Saved runs block.

```
+--------------------------------+
| Driver Trainer (offline copy)  |
| Field: [plain carpet]          |
| Drill ...                      |
+--------------------------------+
```

## How to check it works

- [ ] Opened with the network off, the page loads and drives.
- [ ] A pad works when opened by double-clicking.
- [ ] No Saved runs controls appear.
- [ ] No network requests are made.

## Related

- [fields-and-views.md](fields-and-views.md)
- [../how-we-built-it.md](../how-we-built-it.md)
