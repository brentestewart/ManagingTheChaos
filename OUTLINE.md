# Managing the Chaos: The Work Behind the Work

KC .NET User Group, Tuesday 2026-12-08, 6:00 PM, Quest Analytics (Overland Park).
Co-presented with Duane Newman. This outline is Brent's half: the notes repo
and the dashboard. Who goes first, and the handoffs, are decided on the night.

Hook from the event listing: "We use AI, and not just to write code."

Stage setup: the phone is for voice capture only (not mirrored); the laptop is
connected and projected.

## 1. Opener

- Ask the laptop: "What size furnace filter do I need?" Claude answers from the
  reviewed `furnace-filter-size` note in the library.
- Handoff from Duane and the exact opening line: ad-libbed.

## 2. The problem

- Story (ad-libbed, not on a slide): changing how the home server's SSL certs
  renew, and having to dig through the old server to remember how it was set up.
- You figure something out once, and then lose it.
- Notes apps didn't fix it. Capture was never the problem; finding things again
  and keeping them current was.
- Every AI chat starts from zero, so you keep re-explaining your setup. A
  contributing reason, not the main one.
- The developer irony: we'd never run a codebase with no search and stale docs,
  yet that's how we run our own setups.
- Bridge: a place where the "how is this set up" answer lives.

## 3. The notes repo

A showcase of what was built, not a tutorial.

1. Plain markdown in a private git repo, also an Obsidian vault. No app, no
   lock-in; git gives history and sync.
2. How the opener worked: the furnace filter note and its line in `index.md`.
   Claude reads the index and matches the question to the note by meaning.
   Briefings: most notes answer one question; a few, like the home network, are
   the whole picture of a topic, loaded before a conversation starts.
3. How it's organized: library (reviewed, lasting), inbox (captures awaiting
   review), short-term (reference numbers and temporary state, with expiry dates).
4. How every Claude is pointed at the repo's rules:
   - Laptop: the global `~/.claude/CLAUDE.md` says where the notes are and when
     to check them.
   - Repo: its own `CLAUDE.md` and the `notes` skill define the rules (read the
     index first, where captures go, no credentials).
   - Phone and claude.ai: the GitHub connector plus the notes skill.
   - Dashboard: the review reads the same rules files from the repo.
   - The point: change a rule once and every surface follows it.
5. Three ways to capture (talking point, no demo): voice; the end of a working
   session ("add this procedure to my notes", the main path); documents.
6. Live capture: the living room paint color, said to the phone. "It's in my
   inbox. We'll come back to it."

## 4. The dashboard

1. What it is: a private claude.ai page built entirely by talking to Claude. It
   uses connectors (Outlook, Google Calendar, GitHub), stores a little data, and
   has Claude built in. No server or hosting.
2. Today tour: clock and weather over a photo backdrop, three merged calendars,
   today's reminders. Modeled on the Home Assistant wallboard.
3. The paint review, when the tour reaches the Notes inbox chip: Review, the
   proposal, Approve, and the note is in the library. Then ask the laptop about
   it as the callback.
4. It keeps the notes honest: short-term expiry countdowns and the inbox count.
5. Chores that run themselves: the scheduled spam cleanup moves cold pitches to
   Spam Review, never deletes, and learns from what gets restored.
6. Bridging things with no API: Apple Reminders and Home Assistant reach the
   page through GitHub and a script on the Mac.
7. The Ask bar: "Add a reminder to…", following the same notes rules.

Before the talk: check the calendars and other on-screen content for anything
that shouldn't be projected.

## 5. What isn't working, and what's next

Not working yet:
- Remembering to use it at the right moment. The biggest one.
- The Mac is a dependency: Reminders and weather only sync while it's awake.
- Optional: rough edges from building with AI (the first "Delete instead"
  button didn't delete).

Next:
- Video tutorials: videos in cheap storage (Azure Blob), each with a searchable
  note (description, summary, timestamps, link) generated from a whisper.cpp
  transcript.

## 6. Takeaways

1. Point your developer habits at your own life.
2. Don't store your knowledge in someone else's app. Keep it in something you
   own and manage.
3. Make it easy enough that you'll actually use it.

Handoff: ad-libbed.

## Prep checklist

- [x] Delete the 24×24×24 test capture.
- [x] Capture the real furnace filter size and approve it into the library.
- [ ] Rehearse the opener question on the laptop.
- [ ] Check calendars and other dashboard content for anything not to project.
- [ ] Decide on a backup if voice or venue wifi fails.
