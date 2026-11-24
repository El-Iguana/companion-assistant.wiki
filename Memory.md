# Memory

Each bartender keeps a memory of you, per persona, in three kinds:

| Kind | What it is | Example |
|---|---|---|
| **Standing orders** | Instructions she **obeys**, always first in her prompt | "Address me as Sir." "Keep answers short." |
| **Facts** | Things she knows about you and your setup | "Takes coffee black." "Has a cat named Tofu." |
| **Where things stand** | Short notes on what's in progress, rewritten as things move on | "Planning the trip to Lisbon; flights booked." |

## How it fills up

- **When a conversation ends,** she reads it back and keeps what's worth keeping: when you leave the chat,
  start a new one, end a hands-free conversation, close the window, or after five minutes of quiet.
- **As a long chat grows,** older messages are folded into memory and leave the prompt, so the conversation
  can go on without slowing down.
- **On request,** with **Memory** on her Menu: *"remember that…"*, *"forget…"*, *"what do you remember about
  me?"*.

Only what **you** said is turned into standing orders and facts; her own words never are. Small talk is
skipped.

## Curating it

Open a chat's **⋮ → Memory…** to see and edit everything: change an entry, delete one, add your own. Entries
she added herself are marked **AUTO**. This chat's **pinned facts** live there too.

**Settings → Memory** controls the fold: how many messages before folding, how many recent ones stay word for
word, and whether she adds entries automatically (and how many per conversation).

## Where it lives

In your own library, as plain JSON (`data/u/<you>/assistant/`). Deleting a bartender or a persona deletes
the memories that belong to that pair.
