# Examples of defects

Each example here belongs to one rule of `code-principles.md` and shows what breaking that rule looks like
in real code. The examples are illustrations. They are not a list of what to look for: an inspector who
searches a change for these very cases and stops has not applied the rule. Read the rule, then the example,
then apply the rule to whatever the change holds.

How the file is kept:

- A rule has one or two examples, never more.
- An example is short and general: what was there, why it is a defect, how it could have been noticed. It
  names no project, no person, no screen or file, and no fact that is only true inside one product.
- A new miss that an existing rule already covers does not add an example. It sharpens the wording of the
  rule, or replaces a weaker example of that rule.
- An example is written only for a defect that really passed a sitting.

## Rule one: the like is compared with the like

### The same action behaves differently

- What was there: three screens edit the same kind of record for three roles. On two of them the button
  that saves is unavailable until something was changed. On the third, the new one, it is always available,
  and pressing it with nothing changed sends the request and reports success. No reason was written.
- Why it is a defect: a person who learned one of the screens is surprised by the next, and the rule for
  when saving is allowed now lives in three places that decide differently.
- How to notice: the new screen was judged alone, against its mockup. Opening the two screens that do the
  same job and setting the condition of each save button side by side shows the difference at once.

### An action the siblings offer is absent

- What was there: one screen can be refreshed by pulling it down for one role. The same screen for the
  other roles, the new one among them, cannot. The only text about it stated the difference and gave no
  reason for it.
- Why it is a defect: a missing action is a difference like any other, and it is the hardest to see,
  because nothing in the change shows it. A sentence that says "only this one has it" describes the
  difference; it does not justify it.
- How to notice: before comparing point by point, list everything each sibling lets a person do. The action
  that stands in one list and not in the other is the finding. The comparison of what the screens share
  never reaches it.
