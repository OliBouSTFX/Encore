# Project Log

## Voting interaction bug fix
- **Bug:** Clicking “Bring to [city]” did not add or remove a vote. The voting handler called `announce()` before saving; `announce()` attempted to update `#voteAnnouncement`, but that live-region element was missing from the page. The resulting null-element JavaScript error stopped the handler before `saveVotes()` and the UI refresh could run.
- **Resolution:** Added the missing accessible `role="status"` / `aria-live="polite"` announcement element using the existing `.vote-announcement` styling. This preserves the current visual design and allows the existing add/remove logic to finish, persist votes, and call `updateAll()`.
- **Verified behavior by code path:** Artist vote buttons are rebound after each filtered artist render; adding/removing a vote invokes `saveVotes()` and `updateAll()`, which refreshes artist counts and progress, My Votes, nav count, dashboard, trending and simulator data. Saved votes are restored from localStorage on load.
