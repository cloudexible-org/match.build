# match.build — Product Requirements

**Product domain:** match.build

The product spec, split into phases. **Phase 1 is shipped, and phases 2 and 3 are each partly built** — every phase file marks which of its sections are built and which are still a draft, and that marking is the thing to trust. Nothing in a later phase's draft half has been agreed; its open questions still have to be settled before that part is built.

| Phase | File                     | Status                                        | What it delivers                                                                                                                                                                                          |
| ----- | ------------------------ | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | [phase-1.md](phase-1.md) | **Built — pilot gated on terms**              | Accounts and profiles, onboarding by invitation, in-app chat, notifications, audit trail, leaving and account deletion. A complete inbox with zero AI.                                                    |
| 2     | [phase-2.md](phase-2.md) | Partly built — profiles and reply suggestions | The AI plumbing, the candidate profile and the matchmaker's voice, and suggested replies in the conversation. **Left:** the extraction that fills a profile, and evals. Thread summaries are cut from v1. |
| 3     | [phase-3.md](phase-3.md) | Partly built — the board, no AI in it         | The match board and a deterministic nightly scorer. **Left:** the AI stage on the shortlist, the introduction moment (still an open design question), the Discover page, reminders.                       |
| —     | [backlog.md](backlog.md) | Unscheduled                                   | Everything deliberately deferred.                                                                                                                                                                         |

---

## Problem & positioning

Broad dating apps (Tinder, Bumble, Hinge) have optimised for quantity of matches and degraded on quality. A parallel market has re-emerged: independent human matchmakers, often discovered via Instagram or word of mouth, who curate a small book of candidates and introduce one or two genuinely considered matches at a premium price.

These matchmakers today run on a stack of: a marketing website with a contact form, Instagram/WhatsApp DMs, a spreadsheet or notes app, and their own memory.

**We are not building a dating app.** We are building the operating system for the matchmaker — tooling that makes one matchmaker sharper, faster, and able to carry a bigger book without losing the curation quality that is the product they sell.

**The thesis to prove:** _a matchmaker would rather run a candidate relationship through this app than through raw Instagram DMs._

**Non-goal:** replacing matchmaker judgement with an algorithm. The AI enriches, organises, drafts, and surfaces. The human decides.

---

## Principles that hold across all phases

- **Tenant isolation is absolute.** The same real person can be a candidate of two matchmakers. Their two records are fully isolated; neither matchmaker can learn anything about the other's knowledge of that person, or that the other exists. There is no shared person entity across matchmakers.
- **Nothing is deleted.** Leaving, account deletion, rejected facts, removed notes: all change a status and write an audit event. The matchmaker keeps the full history.
- **Everything meaningful is audited**, in the same transaction as the change.
- **AI is never blocking.** Every AI feature degrades to a plain, fully functional CRM + inbox.
- **Mobile-first.** Matchmakers work from their phone.

## Glossary

| Term                     | Meaning                                                                                                                                                                                                                                                                                   | Phase |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **User / account**       | One per verified email. Has no role of its own.                                                                                                                                                                                                                                           | 1     |
| **Matchmaker (profile)** | A tenant: one matchmaker's business and book of candidates. Owned by an account.                                                                                                                                                                                                          | 1     |
| **Candidate (profile)**  | A person's standing with one matchmaker: that matchmaker's record of them. Exists before the person has an account and links to one when they join; one person can be a candidate of many matchmakers. Also carries the open invitation, if any. (Earlier drafts called this a "client".) | 1     |
| **Conversation**         | Exactly one per candidate. In-app chat.                                                                                                                                                                                                                                                   | 1     |
| **Private message**      | A message only the matchmaker sees, e.g. the imported prior conversation.                                                                                                                                                                                                                 | 1     |
| **Audit event**          | An immutable record of who changed what, when, from what to what.                                                                                                                                                                                                                         | 1     |
| **Fact**                 | A discrete piece of knowledge about a candidate, with provenance and confidence.                                                                                                                                                                                                          | 2     |
| **Voice profile**        | A distilled description of how a matchmaker writes, used to condition AI drafts.                                                                                                                                                                                                          | 2     |
| **Match**                | Two candidates of the same matchmaker linked with a lifecycle and outcome.                                                                                                                                                                                                                | 3     |

## Stack

[turbostack](https://github.com/cloudexible-org/turbostack) monorepo (Turborepo + pnpm, TypeScript):

| Workspace           | What it is                                                                             | Served at              |
| ------------------- | -------------------------------------------------------------------------------------- | ---------------------- |
| `apps/app`          | React + Vite SPA: home page, matchmaker workspaces, candidate chats.                   | `www.match.build/app/` |
| `apps/www`          | Next.js marketing site, static export. No auth; CTAs link to the app.                  | `www.match.build/`     |
| `packages/api`      | Convex backend: schema, functions, agents, HTTP actions, static-hosting mounts.        | `/api/…`               |
| `packages/ui`       | Shared shadcn/ui + Base UI components (no Radix).                                      | —                      |
| `tooling/harness`   | The world every browser run shares: local Convex backend, seed, sign-in, page objects. | —                      |
| `tooling/e2e`       | Playwright suites for all three apps.                                                  | —                      |
| `tooling/marketing` | Demo clips of the app, for the pitch deck.                                             | —                      |

Convex handles the database, functions, scheduling and HTTP actions. Convex Auth handles sign-in. Resend (via the Convex Resend component) sends the transactional email. Backend code follows the domain layout in `CLAUDE.md`.
