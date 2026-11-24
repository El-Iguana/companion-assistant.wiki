# Music with Orpheus

The **DJ** on a bartender's Menu plays music from **Orpheus**, a self-hosted media server for movies, TV and
music, from the same author. Orpheus is optional and separate; its public release is planned. Without it,
the DJ has no library to play from, and everything else works as usual.

## What you can say

| You say | What happens | About |
|---|---|---|
| "play Back in Black", "play some Dave Matthews", "play my road trip playlist" | the best match plays; among equal matches she picks one rather than ask | 1 s |
| "play a song by Stevie Nicks" | one of her songs, then more of hers, shuffled | 1 s |
| "play something upbeat", "play some blues" | an album from your library that fits, shuffled | 2 s |
| "play the album with Ants Marching" | that album, from that song | 1 s |
| "pause", "stop", "next", "go to the next song", "go back", "turn it up", "volume 40" | done at once | instant |
| "what's playing?" | "This is Heart of Gold by Neil Young." | instant |

Times run from the end of what you said to the music changing, after speech recognition. A music action that
worked is **shown as a caption**, not spoken over the music; if something can't be found, she says so. She
**never asks "which one?"**: she picks.

Speech recognition mishears names ("Stevie Nicks" as "Stevie Next", "Play Back in Black" as "Playback in
black"). The DJ matches artists by spelling and reads those slips as what you meant.

While she speaks or listens, the music is turned down, and it comes back up as soon as she's done.

## Where it plays

On a [speaker machine](Speaker-machines), music plays in her own player: a small bar under her while it plays,
and a full player with a queue, shuffle, repeat and a library browser. A request spoken at a speaker machine
plays there; one typed in a browser plays on the default player (**Settings → Music**).

## Setting it up

1. Run Orpheus with some music in it.
2. Optional: tell Cantinero where it is, with `ORPHEUS_MEDIA_URL=http://<orpheus-host>:8096` in `.env`.
   Otherwise she looks for it on your network.
3. Add **DJ** to the bartender's Menu in the [Studio](The-Staff-and-the-Studio) (Mira has it).
4. Say or type **"connect the music"**. She reads you a 6-digit code: approve it in Orpheus's dashboard
   (**Devices**), or on the Orpheus host with `orpheus pair approve <code>`.
5. On each speaker machine, the installer pairs its player the same way (`resident/install.sh --pair-music`
   to do it again).
6. Pick the default player in **Settings → Music**.

**For the ~1 s plays, run Fortuna** (from [AI Ecosystem](https://github.com/JotunheimPress/ai_ecosystem)).
Without it, "pause", "next", "stop" and the volume stay instant, and a play by name goes through the language
model (about 20 s).

## Privacy

The connection to Orpheus is an ordinary paired device, revocable in Orpheus's dashboard. Cantinero keeps its
token in your own settings and never puts it in a prompt. A pairing can be *started* from a chat but only
*finished* by someone approving the code in Orpheus.
