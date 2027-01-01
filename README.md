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

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Your Goldfish. What: A shared memory for two. Save an idea or a link, both vote, and it becomes a plan and later a memory on a timeline. Why: “We should do that sometime.” And then both forget it, like a goldfish. How: 1. Save an idea. You paste a link to a café. The server opens it and finds its name and picture. 2. Your partner sees it at once. This is the other phone. It appears there without a reload, with two buttons. 3. Two votes make a plan. Yes and yes, and it moves up as a plan. One no, and it stays an idea."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. A couple whose ideas for the weekend are lost in a chat. Two friends in different cities who collect places for the next visit. Two people who never agree because nothing becomes a plan until both say yes."></picture>

## How it works

An idea becomes a plan only when both of you say yes.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Your Goldfish works: Connect two, then Save an idea, then Reads the link, then Keeps it, then Your partner sees it, then Two votes, then It is a plan, then It is a memory. One example, A link to a café: 1. One sends the code K7MPQ2XW, the other types it in, and the first one says yes. 2. You paste a link to a café. 3. The server opens it and finds the name and a picture. After 8 seconds it stops trying. 4. The idea is saved, with the first vote: your yes. 5. It appears on the other phone by itself. 6. The second vote: yes. 7. Now it is a plan, at the top of both lists. 8. After the visit it moves to the timeline."></picture>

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

<details><summary>Why it is built this way, and what happens when something goes wrong</summary>

**What was chosen, and what it costs**

- **A code in your email** instead of a password: there is no password to forget or to steal. *The price:* Without your email you do not get in.
- **A code and then a yes** instead of connecting at once: somebody who guesses a code should not end up in your list. *The price:* One more tap before you can start.
- **Supabase** instead of my own database server: sign-in, database and live updates come from one place. *The price:* The app is tied to it.
- **Showing your chat message at once** instead of waiting for the server: a chat that waits feels broken. *The price:* If sending fails, the message has to disappear again.

**When something goes wrong**

- **A link is slow or has no picture.** After 8 seconds it saves the idea with a plain title and a stand-in picture. [`preview.js`](server/api/preview.js)
- **A chat message cannot be sent.** It is taken off the screen again, so nobody believes it arrived. [`useChat.js`](frontend/src/features/chat/useChat.js)
- **Somebody uses a code that is not theirs.** Nothing is connected until the owner of the code says yes. [`invites.js`](server/api/invites.js)

**Tests.** One test file, for the link preview. The rest was checked by hand.

**Limits.** It is for exactly two people. If both vote in the same second, one vote can overwrite the other. A single database step would fix that. It needs a connection. There is no offline mode.

**One request, followed step by step through the code.** [Your Goldfish with the lid off](https://the-saksham-world.vercel.app/how/#your-goldfish)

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
