# Global search

**Who uses it:** students, mentors, admins (any signed-in team member)
**Part of:** The Pearadoc
**Builds on:** reads across every browsing section

## Why it exists

With years of documents, events, teams, and robots piling up, nobody wants
to remember which section something lives in. One search box that looks
everywhere replaces digging through five different lists to find one thing.

## What it does

- One search box, always present in the site's top navigation, works from
  any page.
- Searching looks across impact documents, events, recurring event series,
  teams, robots, and the notes written on every time a team was helped.
- Results are grouped by section, each with its own count, so it is
  obvious at a glance where the matches came from.
- A team number typed as plain digits also matches that team directly,
  even though most of the search is a word match against text.
- A document result opens the real linked file directly; other results
  open that record's page on the site for full detail.

## How it flows

1. A member types a word, a team number, or an event name into the search
   box and presses enter.
2. The results page groups what matched by section: Impact Library,
   Events, Event series, Teams, Assist notes, Robots.
3. Clicking a result either opens the linked document directly or leads to
   its page on the site for the full record.
4. Typing nothing shows a prompt instead of an error; a search with no
   matches suggests trying a shorter word, a team number, or a program
   name.

## Rules and edge cases

- VIP contacts never appear in search results, for anyone, even someone who
  could otherwise see the Contacts page. Personal contact information is
  never searchable.
- Anyone signed in can search, including a plain member with no editing
  rights; browsing and searching never require any special role.
- Certain punctuation typed into the search box is stripped rather than
  breaking the search entirely.
- Each section caps how many results it returns, so one extremely common
  word cannot flood the page; a specific search almost never hits that
  cap.

## What it needs to remember

Nothing of its own. It reads live from every other section each time
someone searches.

## What the screen looks like

A search box, then grouped result sections.

```
+--------------------------------------------------+
| [ Search everything...                      ] Go  |
+--------------------------------------------------+
| Impact Library (2)                                |
|  Thank-you letter template          [Evergreen]   |
+--------------------------------------------------+
| Teams (1)                                         |
|  99042 Example Robotics          FRC - Example     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Search a word that appears only in an event's story notes: that
      event shows under Events.
- [ ] Search a team number: that team appears even if its name does not
      contain the number.
- [ ] Search for something that matches nothing: a friendly "nothing
      found" message appears, never an error page.
- [ ] Search a VIP contact's name (as staff, who can otherwise see
      Contacts): confirm nothing about that contact appears in results
      (should NOT be searchable).

## Related

- `impact-library.md`
- `outreach-events.md`
- `teams-assisted.md`
- `robot-museum.md`
- `event-series.md`
- `vip-contacts.md` (the deliberate exclusion)
