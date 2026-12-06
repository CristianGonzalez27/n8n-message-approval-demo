# Editorial Review Demo for n8n

This workflow replays fictional review decisions and shows the state of each draft after every event. One draft is submitted, returned for feedback, revised and approved. A second draft is submitted and declined.

Import `workflow.json`, execute it manually, and open **Replay Review Decisions**. The revised draft finishes at revision two. An approved or declined draft is terminal. Invalid transitions and blank required fields raise an error.

All review state lives in memory for one run. Approval records a decision inside the execution output. The demo has no sending integration, external storage or credentials.

MIT licensed.
