# Koto

A notice board for communities. Members can post announcements, ask each other
for help, and report lost and found items.

A community is whatever group shares the board: an apartment block, a street, a
co-working space, a club. Each one gets its own board at its own URL, and no
community can see another's notices.

Detailed documentation, one page per area (architecture, data model, routes,
authentication, tenancy, notices, UI, development), is in [`docs/`](docs/README.md).

## Status

In development. Multi-tenant: each community is a separate tenant. Notices are
stored in PostgreSQL, posting works end to end, and each community has its own
URL.

Implemented:

- Sign up, sign in and sign out at `/signup` and `/login`
- Community index at `/`, listing only the communities you belong to
- Community home page at `/community/[slug]` with the latest notices, open help
  requests and community info
- Notice board at `/community/[slug]/feed`
- New notice form at `/community/[slug]/new` that validates and saves
- Reads and writes are scoped to one community, and only its members can see or
  post to it. An unknown slug and a community you are not a member of both return
  404
- Notices are posted under the signed-in user's name
- Community name, member count and the "Good to know" rows are loaded from the
  database per community
- Responsive shell: a sidebar from 768px up, bottom tabs below it
- Create a community at `/communities/new`; you become its admin
- Join through a community's link or QR code (`/join/<code>`), or paste the
  link at `/communities/join`. An admin approves each request
- Admin page at `/community/[slug]/admin`: join link and QR code, join
  requests, members and their roles, removing members
- Leave a community from its home page. A community always keeps an admin

Not implemented:

- Email verification, password reset and rate limiting on sign-in
- Admins removing other users' notices
- Comments (the "Comment" buttons have no function)

## Tech

Next.js 15 with the App Router, React 19, TypeScript and Tailwind CSS v4. Icons are
from lucide-react. Colours are CSS variables in `src/globals.css`. Light mode only.

The data layer is Prisma 7 on PostgreSQL. Prisma 7 generates its client into
`src/generated/prisma` (gitignored) and connects through the `@prisma/adapter-pg`
driver adapter, so `src/lib/db.ts` builds the client with an adapter rather than a
connection string only. The datasource URL is read in `prisma.config.ts`, not in
`schema.prisma`.

### Authentication

Custom implementation, no auth library. Three modules:

- `src/lib/password.ts` hashes passwords with scrypt from Node's standard
  library. The hash string carries its own salt and parameters.
- `src/lib/session.ts` keeps sessions in the database. The browser's cookie
  holds a random token and the `Session` row holds its SHA-256 hash, so database
  access alone does not allow signing in. Signing out deletes the row.
- `src/lib/auth.ts` has `getCurrentUser()` (cached per request) and
  `requireUser()`, which redirects to `/login`.

Authentication identifies the user; a `Membership` row defines which communities
the user can access. `getCommunityForMember(slug)` in `src/lib/community.ts` checks
both and is used by all pages and actions to resolve a community. Each page and
action calls it separately, because Next.js renders a layout and its page
independently. Admin pages and actions use `getCommunityForAdmin(slug)`, which
treats a regular member as a non-member.

There is no `middleware.ts`. Access checks are done per page and per action only.

Reads go through `src/lib/` from server components. Writes go through server
actions (`actions.ts` next to the page that uses them). Each action checks the
caller and validates its input before accessing the database, since server
actions are public endpoints.

### The tenant boundary

`Community` is the tenant. Every row that belongs to a community has a
`communityId`, and data must not be visible across communities. Isolation is
enforced in the code structure:

- `getNotices(communityId)` takes the id as a required parameter, so omitting it
  is a type error. Pages use this instead of `prisma.notice` directly.
- `createNotice` takes a **slug** and looks up the community on the server. The
  client cannot pass a community id directly.
- Deleting a community cascades to its notices and info rows.
- Membership is checked on every read and write through
  `getCommunityForMember`. Changing the slug in the URL returns 404.

The database itself does not enforce isolation. Postgres row-level security is
not implemented.

## Running it

You need PostgreSQL running locally. On macOS:

```bash
brew install postgresql@18
brew services start postgresql@18
createdb koto
```

Then:

```bash
git clone https://github.com/makinenvilma/neighbour-help.git
cd neighbour-help
npm install
cp .env.example .env       # then check DATABASE_URL matches your setup
npx prisma migrate dev     # creates the tables
npx prisma db seed         # adds an example community, members and notices
npm run dev
```

Open http://localhost:3000 and sign in as `mary@maple-street.example` with the
password `maple-street`. All seeded members use this password.
`maintenance@maple-street.example` is the community admin.

`DATABASE_URL` is the only environment variable. A local Homebrew Postgres has no
password and a superuser named after the macOS account:

```
DATABASE_URL="postgresql://<your-username>@localhost:5432/koto?schema=public"
```

Useful commands:

```bash
npx prisma studio      # browse and edit the data in a browser
npx prisma migrate dev # after editing schema.prisma
npx prisma generate    # regenerate the client
```

After schema changes: `prisma migrate dev` does not always regenerate the client,
so run `prisma generate` afterwards, and restart the dev server, which keeps the
old client in memory.

## Layout of the code

```
prisma/
  schema.prisma            Community, CommunityInfo, Notice, User, Session, Membership, JoinRequest
  migrations/              generated SQL, committed
  seed.ts                  one community, its members and example notices
prisma.config.ts           schema path, migrations path, seed command, datasource URL
src/
  app/
    layout.tsx             sidebar + main content wrapper
    page.tsx               your communities
    (auth)/                /login and /signup, their layout and server actions
    community/[slug]/
      page.tsx             community home
      feed/page.tsx        notice board
      notice/[id]/page.tsx one notice
      new/page.tsx         server component, resolves the community
      new/NewNoticeForm.tsx the form itself, a client component
      new/actions.ts       createNotice server action
      actions.ts           leaveCommunity
      admin/               join link + QR, join requests, members (admins only)
    communities/
      new/                 create a community
      join/                paste a join link or code
    join/[code]/           where join links and QR codes lead
  components/
    AppShell.tsx           sidebar + main column, picks the nav for the width
    Sidebar.tsx            desktop sidebar, hidden below md
    BottomTabs.tsx         mobile tab bar, hidden from md up
    NavLinks.tsx           the sidebar's links
    MobileTopBar.tsx       mobile top bar: community switcher and account menu
    CommunitySwitcher.tsx  mobile menu for moving between your communities
    AccountMenu.tsx        mobile menu with the signed-in user and sign out
    SignOutButton.tsx      sign-out form, used by the sidebar and account menu
    ConfirmButton.tsx      submit button that asks "are you sure?" first
  lib/
    db.ts                  Prisma client singleton
    auth.ts                getCurrentUser, requireUser
    session.ts             database sessions and the session cookie
    password.ts            scrypt password hashing
    community.ts           community lookups, the membership and admin checks,
                           members, the admin-change lock
    join.ts                join code lookups and join requests
    queries.ts             read queries, all scoped by communityId
    notices.ts             category labels, badge styles, date formatting
  generated/prisma         generated Prisma client (gitignored)
  globals.css              colour variables
```

## Next up

1. Rate limiting on sign-in, email verification and password reset
2. Clean results instead of 500s for unauthorised action calls
3. Admins removing notices
4. Postgres row-level security for tenant isolation at the database level
5. Comments
6. Next.js 16 and the ESLint CLI in place of `next lint`
