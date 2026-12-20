# HackHub — College Hackathon Idea & Presentation Platform

> A private, college-only space where teams collect hackathon ideas, converge on a shared one with the help of an AI agent, build presentations from proven templates, and learn from past winning decks.

**Status:** Concept / early planning  |  **Current TRL:** 2  |  **Access:** College members only

---

## 1. Problem

- Teams waste hours debating ideas before a hackathon, and good ideas get lost after the event.
- Every team builds its PPT from scratch; no one sees what past winners did right.
- Ideas live in chats and personal drives, with no history of how they evolved.

## 2. Solution

HackHub gives every college team one place to:

1. **Submit ideas** — each member posts their own idea, versioned like a Git repository.
2. **Converge** — an AI agent reads all member ideas, finds overlaps, and proposes 2–3 merged "common ideas".
3. **Present** — pick from curated PPT templates built for hackathon judging criteria.
4. **Learn** — browse a library of past winning PPTs (with tags: theme, hackathon, year, rank).

## 3. User Flow (Step by Step)

1. **Sign in** — The user opens the website and signs in with a college account. Non-college emails are rejected.
2. **Create or join a team**
   - A team leader creates a team and sets the team size (number of members).
   - The system generates a unique **team code** and gives it to the leader.
   - The leader shares the code; members enter it after sign-in to join. Once the team is full, the code stops accepting new members.
3. **Share ideas** — Every member writes their own ideas on the hackathon topic. Each idea is saved with version history, like commits in GitHub.
4. **AI analysis** — The AI agent reads all ideas and:
   - groups similar and common ideas together,
   - suggests which ideas can work in the time and resources available,
   - lists **pros and cons** for each option,
   - proposes a merged idea if several ideas overlap.
5. **Team decision** — Members discuss, vote, and lock the final idea.
6. **Build help (hardware projects)** — For Arduino-based projects, the agent generates starter code, a component list, a wiring outline, and a testing checklist. It also gives a short guide on how to demonstrate the project to judges.
7. **Presentation** — Another member is assigned to make the PPT, choosing from templates taken from past winning decks that are uploaded to the platform.
8. **Archive** — After the event, winning PPTs are uploaded so future teams can learn from them.

```
Sign in → Create/Join team (code) → Members add ideas → AI finds common ideas
   → Pros/cons → Team picks final idea → Arduino code + demo guide
   → PPT member uses winners' templates → Submit → Winners uploaded to archive
```

## 4. Key Features

| Feature | Description |
|---|---|
| Idea repositories | Each idea is a repo-like entry with commits, branches (variants), and pull-request-style merges |
| Team workspace | Members, roles, idea list, comments, voting |
| AI Convergence Agent | Summarizes ideas, clusters similar ones, suggests a merged idea, lists pros/cons and feasibility |
| Template library | Problem–Solution–Impact–Tech–Roadmap decks, pitch templates, judging-criteria checklists |
| Winners' archive | Upload and tag winning PPTs for reference |
| Team codes | Leader creates a team, a code is generated, members join using the code |
| Arduino code helper | After the idea is final, the agent generates Arduino starter code, component list, wiring outline, and a demo guide |
| College-only access | Login restricted to college email / SSO; role-based permissions |

## 5. How the Convergence Agent Works

```
Member ideas (text)
      │
      ▼
 Parse & summarize each idea
      │
      ▼
 Cluster by theme / problem / tech (embeddings)
      │
      ▼
 Find overlaps + gaps + conflicts
      │
      ▼
 Propose 2–3 merged ideas  ──►  Team votes / edits  ──►  Final idea (merged commit)
```

The agent only suggests; the team decides. Every suggestion is stored in the idea's history.

## 6. Proposed Architecture (Beginner-Friendly)

The app has three simple parts: what the user sees, where data is stored, and the AI.

```
 ┌────────────────────┐       ┌──────────────────────────┐
 │  React website     │ ───►  │  Supabase (backend)      │
 │  (what users see)  │ ◄───  │  • Login (college email) │
 └────────────────────┘       │  • Database (teams,      │
           │                  │    ideas, versions)      │
           │                  │  • File storage (PPTs)   │
           ▼                  └──────────────────────────┘
 ┌────────────────────┐                    │
 │ Small server       │ ◄──────────────────┘
 │ function           │
 │ (keeps AI key      │ ───►  AI API (Claude) → merged ideas,
 │  secret)           │       pros/cons, Arduino code, demo guide
 └────────────────────┘
```

