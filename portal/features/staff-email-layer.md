# Shared email-sending layer

**Who uses it:** no one directly; it is a shared building block other features call to send mail to students, parents, or staff
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Before this layer existed, each place in the code that needed to send an
email (a password reset, a welcome message) built its own small copy of the
same sending logic, with its own formatting and its own error handling. That
is fragile: a bug fixed in one copy stays broken in the others. This feature
is a single shared function that every future sender can call, so the actual
mail-sending logic exists exactly once.

## What it does

- Provides one function that is the only place in the app that actually sends an email
- Always returns a plain, predictable result: it worked, or it did not and why, never a raw technical error
- Cleans a list of email addresses automatically: trims spaces, lowercases, removes duplicates, and separately reports any address that looks invalid rather than silently dropping it
- Renders every email from one shared visual template (a heading, some paragraphs, one button, a footer), with every value dropped into that template automatically made safe so a name or a comment cannot break the layout or smuggle in a link
- Refuses to send to a large list unless the caller explicitly says a bulk send is intended, and refuses outright past a hard limit
- Can run in a practice mode that does everything except actually contact the mail vendor, so a new sender can be tested safely
- Never records or logs an actual email address anywhere, only counts, so nothing about who received mail is written where it should not be
- Currently has no automated triggers wired to anything new; it exists so a future feature that needs to send mail is a small, low-risk addition instead of building this machinery from scratch again

## How it flows

1. A feature that needs to send mail (for example, a welcome message) calls the shared function with a subject, a message, and one or more recipients.
2. The layer cleans and checks the recipient list.
3. A small list sends right away through the transactional email vendor. A large list requires the caller to explicitly allow a bulk send, and is refused outright past the hard limit.
4. The layer reports back a simple outcome: sent, no valid recipients, the vendor is unavailable, and so on.
5. The calling feature shows the person a friendly result based on that outcome, never a raw technical error.

## Rules and edge cases

- A dedicated transactional email vendor is used rather than sending straight from a normal team inbox, because a vendor is built to reliably reach inboxes at real volume, tracks bounced mail, and keeps a normal team inbox from being flagged as spam by high-volume automated sending.
- The team's firm rule is that nobody should be surprised by mail they did not ask for. Today the only mail sent automatically is something a person directly triggered themselves: a verification code, a password reset, a welcome message after creating an account. Anything that looks like an announcement or a nudge to a group needs an explicit decision before it is ever turned on, since it would reach families of minors.
- A partly-bad list (one bad address among ten good ones) still sends to the good ones; the bad address is reported back rather than silently dropped or blocking the whole send.
- A failure caused by hitting the vendor's own sending limit is treated differently from every other kind of failure, since it is worth retrying later rather than treating it as permanent.
- Anything placed into the shared visual template is escaped automatically, so text a person typed (like their own name) can never break the layout or smuggle in a link.

## What it needs to remember

Nothing of its own today; it is a pass-through. A planned companion feature
(not yet built) would remember what kind of mail was sent, to whom in
aggregate, and when, without keeping the message content itself, so a mentor
could answer "did this family already get that message?"

## What the screen looks like

This is a backend building block with no page of its own. What a caller sends
in, and what it gets back, looks conceptually like this:

```
+--------------------------------------------------+
| send email                                        |
|  subject:  "Welcome to the team"                  |
|  to:       3 addresses                             |
|  body:     "Hi Ada, ..."                           |
+--------------------------------------------------+
|  result:   sent                                    |
|  count:    3                                        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Trigger a feature that sends real mail today (creating a test account and confirming the verification email arrives).
- [ ] Turn on practice mode and confirm the same feature reports success without an email actually arriving.
- [ ] Send to a list mixing one valid and one obviously broken address; confirm the valid address gets mail and the broken one is reported, not silently ignored.
- [ ] Attempt to send to more addresses than the hard limit allows; confirm the layer refuses rather than sending a partial blast (it should NOT send anything when a caller has not explicitly allowed a bulk send past the small-list threshold).

## Related

- staff-slack-sync-digest.md
- staff-alumni.md
