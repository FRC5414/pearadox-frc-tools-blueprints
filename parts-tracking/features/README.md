# Parts Tracker: features

One file per feature. Start with Core; add from Nice to have once the basics
work.

## Core

The tool is not useful without these.

| Feature | What it covers |
|---|---|
| [submit-a-part.md](submit-a-part.md) | The submission form: CAD-name parsing, cut/machined and 3D-print variants, file upload with inline previews, material validation |
| [shop-queue.md](shop-queue.md) | The live queue, sliced by machine, with table and card views and run grouping |
| [run-operations.md](run-operations.md) | Starting, finishing, skipping, and reopening shop steps, and how a part's status is computed from them |
| [edit-routing.md](edit-routing.md) | Adding, removing, and reordering a part's planned steps after submission |
| [subsystems-and-robot-builds.md](subsystems-and-robot-builds.md) | Lists, managed by design leads and staff, that organize parts by robot area and by robot or purpose |
| [part-history.md](part-history.md) | The permanent, read-only timeline on every part's page |
| [cancel-override-and-delete.md](cancel-override-and-delete.md) | Canceling a part, overriding its displayed status, and permanently deleting one |
| [roster-and-roles.md](roster-and-roles.md) | Granting the designer, fabricator and design lead sub-roles from a staff roster page |

## Nice to have

Real differentiators, but the tool functions as a basic tracker without them.

| Feature | What it covers |
|---|---|
| [dxf-spot-checks.md](dxf-spot-checks.md) | Automated checks on an uploaded drawing file: which tool it needs and what looks off |
| [onshape-drawings-audit.md](onshape-drawings-audit.md) | A staff-triggered cross-check between the tracker and the CAD software |
| [shared-computer-sessions.md](shared-computer-sessions.md) | Letting a shop or shared classroom computer act without a personal login |
| [guest-links.md](guest-links.md) | A link that lets an outside team request parts with no account |

## Related

- [../data-model.md](../data-model.md)
- [../roles-and-access.md](../roles-and-access.md)
- [../how-we-built-it.md](../how-we-built-it.md)
- [../limitations-and-backlog.md](../limitations-and-backlog.md)
