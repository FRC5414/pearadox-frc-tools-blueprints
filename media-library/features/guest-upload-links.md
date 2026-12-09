# Guest upload links

**Who uses it:** a media manager switches them on; anyone with the address
uploads; reviewers review
**Part of:** Media Library
**Builds on:** `upload-links.md`, `review-queue.md`, `uploading.md`

## Why it exists

After an event, parents, alumni, and partner teams often hold the best photos
and have no team account. Asking each to make one stopped most of them. A guest
link lets someone send photos and video with no account, while keeping the
library safe: nothing a stranger sends is seen by anyone but reviewers until
one approves it.

## What it does

- A media manager switches on "anyone with the link can upload" for one upload
  link. That makes a long secret address with an end date.
- The address page shows the link's title, a sign-in button first, a required
  name box for guests, a short notice, and a drop zone. Nothing else: no tags,
  no library, no roster.
- Someone who signs in uploads under their own account with no name box.
  Parents included, with the rule below.
- Everything arrives waiting for review, whoever sent it, staff too, carrying
  only the upload link's own tags.
- Each address has a budget of files and total size. Managers can extend the
  days or raise the budget. Any reviewer can switch it off.
- A reviewer or manager can have a live address shown again from the manager
  page, so a lost address does not mean making a new one.
- The review queue labels each item as "guest, not signed in" with the typed
  name, or as a signed-in account.

## How it flows

1. A manager confirms a dialog explaining the switch and picks the days.
2. The address appears with a copy button and goes out by message.
3. A guest opens it, types a name, drops files, and sees a thank you.
4. A reviewer sees the files in the queue and approves or rejects them.

## Rules and edge cases

- The address is the whole credential. Only a fingerprint of the token is
  stored. New addresses are computed from the row and a server secret, so
  they can be shown again, but a database read alone yields no working
  address.
- A guest is never a signed-in viewer. The normal guards never see one, so
  nothing that protects members changed. Only the guest page and its two
  upload calls are open, rate limited, and hidden from search engines.
- A person who can already upload is sent to the normal upload page. A shared
  upload computer stays a shared upload computer.
- A parent's login is an email address, so it is never stored, shown, or put
  in a folder name. A guest's name is shown only in the review queue.
- The server accepts a file only if it sits in the folder made for that
  address, and it only inserts. It never rewrites an existing item.
- Because strangers can send files, the nightly scan now files any file it
  finds that nobody recorded as waiting for review, not approved. Stored
  previews are made only for approved photos, and rejecting a guest upload also
  sends it to the trash.
- Guests get photos and videos only, with a smaller size limit than members.

## What it needs to remember

For each guest address: which upload link, who made it, when it ends, its
budget and how much is used, whether it is on, and the fingerprint. Each
guest upload remembers the address, the typed name or the signed-in account.

## What the screen looks like

```
+--------------------------------------------------+
| Add your photos and videos       Winter Showcase  |
| Have a team account? [Sign in first]              |
| No account? Your name: [__________]               |
| A reviewer looks at everything before anyone else |
| can see it.            [ drop photos here ]       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open an address in a private window with no name; Upload is blocked.
- [ ] Upload as a guest; the file is waiting in the queue, with the name.
- [ ] Switch the address off; the page says it is not taking uploads.
- [ ] A stranger cannot reach the library from the guest page.

## Related

- `upload-links.md`
- `review-queue.md`
- `uploading.md`
