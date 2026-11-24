# Talking to her

Every word you say is turned into text on your own machine (faster-whisper), and every word she says is spoken
on your own machine (Kokoro or Piper). Three ways to talk:

| | How | When |
|---|---|---|
| **Typing** | the chat box | always |
| **Push-to-talk** | hold the microphone button, speak, let go | in a noisy room; no wake word needed |
| **Hands-free** | switch the open microphone on; start what you say with her name | across the room, or on a [speaker machine](Speaker-machines) |

Turn on the **speaker** button to hear her replies.

## Hands-free and the wake word

With hands-free on, she listens all the time but only answers speech that **starts with her name**
("Mira, …"). Everything else is ignored, so a conversation in the room or the TV doesn't reach her.

- **"Mira, play some jazz."** In one breath: the usual way.
- **"Mira." … "play some jazz."** Her name alone, then a pause: she **waves**, shows **"Yes?"**, and the
  next thing you say within **8 seconds** is the request, without her name again.
- **"Mira…" (up to 2 s) "…play some jazz."** She notices her name while you're still talking: the
  **music goes down at once** and she waits up to 2 seconds for the rest.

**Over loud music**, say *"Mira"*, pause a moment, then the request. The pause lets the music go down before
you get to the part that matters.

She doesn't say "Yes?" out loud, because she can't listen while she speaks.

## Two ways the wake word can work

**Settings → Voice & hands-free → When you say the wake word:**

- **Every time** (default): each request starts with her name.
- **Start a conversation:** her name opens a conversation; follow-ups need no name until you say the
  **sleep phrase** ("That will be all."), or after a stretch of silence (**Stop listening after**). She says
  her farewell and waves goodbye. The music stays down while the conversation is open.

A bartender's own wake word, sleep phrase and farewell (Studio → Voice) override the global ones.

## Interrupting her

By default she doesn't listen while she speaks, so she never answers her own voice. To talk over her:

- use **push-to-talk**, which always cuts her off; or
- turn on **Let me interrupt her while she speaks** (Settings), only with headphones or an echo-cancelling
  microphone. On Linux, `scripts/setup-aec.sh --persist` creates one (`aec_source`); play through
  `aec_sink` as well, or there's nothing to cancel against.

## How she speaks

Replies are written for the ear: plain spoken sentences, numbers as words, no lists or tables, no "anything
else?" tacked on. She starts speaking after the first sentence arrives, not when the whole reply is done.

Each bartender has a voice (54 Kokoro voices, plus any Piper voices you add) and a pace. Try them in the
Studio's Voice section.

## Settings that matter

**Settings → Voice & hands-free:**

| Setting | What it does |
|---|---|
| Wake word / phrase | The name she answers to (blank = always listen: not recommended) |
| Mic sensitivity | Lower picks up quieter speech, and more noise |
| End-of-speech silence | How long a pause ends your turn (on a speaker machine, a smarter speech detector decides this) |
| Microphone | Which input to use |
| On shift on the desktop | Who appears in the corner of the screen |
