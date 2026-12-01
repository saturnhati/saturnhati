# Hi, I'm Satu <img src="./assets/gengar-gen2-anim.gif" width="56" alt="Gengar">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Web Components](https://img.shields.io/badge/Web%20Components-FF9900?style=flat-square&logo=webcomponentsdotorg&logoColor=white)
![Design Systems](https://img.shields.io/badge/Design%20Systems-8B5CF6?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)

Software engineer in Turin, 3–4 years in. My heart lives in the frontend: React interfaces,
component libraries, design systems — and the part where a browser does something you didn't
expect and you get to find out why.

Off the clock I make things with my hands: thread, linocut, beads, pixels. Turns out a lot of
it ends up here as code. This page is the honest version of that — what I'm good at, what I'm
still learning, and what I build for fun.

---

## What I'm good at ✨

1. **Interfaces people actually use.** Data-heavy screens in React + TypeScript: forms,
   filters, tables, calendars, drag and drop — the parts where a wrong layout costs someone
   five minutes of their day.
2. **Design systems.** Component libraries shipped as web components and packaged for several
   frameworks, which is the place where "it looks fine" stops being a valid answer.
3. **Making it feel finished.** The unglamorous wiring around a feature — auth, notifications,
   error reporting, empty states, the loading spinner nobody asks for.
4. **Reading other people's code.** Most of my work lives in codebases I didn't write, so I've
   gotten good at finding the one file that matters.
5. **Automating my own life.** A bot for the group chat, a bot for the fridge, a bot that watches
   my server. If I have to do something twice, I start thinking about a cron job.

---

## Skills, honestly

No levels, no percentages. Just three buckets, sorted by how brave I'd feel if you asked me
to do it tomorrow.

**Comfortable — I'd take this on without a manual**

- React + TypeScript, hooks, component architecture
- Design systems and web components, including packaging for other frameworks
- CSS, theming, layout, the small details that make an interface feel calm
- Vite and build tooling, monorepos, keeping a repo tidy
- Data-heavy UI: forms, tables, filters, calendars, drag and drop
- The browser's awkward corners: storage, service workers, PWAs, offline
- Small Node + TypeScript services and Telegram bots, with the storage and cron that keep them
  alive

**Getting there — I do it, I'm still learning to do it well**

- **Testing.** I write tests and I believe in them, but I'm still learning the difference
  between a test that exists and a test worth keeping. (I'm in the "tests are non-negotiable"
  camp, for what it's worth.)
- **Accessibility.** Past the automated checks, into the part where you have to actually think
  about a keyboard and a screen reader.
- **Backend.** I can work in a NestJS service, add an endpoint, follow the existing patterns
  and not break anything. Designing one from scratch is a different sport.

**Honestly at the beginning**

- **Databases.** Prisma is the edge of what I know. Queries make sense to me; data modelling,
  indexes and SQL as a language still feel like someone else's house.
- **DevOps.** I run my own VPS: systemd units, deploy scripts, a `journalctl` habit and a bot
  that pokes the services when I'm not looking. Hobby-scale operations, though — a CI pipeline
  I can read and fix, one I'd have to design.

---

## Things I build for fun 🧩

**[K-Claims](https://app.kclaims.saturnhati.com/?demo=1)** — the one I care about most. A PWA for
K-pop claims and photocards: what I claimed, from which group order manager, for which member,
what I paid (item, EMS, customs, domestic shipping), what I still owe, and where the parcel is.
Notion is the source of truth and the app is just the interface: dashboard by year and month,
filters by group, comeback, shop and member, three views, quick edit, a trash bin that actually
restores things, CSV and JSON backups, fourteen themes, IT/EN, offline use, and a photocard
template editor that composes Instagram-sized cards and exports them as JPEG. TypeScript, the
Notion API: either a static client that keeps the token in your browser, or a self-hosted server
behind one password. **· [Try the demo →](https://app.kclaims.saturnhati.com/?demo=1) · [Source →](https://github.com/saturnhati/k-claims-app)**

**A small family of Telegram bots.** Most of my life happens in a group chat, so most of my
automation does too — Node, TypeScript, grammY, long polling, JSON or SQLite, running as systemd
units on a VPS I administer myself:

- **New Drops** — keeps the "new drops" message in the group topic current: a guided five-step
  flow to add a release, and a clean announcement pinned at dawn and unpinned at midnight.
- **K-Birthdays** — idol birthdays plus the birthdays of the group's own members, with
  reminders and pins.
- **Debt Bot** — who owes what after a group order: the debtor signals a payment, the creditor
  confirms it, nobody argues.
- **Second Brain** — notes, links, voice messages and images, with instant full-text search and
  a daily digest.
- **VPS Bot** — uptime, load, RAM, disk, service status and logs, plus guided
  restart/deploy/backup behind a confirmation step. It's how I fix a server from my phone, and
  why I usually know something is down before anyone else does.
- **T.O.R.E.** — the fridge and pantry bot, which remembers when you open something, suggests
  recipes before food goes bad, and speaks like a dystopian government agency, because an
  inventory system deserves gravitas. **· [repo →](https://github.com/saturnhati/tore-bot)**

**Browser toys.**

- **Casegrid** — an editor and player for murder-mystery logic puzzles: rooms, walls, doors,
  objects, suspects, clues, a play mode, undo. Vanilla JS, zero dependencies, no build step,
  offline PWA. The project where I stopped reaching for a framework and remembered how much I
  like the DOM. **· [Play it →](https://casegrid.saturnhati.com/)**
- **K-Puzzle** — a jigsaw you play with K-pop photos, where the pieces have real interlocking
  cuts carved out of SVG masks. **· [Play it →](https://k-puzzle.vercel.app/)**
- **Pixel Chores** — household chores that look like a Game Boy, with streaks and a cat that
  judges your consistency. **· [Play it →](https://saturnhati.github.io/pixel-chores/)**
- **Jumping Frog** — you click the frog. It jumps. A counter goes up. **· [Play it →](https://jumping-frog.vercel.app/)**
- **Hama Editor** — a pattern editor for Hama beads: templates, a custom palette, and
  image-to-grid conversion. Electron and canvas, still in the lab.
- **TV Tracker** — series, watched episodes and where I left off, on TMDb data. React on one
  side, a small NestJS API and SQLite on the other: the first project where the backend was
  mine too.
- **Pixel Editor** — pen, eraser, bucket fill, palette, save and load on a grid canvas.
  Electron for the desktop shell, a PWA manifest for the browser. Still being rebuilt, which is
  the fun part.

**The archaeology section** — Angular katas, a Pokédex built on PokéAPI, weekly projects from
when I was learning. I keep them public on purpose: they're the receipts of how I got here,
and deleting them would feel like lying.

---

## Off the clock 🌿

**Reading.** Dystopian fiction and science fiction, mostly — the kind of books where the
technology is a character and the politics is the plot. (Yes, T.O.R.E. is a symptom.)

**K-pop.** The music, and the whole world around it: the production, the choreography, the
fandom machinery. It's an industry that runs on interfaces, which is probably why it fits.

**Making things.** Crochet, knitting, bead bracelets and charms, keychains, linocut prints,
screen printing, digital drawing, sometimes pixel art, acrylic on canvas. I tried 3D modelling
too. Computers are the only craft where undo works, and honestly that's why I keep a bench
full of the other ones.

**Games.** Grim Fandango and Stardew Valley are the two I keep coming back to — one for the
writing, one for the loop. Pixel art was my first way in.

---

## Where I want to grow 🌱

- **Databases, properly.** Not "enough Prisma to get by" — actual SQL, data modelling, and the
  understanding of why a query is slow. It's the biggest hole in my map and I can feel it.
- **A real accessibility instinct.** Not bolted on at the end, not just axe in CI: the habit of
  building it in from the first commit.
- **Tests I'm proud of.** I want to write fewer, better ones and trust them more.
- **A small game.** Even one. Pixel art, a tight loop, something playable at the end — it would
  close the circle between the crafts I do with my hands and the ones I do with a keyboard.
