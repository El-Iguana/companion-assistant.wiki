# Installing

The full guide is **[INSTALL.md](https://github.com/El-Iguana/companion-assistant/blob/master/INSTALL.md)**:
Windows, macOS and Linux, with Docker or Podman. This page is the short version.

## What you need

- **A container engine:** Docker or Podman (INSTALL.md §2).
- **KoboldCPP** with a chat model. Run it natively on any computer, in a container beside Cantinero (NVIDIA),
  or through [AI Ecosystem](https://github.com/JotunheimPress/ai_ecosystem) (INSTALL.md §4).
- **No GPU for Cantinero itself.** Its speech models (Kokoro, Piper, faster-whisper) run on the CPU and are
  built into the image (about 480 MB, downloaded on the first build).

## Start it

```sh
git clone https://github.com/El-Iguana/companion-assistant.git
cd companion-assistant
cp .env.example .env                       # time zone, port, where KoboldCPP is
docker compose up -d                       # or: podman compose up -d
docker compose logs companion-assistant    # shows the first ADMIN password
```

Open **http://127.0.0.1:7867/** and sign in as `ADMIN` with that password (it is also written to
`data/auth/INITIAL_PASSWORD`). Set your own password in **Settings → Account**.

On a Linux workstation with AI Ecosystem: `stack up`, then `stack companion-assistant`.

## First steps

1. **Check the model:** the top bar shows KoboldCPP as online, with the model's name.
2. **Say hello to [Mira](Meet-Mira):** open her from **the Staff** and type a message.
3. **Turn on the speaker** in the chat to hear her, and try **push-to-talk** (hold the microphone button) or
   **hands-free** (the open microphone).
   See [Talking to her](Talking-to-her).
4. **Optional:** set up [music with Orpheus](Music-with-Orpheus), or a
   [speaker machine](Speaker-machines) for her on your desktop.

## Using it from other devices

The microphone needs a secure page, so voice works at `127.0.0.1` on the computer running Cantinero. For a
phone or another computer, `run-podman.sh` also serves HTTPS on port **7868** with Cantinero's own
certificate:

1. On the device, open `http://<this computer>.local:7867/ca` and follow the steps to trust the
   certificate once.
2. Then use `https://<this computer>.local:7868/`.

## Keeping it

- **Back up** the `companion-assistant-data` volume (compose) or the `data/` folder (`run-podman.sh`).
  Everything you make is there: accounts, bartenders, chats, memories, avatars.
- **Update:** `git pull`, then `docker compose up -d --build` (or `./run-podman.sh --rebuild`).
- **Forgot the password?** `docker compose exec -it companion-assistant python3 manage.py reset-password ADMIN`
  (INSTALL.md §6).
