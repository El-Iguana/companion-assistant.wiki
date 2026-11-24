<p align="center"><img src="https://raw.githubusercontent.com/wiki/El-Iguana/companion-assistant/images/mira.png" alt="Mira, Cantinero's example bartender: a 3D avatar with short red hair and grey eyes, in a black top" width="300"></p>

<p align="center"><i>Pull up a stool. What'll it be?</i></p>

# Cantinero

**Cantinero** is a self-hosted voice assistant that runs entirely on your own machines. You talk to it, it
talks back, and it has a face: a 3D avatar in the corner of your desktop or in the browser. No cloud service
hears you, and your conversations and memories are plain files on your own disk.

Each assistant is a **bartender** on **the Staff**: a character card with a name, a personality, a voice, a 3D
avatar and a **Menu** of things it can do. Every new library starts with one, **Mira** (pictured), who answers
to her name, plays your music and remembers what you tell her.

> **Alpha.** Cantinero works day to day, but it is early software: expect rough edges and changes between
> releases. Bug reports are welcome in [Issues](https://github.com/El-Iguana/companion-assistant/issues).

## What it does

- **Talk, hands-free.** Say "Mira", then what you want. She hears you over music, turns the music down
  while you speak, and answers out loud with lip-synced speech.
- **A face.** A VRM avatar that blinks, breathes, gestures, strikes poses and shows how she feels about what
  she is saying.
- **Music by voice** with the optional [Orpheus](Music-with-Orpheus) media server: "play some Neil Young",
  "next", "stop", "what's playing?", most of them in about a second.
- **Quick answers** to everyday questions ("what time is it?", "when is Thanksgiving?") without waiting for
  the language model.
- **Memory** of standing orders ("call me Sir"), facts about you, and where things stand, per bartender,
  which you can read and edit.
- **Speaker machines.** The assistant's brain runs on one computer; a desktop with speakers and a microphone
  becomes a *resident* that listens, speaks and plays the music.

## Start here

| | |
|---|---|
| [Installing](Installing) | Get Cantinero and a language model running |
| [Meet Mira](Meet-Mira) | The bartender every library starts with |
| [Talking to her](Talking-to-her) | Push-to-talk, hands-free, the wake word, tips |
| [Everyday questions](Everyday-questions) | What she answers instantly |
| [Music with Orpheus](Music-with-Orpheus) | The DJ, and the optional media server |
| [The Staff and the Studio](The-Staff-and-the-Studio) | Make and edit bartenders: voice, tone, avatar, Menu |
| [Memory](Memory) | What she remembers, and how to curate it |
| [Speaker machines](Speaker-machines) | Her in the corner of your desktop, the launcher, the music player |
| [Troubleshooting](Troubleshooting) | When she doesn't hear, answer or play |

## How it fits together

| Part | What it is |
|---|---|
| **Cantinero** (this project) | The app: chats, bartenders, memory, speech in and out, the avatar. A container on port 7867 |
| **KoboldCPP** | The language model that writes her replies. Its one required backend |
| **Fortuna** (optional, from [AI Ecosystem](https://github.com/JotunheimPress/ai_ecosystem)) | Fast decisions in about 0.2 s: music requests, quick answers, her expressions |
| **Orpheus** (optional) | Your music library, for the DJ |

Cantinero is [MIT-licensed](https://github.com/El-Iguana/companion-assistant/blob/master/LICENSE). Mira's
avatar, Pix, is © 2026 El-Iguana and may be redistributed, modified and used commercially.