| Part | Tool | What it does | Why this choice |
|---|---|---|---|
| Frontend | **React + Vite** | Pages: login, team, ideas, AI results, templates | Most popular, lots of tutorials |
| Styling | Tailwind CSS (optional) | Makes the pages look good quickly | Less CSS to write |
| Login | **Supabase Auth** | Sign in; allow only college email domain | No need to build login yourself |
| Database | **Supabase (PostgreSQL)** | Stores teams, join codes, ideas, versions | Free tier, easy dashboard |
| File storage | **Supabase Storage** | Stores winners' PPTs and templates | Built in |
| AI | **Claude API** (called from a server function) | Groups ideas, pros/cons, Arduino code | One API for all AI tasks |
| Server function | **Supabase Edge Function** | Calls the AI safely so the API key is never exposed in the browser | Small code, no separate server |
| Hosting | **Vercel** or Netlify | Puts the website online | Free for students |

### How the AI part works (simple version)
1. The website sends all team ideas to the server function.
2. The function sends them to the AI with instructions such as: "Group similar ideas, say what is feasible, give pros and cons."
3. The AI replies; the website shows the result to the team.
4. For Arduino projects, the same flow asks the AI for starter code, components, wiring, and a demo guide.

No AI training is needed. You only write the instructions (prompts) and connect to the API.

### Team code (simple version)
When a leader creates a team, the app makes a random 6-character code and saves it in the database. A member enters the code and is added to that team if there is space.

### Suggested build order
1. Learn the React basics and make a login page with Supabase.
2. Create teams, join codes, and the member list.
3. Add idea submission and version history.
4. Add the AI idea analysis.
5. Add the Arduino code helper.
6. Add template and winners' PPT upload and download.

## 7. Data Model (draft)

- `User` (id, name, college_email, role)
- `Team` (id, name, hackathon, leader_id, max_members, join_code, members[])
- `ProjectPlan` (id, team_id, final_idea_id, arduino_code, components, demo_guide, ppt_owner_id)
- `Idea` (id, team_id, author_id, title, description, tags, status)
- `IdeaVersion` (id, idea_id, content, message, created_at, parent_version)
- `MergeProposal` (id, team_id, source_ideas[], agent_summary, votes)
- `Template` (id, name, file_url, category)
- `WinnerDeck` (id, hackathon, year, rank, theme, file_url, uploaded_by)

## 8. Access & Privacy

- Sign-in restricted to verified college accounts.
- Ideas are visible to the team by default; sharing with other teams is opt-in.
- Winners' archive visible to all college members.
- Admins can remove content; all uploads are logged.

## 9. Technology Readiness Level (TRL)

| TRL | Meaning | HackHub milestone | Status |
|---|---|---|---|
| 1 | Basic principles observed | Problem identified: idea loss, repeated PPT effort | Done |
| 2 | Concept formulated | Features, architecture, and agent flow defined (this README) | **Current** |
| 3 | Proof of concept | Prototype: idea submission + AI merge suggestion on sample data | Planned |
| 4 | Lab validation | Working MVP tested by one student team | Planned |
| 5 | Validation in relevant environment | Pilot with multiple teams in one hackathon, college login enabled | Planned |
| 6 | Prototype demonstrated in relevant environment | Full pilot: templates, winners' archive, versioning, feedback collected | Planned |
| 7 | System prototype in operational environment | Used across departments during real college events | Future |
| 8 | System complete and qualified | Stable, secured, admin tools finished | Future |
| 9 | Proven in operation | Adopted college-wide across semesters | Future |

## 10. Roadmap

**Phase 1 — Concept (TRL 2):** finalize README, wireframes, survey 10+ students on pain points.
**Phase 2 — Prototype (TRL 3–4):** idea submission, version history, simple AI merge suggestion, 3 PPT templates.
**Phase 3 — Pilot (TRL 5–6):** college login, team workspaces, winners' archive, run at one hackathon.
**Phase 4 — Rollout (TRL 7+):** admin dashboard, analytics, mentor reviews, college-wide launch.

## 11. Success Metrics

- Time taken for a team to finalize one idea (target: reduce by 50%)
- Number of ideas submitted and retained across hackathons
- Number of winning decks archived
- Teams using templates and reporting better preparation

## 12. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Idea leakage between teams | Private by default, opt-in sharing |
| AI suggests weak merges | Human vote and edit required; show reasoning |
| Low winner uploads | Mentors/coordinators upload after each event |
| Copyright of uploaded PPTs | Upload only with creators' consent |

## 13. Contributing

1. Fork the repo and create a branch: `feature/<name>`
2. Commit with clear messages
3. Open a pull request describing the change

## 14. Team

| Name | Role |
|---|---|
| _Add member_ | _Role_ |

## 15. License

To be decided (suggested: MIT for code; uploaded content remains owned by its authors).
