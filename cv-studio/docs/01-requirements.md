# Requirements (draft, depends on brief assumptions)

## Functional
- FR1 User can create, edit, save and delete CVs.
- FR2 User can paste a target job advert.
- FR3 AI drafts a profile summary from the user's data.
- FR4 AI rewrites a role's bullets without adding facts.
- FR5 AI reviews the CV against the job advert (gaps, keywords, edits).
- FR6 Local keyword coverage check (no AI).
- FR7 Every AI suggestion needs explicit user approval before it changes the CV.
- FR8 Export as plain text and print-ready PDF; later: Word.
- FR9 Accounts (email sign-in), saved CVs, account and data deletion.
- FR10 Paid export gate and usage limits per plan.

## Non-functional
- NFR1 AI key held server-side only. NFR2 Input length limits and rate limiting on AI endpoints.
- NFR3 CV text not written to logs. NFR4 Data deletable on request; retention stated in policy.
- NFR5 WCAG 2.1 AA target, keyboard operable, works on mobile.
- NFR6 AI call p95 under 15 s with visible progress and clear errors.
- NFR7 Automated tests for core logic and API; dependency and secret scanning in CI.

## User stories and acceptance criteria
- US1 As a job seeker I paste a job advert and get a tailored summary. Done when: output uses only supplied facts; unknown figures appear as `[add figure]`; I can accept or discard it.
- US2 As a user I return later and find my CV saved. Done when: sign-in restores the last saved version; deletion removes it.
- US3 As a user I export my CV. Done when: text export matches the preview; paid gating follows my plan.
- US4 As the owner I cap AI spend. Done when: per-user and global daily limits block requests with a clear message.
