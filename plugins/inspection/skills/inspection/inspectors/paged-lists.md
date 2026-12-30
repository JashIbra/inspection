# Lists loaded in parts

Read by the inspector of architecture whenever the subject shows, returns or stores a list of records, and used
at a plan and at a review alike. The first section decides whether the list needs parts at all; the rest is for
a list that has them or needs them. It holds what the trade knows about such lists, so that no project has to
learn it again from its own defects.

## Does the list need parts

The one who wrote the plan may not have thought of it, so the inspector asks it of every list, unasked. From the
task, the server and the client together it finds out:

- **What makes the list grow**, and whether anything stops it: a person's messages, events, orders and history grow
  for as long as the product is used; days of a week or the roles of a product do not.
- **How long it gets** for the heaviest real person after a year or more: how many records a day, times the days
  they are kept. The estimate is written in the stamp with its numbers. A test account with ten rows proves nothing.
- **What is done now:** does the query have a limit, does the answer say that there is more, does the client ask
  for more.

Then one of three verdicts, with the reason in words that a person who never heard of such lists understands: what
they will see (a long wait, a screen that stutters, an answer that fails) and when.

- **Needs parts.** The list has no natural end and will pass a few hundred records, or its records are heavy. The
  inspector does not stop at "pagination is missing": it proposes the way (by number or by bookmark, by the next
  section), the size of a part, the field to order by, the project's library or sample to take, and what changes on
  the server and in the client.
- **Does not need them.** The list is short by its nature. It is said in one line and nothing is asked for.
- **Cannot be told.** The growth depends on something only the owner knows: the question goes to the owner, with
  what each answer would lead to.

A list cut by a limit without a word, so that the rest can never be reached, is worse than a long one: it is always
a finding.

## The two ways of asking for a part

- **By number** (page or offset): "skip forty, give twenty". Any page can be opened at once and one page can be
  read again alone. The count starts at the top, so when rows are added or removed above, every later page
  shifts: a row is seen twice, or is never seen.
- **By bookmark** (cursor): "give twenty after this row". Rows added above shift nothing. Parts come only one
  after another, there is no jump to a page and no page number. The bookmark is built on a field that is unique
  and never changes for a row, or on a pair that is; a time alone is not enough, two rows may share it.

A list that grows at the end where the person starts reading (messages, news, a history) is safer by bookmark.
A list that stands still, or where a person jumps to a page, is served well by number. The way is chosen by how
the list changes; then the project's own library or shared part for that way is taken (rule one).

## What is walked through

For every such list the stamp answers each line, with the place in the code or in the plan. "Cannot happen" is an
answer when it says why.

1. **A new row comes while the person reads**, in each of three places: at the start of the list, in the middle,
   and at the very end after everything was loaded. What is asked from the server, what happens to the rows
   already held, which rows stand on the screen before and after. A new row joins the list; the rows held and
   the person's place stay.
2. **More new rows come than one part holds.** The new parts are read until they meet what is held, and no hole is
   left between them. The meeting point still works when the row that marked it was removed.
3. **A row is changed or removed elsewhere** (another device, another person): when does the held list learn it,
   and is that delay written down.
4. **Starting over**: which acts replace the whole list (opening it, pulling to refresh, another filter or
   language), and is the person at its start then. An act that finds them elsewhere joins, it does not replace.
5. **A limit on what is held or read again.** What the person at the far end sees when it is reached. What was
   dropped comes back by itself when they return to it.
6. **The bookmark or page number after each of these**: it still belongs to the last row held.
7. **Two loads at once**: a refresh during the next part, the next part during a refresh, a double request for
   one part.
8. **A part fails**: what is held stays, and the part can be asked for again.
9. **The end**: an empty list, exactly one full part, the last part exactly full.
10. **Counts beside the list** (unread, total) come from the same answer as the rows, or it is said why not.

The walk is made with numbers, not in general words: a list of five hundred with parts of twenty, the first and
the last row on the screen before the event and after it. "The list is reloaded" is not an answer to line 1.

## Too much is a fault as well

Rows of plain text are light: a few hundred held in memory need no window that drops them, and no storage on the
device. Such machinery is asked for only by heavy rows, by tens of thousands of them, or by a list that must open
without a network, and the reason is written down.

## Blocks

- One of the events above moves the person away from what they were reading, loses a row, shows one twice or
  leaves a hole, and nobody decided so in writing.
- A plan for such a list is silent about lines 1, 2, 4 or 5.
- A list without a natural end is planned, returned or loaded whole, and neither the plan nor an owner's word says
  why that is enough. Old code that does so and is left alone by the change goes under "Debt seen nearby".
