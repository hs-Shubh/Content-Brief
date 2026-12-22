# LinkedIn: Method teardown (for Wed 23 Dec)

Pillar: Method teardown. Source: PMD Live Desk workflow in n8n, built and run 19 Dec 2026. Every claim below was checked against the workflow's node code on 22 Dec.
Do not post on the same day as the 22 Dec build log. This one lifts the structure, the build log told the story.

---

My lead matching agent calls Claude 7 times per enquiry. It also passes 3 code checkpoints the model cannot argue its way past.

The split between those two is the whole design. Get it wrong and the agent grades its own homework.

--- fold ---

The build reads a property enquiry, picks a unit from a demo inventory and drafts an email. I ran it on Claude Sonnet 4.6 in n8n on 19 December.

The test I used for every step was one question: can this be checked against a row, a list or a pattern? If yes, code owns it. If it needs reading what a person meant, the model owns it.

Here is how that split out:

Before any model runs (code)
Missing name, malformed email, disposable domain, unsubscribed address, brokerage domain, empty requirement. Six rejections that cost zero tokens.

Reading the enquiry (model)
Three readers: what the buyer wants, how old the lead is, whether it is a real buyer. Each prompt sees only the enquiry, never another reader's answer.

Choosing a unit (model proposes, code disposes)
The model names a unit or says none. Code then checks the unit is in the table and marked available. A hallucinated unit dies here.

Writing (model)
Writer, critic, rewriter. The critic is told only the unit row is true.

Leaving the building (code)
Every figure in the email traced back to the unit row. The RERA number and authority link appended if missing. A STOP line appended if missing. Dashes stripped. Spam phrases flagged.

Four rules you can lift into your own build:

1. Cheapest check first. A string match rejects before the first token is spent.
2. Let the model propose. Never let it confirm its own proposal.
3. Let code repair, not only reject. Appending the RERA number is more reliable than asking a prompt to remember it.
4. Double up where it is cheap. Broker domains are caught in code, broker wording is caught by a reader.

The honest limit, found while writing this: my fact checker logs an unverified figure but does not change the status. An email with a wrong carpet area would still be marked ready. The log knows, the gate does not act. That is the next fix, along with stopping the writer from running on leads that were already refused.

Which check in your agent is the model still grading itself on?

---

## Notes for you
- Numbers verified from the workflow: 7 Claude Sonnet 4.6 calls (3 readers, 1 combined resolver/matcher/angle call, writer, critic, rewriter). 3 code checkpoints: Normalise and Gate (with its IF), Verify Match, Gates.
- The fact checker gap is real: in the Gates node, `problems` is written to `gates.fact` but `final_status` only depends on RERA and the Fit Assessor flag. Worth fixing before anyone presses approve on a live list.
- No link in the body. If you want to point at the reel, put it in the first comment.
