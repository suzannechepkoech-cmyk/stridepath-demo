# StridePath AI: clickable demo

A clickable browser demo of StridePath AI, an AI layer over open-API NDIS software (ShiftCare, CareMaster, Lumary). It follows one participant, Sam (Client #4092), through a 90-day grocery-independence goal.

**All data in this demo is made up.** No real care-app connection, AI or participant data is used. Provider figures are pilot targets, not results.

## How to open it

Open `index.html` in any modern browser. Everything is in that one file, and no install or server is needed.

## Screens

| Tab | What it shows |
|---|---|
| Overview | The pitch: the problem for each role, the cycle (inside a Provider ring), privacy model, and the 60-day Adelaide pilot offer |
| Provider | The paying provider's dashboard: connected care apps, pilot participants, sign-offs waiting, pilot targets |
| Notes and plans | How files come in: Stream A (care-app API sync) and Stream B (therapist guest-link upload), plus scrubbing to Client #4092 |
| Coordinator | Edit the AI-drafted 5-bullet shift card and sign off |
| Therapist | Sign off the card, see shift feedback, incident and ABC patterns, and approve a plan update |
| Support worker | Phone mock-up of the 30-second card, with post-shift prompt-level logging |
| NDIS evidence pack | 90-day charts (20% → 55% → 80% solo tasks, shutdowns 4 → 1 a month) and the next-chapter funding case |
| Family snapshot | Plain-English monthly update, approved by the coordinator |

## Workflow rules shown in the demo

- The flow is a loop, not a line. The coordinator and therapist can sign off in either order, and the card reaches workers only after both have signed.
- Every shift log flows back to the therapist view and the evidence pack.
- The AI only ever sees anonymous IDs. Staff browsers resolve names locally (the "Show name" toggle).
