# Skill: Apple Music DJ

## What it is

The Apple Music counterpart to the Spotify DJ: the same journey
sets, mirrored to Apple Music with exact track matching, so an
owner whose listening happens on Apple devices gets the same
playlists there. In the reference practice it runs as a mirror of
proven Spotify sets rather than a separate creative pass.

## The method

- **Mirror proven sets.** The source is an existing, owner
  approved playlist. Scope is explicit: only the DJ's own branded
  sets transfer; third-party and platform editorial playlists are
  skipped, and unbranded playlists are flagged for the owner's
  call.
- **Exact matching, track by track.** Every track is matched on
  title, artist, and duration in the Apple Music catalog. A track
  that cannot be matched exactly is reported as a miss, never
  replaced with a near match silently.
- **Order is part of the set.** The mirror preserves the source
  order exactly; a journey arc in the wrong order is a different
  set.
- **Read-back verification per playlist.** After creating, read
  the playlist back and confirm count and order before reporting
  success: "14 of 14 tracks, order checked" is the shape of a
  report.
- **Expect device friction.** Creation runs through the owner's
  devices; a phone going offline mid-build fails the attempt.
  Retry when the device is confirmed awake, and say that is what
  happened.

## Platform lessons baked in

- Transfer is slow by design: track-by-track matching with a
  verification pass per playlist. Batch it, report per playlist,
  and never claim a queue is done from partial progress.
- A direct request can jump the queue: a single named set can be
  built on Apple Music first, on its own, without waiting for the
  full mirror to finish.

## Origin

From a December 2026 practice that mirrored a full branded
playlist library from Spotify to Apple Music, each playlist
verified on read-back with zero silent substitutions. As with
the other DJ entries, the method is what transfers; the taste
profile behind the sets is the owner's own.
