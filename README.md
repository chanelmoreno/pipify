# Promptly

Promptly helps people track their goals and wins at work, openly and on their own terms. Later, companies will be able to use it with their teams.

## Where we are today

- A website built with plain HTML, CSS and JavaScript.
- It logs accomplishments, shows them on a monthly timeline, tracks job applications and drafts emails.
- Information is saved only in your own browser. There are no accounts, and nothing syncs between devices.
- Goals and sharing are not built yet.

## Recommended tools

| Part | In plain words | Our choice |
|---|---|---|
| Frontend | What you see and click | **Next.js** (built on React), written in TypeScript |
| Backend | The behind-the-scenes rules | **Next.js** server code with **Supabase** |
| Database | Where information is kept | **PostgreSQL**, provided by Supabase |
| Logins and file uploads | Accounts and images | **Supabase** |
| Hosting | Where the website lives | **Vercel** |

This is a recommendation for our situation. No single choice is best for every project.

### Why Next.js
- One project and one language cover both the screens and the server, which suits a small team.
- It is widely used, so help and examples are easy to find.
- Screens can be built as reusable pieces.

### Why PostgreSQL
- Our information is connected: people have goals, goals have updates, and goals are shared with managers. This kind of database is designed for connected records.
- It can enforce who is allowed to see each record (called "row level security"). This is central to our privacy promise.
- It is a long-established, free and open-source database, so we are less tied to one company.

### Why Supabase
- It gives us the database, logins and file storage together, so there is less to build ourselves.
- It offers a Sydney location for storing data.

### What else we could use

| Option | Why it is not our first choice |
|---|---|
| Firebase | Quick to start, but its main databases are less suited to connected records |
| Our own server (for example Node.js or Django) | More control, but much more to build and look after |
| Staying with plain HTML and browser storage | Fine for one person, but cannot support accounts or sharing safely |

### Cost (checked December 2026, in US dollars)
- **Supabase:** free to start, with a 500 MB database. Free projects pause after a week without activity and have no backups. The paid plan starts at $25 a month.
- **Vercel:** the free plan is meant for personal, non-commercial projects. Expect to pay (from $20 per user a month) once we offer Promptly to companies.

Prices change, so check [Supabase pricing](https://supabase.com/pricing) and [Vercel's plans](https://vercel.com/docs/plans/hobby) before deciding.

## Our privacy promises

These are design goals for the version with accounts.

1. Personal goals are private unless the owner shares them.
2. Sharing is for a chosen goal and a chosen person, and can be stopped.
3. Job search information can never be shared.
4. Assigned goals are clearly labelled, and the manager who assigned them can see their progress.
5. Employees can see who has viewed what they shared.

## Data models

A "data model" is a list of the things we store. The detailed version is in [`docs/data-model.js`](docs/data-model.js). It is a plan: the app does not use it yet.

| Name | What it is | Stage |
|---|---|---|
| Entry | Something you accomplished | In the app now, to be updated |
| Evidence | A link or image supporting an entry | In the app now, to be updated |
| Job | A job you are interested in or applying for | In the app now, to be updated |
| Settings | Theme, background and year | In the app now, to be updated |
| User | A person using Promptly | Partly in the app (name and job description) |
| Goal | Something you are working towards | Planned |
| CheckIn | A progress update on a goal | Planned |
| Organisation | A company | Later |
| Membership | A person's place in a company, including their manager | Later |
| Share | Permission for one person to see one goal | Later |
| Comment | Feedback on a shared goal | Later |
| AccessLog | A record of who viewed a shared goal | Later |

**How they connect:** a User has Goals, Entries and Jobs. A Goal has CheckIns, and Entries can support it. An Organisation has Memberships. A Share lets someone else see a Goal.

**Keeping this up to date:** when you add or change something we store, update `docs/data-model.js` and the table above in the same change.

## Build order

1. Add goals and check-ins to the current app.
2. Move to Next.js and Supabase, and add logins.
3. Add optional sharing and comments.
4. Add company accounts.
5. Let managers assign goals.

## Still to decide

- Who keeps an assigned goal when someone leaves a company?
- Can a company require sharing? Our suggestion: not for personal goals.
- What privacy and workplace law advice do we need before a company uses Promptly?
