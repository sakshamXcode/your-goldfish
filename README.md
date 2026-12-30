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
