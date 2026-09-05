# Templates

The file shapes used in this repository, for teams that want to document
their own tools the same way (or to have their AI write docs in this shape as
it builds).

- [feature.md](feature.md): one feature per file, nine sections in a fixed
  order so features can be compared across tools. The most valuable section is
  "Rules and edge cases"; the most useful to a non-technical reader is "How to
  check it works".

Every tool folder also follows one shape: `README.md` (the concept),
`START-PROMPT.md`, `features/`, `data-model.md`, `roles-and-access.md`,
`how-we-built-it.md`, `limitations-and-backlog.md`, `previews/`. Each tool
README opens with one mockup image and carries a short gallery of the rest, so
a reader sees the tool before reading about it. Copy any tool folder as a
starting point.
