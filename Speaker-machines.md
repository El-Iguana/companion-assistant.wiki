# Speaker machines

A **speaker machine** (a *resident*) is a desktop with speakers and a microphone, where the bartender on shift
lives in the corner of the screen. It hears you, speaks and plays the music itself; the Cantinero server
(the model, the bartenders, their memory) can be another computer on your network. Only text travels between
them.

Today a speaker machine is a **Linux desktop** with KDE Plasma (tested on Fedora-based Bazzite). It needs
Podman, git and the GTK 4 / WebKitGTK / GStreamer Python bindings that those desktops already have.

## Installing one

On the speaker machine, from a checkout of Cantinero:

```sh
resident/install.sh <server>         # e.g. myserver.local: builds, installs, pairs
```

It prints a 6-digit code: approve it on the server in **Settings → Residents**. Then, if you use
[Orpheus](Music-with-Orpheus), it pairs the built-in music player the same way.

| Later | |
|---|---|
| `resident/install.sh --update` | pull, rebuild, restart |
| `resident/install.sh --pair <server>` | pair again (after **Remove** in Settings → Residents) |
| `resident/install.sh --pair-music` | pair the music player with Orpheus again |
| `resident/install.sh --uninstall` | remove it (add `--purge` to delete its data) |

## Using it

- **Cantinero in the app menu, or Meta+C**, starts her, or brings her to the front and makes her wave if
  she's already running.
- **Her bar** under the avatar has the microphone, the speaker, and **⚙** for this machine's settings.
- **The tray icon:** Show / hide, Click through the avatar, Move her, Music player, Put her in the corner,
  Settings…, Reload, Exit Cantinero.
- **Drag her** anywhere (tray → Move her); she remembers. By default she sits in the bottom-right corner.
- **Closing her window** hides her to the tray; she keeps listening, and the launcher brings her back.
- **Exit Cantinero** (tray, settings, or right-click the app-menu entry) stops everything: the music, her
  window and the local service. It asks first if music is playing.

**This machine's settings** (⚙): start at login, show her at start, listening at start. Listening is a
per-machine choice, never saved to your account.

## The music player

When music plays, a **small player** appears under her bar: title, play/pause, previous, next, stop, a seek
bar and the volume. Open the **full player** from it for the queue, shuffle, repeat and a **Library** tab to
browse and search your Orpheus library.

## Listening there

A speaker machine listens with a real speech detector (Silero VAD) rather than a loudness threshold, so music,
knocks and room noise don't start a recording, and the end of a sentence is found in half a second. It turns
the music down the moment it hears her name, and gives you two seconds to go on (see
[Talking to her](Talking-to-her#hands-free-and-the-wake-word)).
