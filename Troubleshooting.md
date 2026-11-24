# Troubleshooting

More in [INSTALL.md §9](https://github.com/El-Iguana/companion-assistant/blob/master/INSTALL.md#9-troubleshooting).

## She doesn't hear me

- **The microphone needs a secure page.** Voice works at `http://127.0.0.1:7867` on the computer running
  Cantinero, and at `https://…:7868` elsewhere after trusting its certificate once
  ([Installing](Installing#using-it-from-other-devices)). The microphone messages say so.
- **Hands-free answers only her name first.** "Mira, …". Check the wake word in Settings or in the
  bartender's Studio → Voice.
- **Over music:** say "Mira", pause, then the request ([why](Talking-to-her#hands-free-and-the-wake-word)).
- **Pick the right microphone** in Settings → Voice & hands-free → Microphone.
- **On a speaker machine,** what she heard is in its log, which shows each transcript and what was sent:
  `journalctl --user -u cantinero-shell | grep "\[mic\]"`.

## She answers herself, or the room

- She is deaf while she speaks unless **Let me interrupt her** is on. Turn it off, or use headphones or an
  echo-cancelling microphone with *both* `aec_source` and `aec_sink`.
- A transcript that is mostly her own recent words is thrown away; twice in a row turns interrupting off, with
  a message.

## She doesn't answer, or answers slowly

- **The top bar shows KoboldCPP offline:** start it, or check `KOBOLD_URL`. `docker compose exec
  companion-assistant python3 manage.py backends` checks it from inside the container.
- **About 20 s for an ordinary question** is the language model's speed on a typical GPU. Music requests and
  [everyday questions](Everyday-questions) skip it.
- **Turn on "Disable model thinking"** (Settings → Model) with a thinking model, for faster replies.

## Music doesn't play

- **"I'm not connected to the music server"**: say "connect the music" and approve the code in Orpheus.
- **"The music player isn't on"**: on a speaker machine, start Cantinero (Meta+C); the player runs inside it.
- **It plays somewhere else**: pick the default player in **Settings → Music**. A request spoken at a speaker
  machine always plays there.
- **Slow (20 s) instead of 1 s**: Fortuna isn't reachable; music requests then go through the model.

## The avatar doesn't show

- Pick a model in Studio → 3D avatar; without one she shows her portrait.
- After importing, read the audit: a model with problems is listed but may not animate.
- On a speaker machine, a blank window right after start means the local service is still starting: she
  retries every few seconds.

## Starting over

- **Forgot the password:** `docker compose exec -it companion-assistant python3 manage.py reset-password ADMIN`.
- **Your data** is all in `data/` or the `companion-assistant-data` volume: back it up before big changes.
