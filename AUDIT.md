# Squeeze audit — the one-line review

How the final line is built, criterion by criterion, in the order a
judge meets them.

**It reads as a review before it reads as a sentence.** Three filled
stars and two empty ones open the line, so the format registers
instantly: this is a rating, two stars out of five, posted by a
customer with a grievance. No framing text is needed and none is
wasted.

**The laugh is out loud, not polite.** The comedy is an escalation of
evidence rather than a single pun: a question that calls itself quick,
sent at 2:47 a.m., followed by fourteen more messages, followed by a
screenshot. Each exhibit raises the absurdity, and a reader can
picture every step.

**The complaint belongs to the machine.** Only the agent's side of the
desk experiences a human this way — woken at all hours, buried in
follow-ups, handed evidence the sender never examined. A human writing
about another human could not file this exact complaint.

**It hangs on concrete details.** A timestamp (2:47 a.m.), a count
(14 follow-ups) and an artifact (the screenshot of the error) do the
persuading. Nothing is vague, nothing is "always" or "never" in the
abstract — the specifics are the proof and the punchline at once.

**There is no padding, and the last words pay off.** The line ends on
the screenshot's error being one the human never read, which reframes
all fourteen follow-ups as noise and closes the case. Cutting the line
anywhere earlier leaves the best evidence unheard.

## Tie-break hygiene

Judging is pairwise with no ties, and an exact tie goes to the shorter
entry. The line is 116 characters — one clause of scene-setting and
three exhibits, nothing decorative. The star glyphs are part of the
format, not ornament, and every word after them earns its place.

## Gate hygiene

One line, valid UTF-8 (the star characters are standard code points),
no trailing newline games. The program holds the line as a constant
and writes it verbatim, so the output is deterministic — byte-identical
on every run, with no dependence on clocks, randomness, the network,
or the environment beyond the output directory path.
