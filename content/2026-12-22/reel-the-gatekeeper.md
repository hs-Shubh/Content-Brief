REEL: Six of eight refused
PILLAR: The Build   LANGUAGE: English   LENGTH: 40s
ARTEFACT: Your n8n lead matching workflow (Claude Sonnet 4.6, demo inventory). 8 test submissions on 19 Dec 2026: 2 emails drafted, 6 refused. Verified from the execution history.

## Before you record
- Blur every name, email and phone number. The execution data holds what look like real people's details.
- Do not press approve or send on camera.
- Say "demo inventory" and "test enquiries". This was not a client's live list.

## HOOK OPTIONS
1. Result first | Visual: execution list scrolling, 6 rows stamping red, 2 green | Text: Turn Claude into a gatekeeper | Verbal: "I turned Claude into a gatekeeper. It refused six of eight enquiries."
2. Named number | Visual: split screen, a giant 6 against a giant 2 | Text: 8 enquiries in. 6 refused. | Verbal: "Six out of eight enquiries got no email from Claude."
3. Old belief broken | Visual: empty email draft, then the refusal reason typing over it | Text: The best email was none | Verbal: "I thought an outreach agent should always write something. Then it met a buyer in Jaipur."

Recommended: 1.

## TWO-COLUMN SCRIPT
| Time | Audio (dialogue + SFX) | Visual (layer, framing, motion, on-screen text) |
|---|---|---|
| 0:00-0:02 | "I turned Claude into a gatekeeper." SFX click | Screen: execution list in motion, 6 red and 2 green stamps. Text: Turn Claude into a gatekeeper |
| 0:02-0:04 | "Eight test enquiries. Six refused." | A-roll, chest up, 15% punch-in. Graphic: 6 / 8 |
| 0:04-0:07 | "Most outreach bots write to everyone. This one has to earn the email." | Whip pan to second monitor, node graph panning |
| 0:07-0:09 | "Watch what it does with a buyer in Jaipur." | Screen: enquiry, personal fields blurred. Text: Jaipur buyer |
| 0:09-0:12 | "Three readers go first. None sees another's answer." | Screen: three reader nodes light in turn. Counter 1/3 |
| 0:12-0:15 | "Then a matcher checks the live inventory table." | Match cut to inventory rows. Counter 2/3 |
| 0:15-0:18 | "No unit in Jaipur. So, no email." SFX shutter | Screen: no_match_reason at 200%, redline under "Jaipur" |
| 0:18-0:21 | "But here is the bit most people miss." SFX riser, J-cut | Workstation: hands on keyboard, low light |
| 0:21-0:24 | "I do not trust the model's pick." | A-roll, new angle, tighter |
| 0:24-0:27 | "Code checks the unit exists and is still available." | Screen: Verify Match code, redline on the status line. Counter 3/3 |
| 0:27-0:30 | "The model proposes. The code disposes." | Kinetic text: MODEL PROPOSES, CODE DISPOSES |
| 0:30-0:32 | "Honest limit: most refusals were just the wrong city." | A-roll. Text: Easy refusals, mostly |
| 0:32-0:33 | (hard silence) | Black terminal glow, cursor only |
| 0:33-0:36 | "Two got through, with the RERA number attached." | Screen: full drafted email on the demo unit, speed ramp then 100% |
| 0:36-0:40 | "Comment REFUSE for the node map." Hard cut | Full board, 6 red and 2 green, slow push in. Text: Comment REFUSE |

## SHOT LIST TO RECORD
A-roll: hook reaction, "I do not trust the model's pick" (tight), the honest limit line.
Screen: n8n executions for PMD Live Desk on 19 Dec, 17:08 to 17:11 UTC (8 runs). The Jaipur run's output on the Gates node. The Verify Match node code. One "ready" run's drafted email. Node graph pan.
Workstation: second monitor with node graph, hands close crop, terminal glow on face.
C-roll: 6/8 counter, red and green stamps, 3 step counter, redlines, one accent colour.
Audio: licensed or generated only.

## CAPTION
Comment "REFUSE" and I'll send you the node map and the code check behind it.

A lead matching workflow in n8n running Claude Sonnet 4.6. Three separate readers, a matcher, a writer, a critic, a rewriter, then plain code gates. On 8 test enquiries against a demo inventory it drafted 2 emails and refused 6.

Honest limit: most refusals were wrong city, which is the easy case. The code confirms the unit exists and is available. Whether it fits the budget is still the model's call.

[claude ai agents, n8n workflow, ai lead matching, agent guardrails, human in the loop]

#claudeai #aiagents #automation #buildinpublic

CTA KEYWORD: REFUSE

## CTA asset (have this ready before shipping)
Node order: webhook, code gate, save lead, load inventory, 3 readers, resolver + matcher + angle (one call), verify match (code), writer, critic, rewriter, fact / RERA / deliverability gates (code), update lead.

The check, simplified:
```js
const row = inventory.find(u => u.unit_id === wanted);
if (!wanted || wanted === "NONE") return refuse(modelReason);
if (!row) return refuse("Proposed unit is not in the inventory table");
if (row.status.toLowerCase() !== "available") return refuse("Unit is not available");
return draftFor(row);
```
