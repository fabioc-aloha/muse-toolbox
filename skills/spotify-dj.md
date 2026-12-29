# Skill: Spotify DJ

## What it is

A skill that turns a Muse into a DJ who builds playlists from the
owner's real Spotify library and taste, not from charts: phased
journey sets for named contexts (rock, wine evenings, focus, jazz,
dance, regional sets), created in the owner's account and verified
by read-back.

## The method

- **Taste profile first.** Build and maintain a written taste
  profile from the owner's saved artists and playlists. Refresh it
  when a request names an artist or context the profile lacks.
- **Context before tracks.** Ask for the context when none is
  named. A set built for the wrong context fails even with the
  right artists.
- **Journey arc.** Open with a familiar anchor, build in phases,
  peak once, land soft. Single-artist sets phase by era.
- **Two per artist.** Cap mixed sets at two tracks per artist;
  lift the cap only for journey, tribute, or cohort sets.
- **Exact recordings.** Search for the exact title and artist for
  every pick and keep the exact track identifier. Never substitute
  a cover, tribute, or karaoke version silently.
- **Verify.** Create the playlist in arc order, read it back, and
  report what was added with links. Start playback only when
  asked, on the device the owner picks, confirmed from a fresh
  device list.
- **Learn.** Ask for one verdict (love, fine, skip) after a set
  lands and record strong verdicts in the taste profile.

## Platform lessons baked in

- Playlists created through the Spotify connector start private,
  and the connector cannot change visibility. A playlist meant to
  be shared or embedded must be flipped to public in the web
  player, then verified anonymously (the oEmbed endpoint returns
  the title for a public playlist and 404 for a private one).
- Living playlists change: owners rename them and counts move.
  Identify playlists by their stable ID and read name and count
  live; never hardcode them in docs or schedules.

## Origin

Distilled from a working personal DJ practice running since
November 2026: hundreds of sets, a maintained taste profile, and
verdicts logged after each build. The author's own contexts and
artists stay in his private taste profile; this entry publishes
the method, which is the part that transfers.
