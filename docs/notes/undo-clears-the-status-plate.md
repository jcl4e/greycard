# An undo clears the status plate (2026-12-09)

The status plate keeps its words until the next words: that is the
design, so a pane's toast fades but the plate does not. An undo or a
redo, though, is an action whose result the plate's words may no
longer describe: "Muted Slide applied" stays over the state the
preset was taken back from, and reports something that is no longer
true (issue 509).

## What changed

`step_edit` in the history panel clears the status plate when an
undo or a redo actually moves the edit — but only a finished action's
words: a warning that is still true (a fill that failed, a save
error) stays up. The state keeps the last action's words
(`develop.status_action`, set where the action says them,
`panel::history::say_action`), and the undo takes the plate's words
off only when they are exactly those. A develop the move asks for
says its own words over the clear ("developing..."), so nothing is
left unsaid either way. Marks stepped out of culling were already
said (`show_marks_step`), and go through `say_action` now.

The other half of the report — finished actions' messages fading out
of the plate after a few seconds — is a design change, not a fix, and
stays with the issue for the maintainer to weigh.

The tests apply an edit, say "applied" on the plate as an action's
words, and check the undo and the redo leave no "applied" behind;
and set a warning and check it shows through an exposure undo and
redo.
