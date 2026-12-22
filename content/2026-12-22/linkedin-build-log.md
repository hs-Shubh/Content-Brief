Claude refused to email 6 of 8 test enquiries in a lead matching build. That was the point.

An outreach system that always writes something will eventually offer a property that does not exist.

--- fold ---

On 19 December I ran eight test submissions through a workflow in n8n on Claude Sonnet 4.6, against a small demo inventory in Pune. Two got a drafted email. Six got a written reason for silence: wrong city, no matching configuration, budget too far off.

The structure you can lift:

1. Three readers look at the same enquiry. None sees another's answer.
2. A matcher may name a unit, or say none.
3. Plain code checks that the unit exists and is still available. The model proposes, code disposes.
4. Writer, critic and rewriter only matter if a unit survives.
5. Fact, registration number and unsubscribe checks run in code, not in a prompt.

What broke: one reader is asked how old each enquiry is, and I never gave it today's date. So it guessed, and called same day enquiries months old. In one run the conflict got noted and the email was drafted anyway. The fix is to pass the date in. A model cannot reason about time it was never told.

The honest limit: most of the six refusals were easy ones. A buyer in another city is not a hard call. And my writer, critic and rewriter still ran on refused leads, which is spend for nothing. The next change is to branch before them.

Where do you draw the line between what the model decides and what code decides in your agent builds?
