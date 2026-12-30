<img src=".github/banner.webp" alt="Your Goldfish: a shared memory for two people" width="100%">

# Your Goldfish

**For two people who keep saying "we should do that sometime" and then forget.** Save the idea once, vote on it together, and it becomes a plan and later a memory.

**[Open the app](https://your-goldfish.vercel.app)** (you sign in with a code sent to your email, no password)

## What it does

- **Two people, one list.** You get an 8-letter code. Your partner types it in and your accounts are connected.
- **Save an idea from anywhere.** Paste a link and it is saved with its title and picture. YouTube and Instagram links get their own preview.
- **Vote together.** Every new idea asks the other person for a yes or no before it becomes a plan.
- **Find a place.** Search for a café or a restaurant and add it to the list.
- **A timeline of what you did.** Finished plans stay as memories, with photos.
- **Chat and notifications**, so the plan does not get lost in another app.
- **No idea tonight?** The generator spins and picks a date for you.

## How it works

An idea becomes a plan only when both of you say yes.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Your Goldfish works: Connect two, then Save an idea, then Reads the link, then Keeps it, then Your partner sees it, then Two votes, then It is a plan, then It is a memory"></picture></a>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Connect two.** Sign in by email, then swap an 8-letter code. <sub>server</sub> [`invites.js`](server/api/invites.js)
2. **Save an idea.** A thought, a place or a link. <sub>you</sub> [`AddIdea.jsx`](frontend/src/pages/AddIdea.jsx)
3. **Reads the link.** Finds its title and picture. <sub>server</sub> [`preview.js`](server/api/preview.js)
4. **Keeps it.** Supabase, a Postgres database. <sub>data</sub> [`ideas.js`](server/api/ideas.js)
5. **Your partner sees it.** Live, without a reload. <sub>Partner</sub> [`useIdeas.js`](frontend/src/features/ideas/useIdeas.js)
6. **Two votes.** Yes and yes, or it stays an idea. <sub>check</sub> [`ideas.js`](server/api/ideas.js)
7. **It is a plan.** Both said yes: top of your list. <sub>screen</sub> [`Home.jsx`](frontend/src/pages/Home.jsx)
8. **It is a memory.** Done, and kept on a timeline. <sub>data</sub> [`timeline.js`](server/api/timeline.js)

</details>

## How it is built

| Part | Tools |
|---|---|
| Screens | React, Vite, Tailwind CSS, React Router |
| Server | Node.js functions on Vercel (`server/api`), one file per job |
| Data and sign-in | Supabase (Postgres and email codes) |
| Places | Google Places or Foursquare, whichever key is set |

[DEPLOYMENT.md](DEPLOYMENT.md) explains how the parts fit together online.

## Run it on your computer

You need Node.js 18 or newer and a free [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/sakshamXcode/your-goldfish.git
cd your-goldfish
cp frontend/.env.example frontend/.env   # fill in the Supabase address and public key
cp server/.env.example server/.env       # fill in the server keys
cd server
npm install
node dev-server.js                         # the server, on port 3001
```

Then, in a second window, from the main folder:

```bash
cd frontend
npm install
npm run dev
```

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
