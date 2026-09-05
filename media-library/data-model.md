# Data model

Plain-language entities. No table or column names; a team rebuilding this
picks its own.

## The entities

**Asset**
A single photo, video, or other file. Remembers: its name, what kind of file
it is, roughly how big it is (and, for video, how long it runs), when it
happened (its own capture date if it has one, otherwise when it was added),
who added it, which source it came from, whether it is waiting for review,
approved, or rejected, whether it is currently published and, if so, a
reference to its separate public copy, and a reference to its small preview
image.

**Source**
A place the library watches for files: the team's main shared drive, and
optionally an older personal folder being phased out. Remembers: what it is
called, where it points, and how far the most recent scan got.

**Tag**
A single fact attached to an Asset. Made of a kind (which activity or
program, the year, the exact event, what is pictured, which robot, plus two
automatic ones: file type and video length) and a value, plus whether it was
set automatically by the indexing job or by a person, and if by a person,
who.

**Vocabulary entry**
An approved value for a given kind of tag, except the exact-event kind (see
below). Remembers: the kind, the value, whether it is still awaiting review
or already approved, and who proposed and who decided it.

**Tag rule**
An automatic tagging instruction: "anything filed under this storage path
gets these tags." Remembers: the path pattern and the tags it applies.

**Upload link**
A shareable shortcut for uploading. Remembers: its name, a short
address-friendly identifier, the fixed tags it applies to anything sent
through it, and whether it is currently active.

**Station**
A shared computer's temporary identity, used only for uploading with no
personal login. Remembers: its label, who started it, and when it expires or
was ended.

**Account** (not owned by this tool)
The team's shared notion of a person: their role (student, staff, and so on)
and the access grants this tool adds to it (library access, upload access,
review access). This tool only reads who someone is; it does not invent its
own separate account system. See `roles-and-access.md`.

**Event** (not owned by this tool)
The exact-event kind of tag does not have its own list here at all. It
points at a single shared list of events kept by the wider system this tool
is part of, so every tool that mentions an event agrees on its name. See
`how-we-built-it.md`'s dependencies section.

## How they relate

```
   Source
     |
     | has many
     v
   Asset ----------------- has many ---------------> Tag
     |                                                  |
     | uploaded through (optional)                      | value normally matches
     v                                                  v
 Upload link --- applies its fixed tags to --->  Vocabulary entry
                                                        ^
                                            (except exact-event tags,
                                             which point at the shared
                                             Event list instead)

   Tag rule --- automatically creates tags on ---> Asset (by storage path)

   Station --- credits an Account for ---> Asset (attribution, not an
                                            account of its own)

   Account --- granted roles that gate ---> every action above
```

A Vocabulary entry and a Tag are two different things that are easy to
confuse: the Vocabulary entry is the approved word itself ("electrical"
exists as a subject), while a Tag is one specific file actually carrying that
word. Deleting a Vocabulary entry does not automatically remove the Tag rows
that already used it; see `limitations-and-backlog.md`.
