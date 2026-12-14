# 0021: Keep source bytes between visits; ride out the EA's lockouts

**Status:** Accepted. Amends [0015](0015-live-dtm.md), [0017](0017-wales-cog-and-ea-limits.md)
and [0019](0019-scotland-lidar-from-s3.md). Zooms here are tile zooms unless they're called map zooms ([0020](0020-zoom-readout.md)).

## Context
A user said the background LiDAR "seems to stop updating sometimes" and asked whether the EA's
rate limit was being hit, and whether more batching and caching would help.

Before this change, everything fetched was kept in memory only:
- **England:** 8 blocks of EA heights.
- **All regions:** 128 tiles of heights.

A reload, a second visit, or panning back past those limits fetched it all again. For England
that meant more requests to a WCS that rations them.

## What was checked (2026-12-12)
- **The EA's ready-shaded WMS is not rate-limited.**
  - 48 aligned tiles requested in parallel all came back 200, from its tile cache
    (`geowebcache-cache-result: HIT`), in about 1 s each.
  - It kept answering while the WCS refused everything. So did the WCS's own GetCapabilities.
    Only **GetCoverage** (raw heights) is limited.
  - It sends `Cache-Control: max-age=120` and `Access-Control-Allow-Origin: *`. The note in
    0019 that its tiles "can't be cached (no-store)" was wrong. They can, for 2 minutes.
- **The default ready-shaded mode is therefore unaffected.** What stops is the live layer in
  England, the 1 m 3D terrain (on whenever 3D is) and road profiles. All three read the WCS.
- **The lockout lasts minutes, not seconds.**
  - The WCS was already refusing (429, with no CORS header and no `Retry-After`) at the first
    request from this network. The user had been using the viewer from it shortly before.
  - It was still refusing 20 minutes later. Requests went out every 15 s for 4 minutes, then
    after silences of 2, 3, 5 and 5 minutes, then 20 more 2–3 s apart; every one got a 429.
    The limit may be hourly or longer, or the user's open tab may have kept it going. Requests
    from this network could not be told apart.
  - The old code kept probing every 30 s at most, with up to 3 requests at once, and every
    recovery cycle started 6 more tries per block. If refused requests count towards the
    limit, that alone could keep a lockout going for as long as the tab was open.
- **What a revisit costs** (Rough Castle, map zoom 13.5, measured with headless Chrome):
  - Scotland: 123 requests to S3 on the first load, 24 of them headers.
  - With the headers kept, a reload made 99 requests. With tile data kept too, it makes none for
    the same view.
- **The roads' footprint in England,** for keeping heights in the repository:
  - About 12,000 km of road lies inside the EA's coverage.
  - It touches 4,513 tiles at tile zoom 13 (833 EA blocks), 9,451 at 14 (2,044 blocks) and
    19,128 at 15 (4,513 blocks).

## Decision
1. **Keep fetched bytes in the browser's Cache Storage** (`stored()`, `storeGet()`,
   `storePut()`), one cache per kind. Each is trimmed oldest first past its limit, and an entry
   is fetched again after 30 days:

   | Kind | What | Limit | Size |
   |---|---|---|---|
   | `ea` | EA WCS blocks, as the TIFF the EA sent | 100 | ~3.2 MB each, ~320 MB |
   | `wms` | EA ready-shaded tiles | 3,000 | ~42 KB each, ~130 MB |
   | `head` | Welsh COG header and tile index, Scottish file headers | 1,000 | 64 KB each, 64 MB |
   | `data` | Welsh and Scottish tile reads, by byte range | 600 | ~70 KB–1 MB each, ≤300 MB |

   - A block found on disk is decoded without taking a queue slot, so it spends none of the
     EA's allowance.
   - The `data` key is the byte range. A run of tiles is the same when the same view is asked
     for again, but a different view groups its runs differently, so some reads are only partly
     reused.
   - Where Cache Storage isn't available (an insecure page, some private windows) everything
     works as before, uncached.
   - The in-memory block cache goes from 8 to 12 blocks.
2. **Treat a lockout as one, not as a string of transient errors:**
   - **Limited** means two refusals in a row. A request that times out doesn't count as a
     refusal, because the WCS sometimes never answers ([0017](0017-wales-cog-and-ea-limits.md)).
   - **While limited,** tiles that need the EA don't queue:
     - The live layer shows the EA's ready-shaded tile for them straight away, with Wales cut
       out as usual.
     - 3D terrain and profiles use the AWS terrain heights.
     - The recovery from 0017 asks for them again once the back-off has passed.
   - **One request at a time probes.** The back-off doubles from 2 s up to **2 minutes** while
     limited, against 30 s before.
   - **The state is kept in localStorage,** so a reload or a second tab carries on waiting and
     doesn't start with a burst. It is restored only if the last refusal was under 4 minutes ago.
     Older state still makes the next request a single probe.
3. **A tell-tale on the map**, top right under the zoom readout, while the EA is refusing (in
   either LiDAR mode):
   - **The note** says, with no acronym left unexpanded:
     - that England's live heights come free from the Environment Agency's Web Coverage Service,
       which rations requests per network and doesn't say for how long;
     - how long it has refused so far, a guess at how long is left, and when it will ask again;
     - what stands in meanwhile (the ready-shaded hillshade, and coarser terrain for 3D and
       profiles), and that the live tiles replace them by themselves;
     - that the browser keeps what it has fetched for 30 days, so places already seen don't count
       against the limit, and that the ready-shaded source doesn't use the rationed service.
   - **Closing it** (×) leaves an hourglass (⏳) the size of a map button. Its tooltip gives the
     wait, and clicking it opens the note again.
     - *Why:* the first version was always open, and a user found it blocked the view.
     - The note opens by itself only the first time a browser meets a lockout. After that it
       starts as whichever the user chose last (`rr-ea-note` in localStorage).

   The guess is the median of the lockouts this browser has seen end (the last 8, in
   localStorage), and 30 minutes before it has seen any. A lockout is timed from the first
   refusal to the first answer, so time spent not asking makes it look longer. The tell-tale hides
   once nothing has been refused for 4 minutes, as when the view has left England. The panel's
   status line points to the ⏳.
4. **Not in the repository, for now.** Keeping EA heights in `docs/` for the roads' footprint
   was considered:
   - **Size:** a 256 px tile of heights to 1 cm is ~50–100 KB compressed. Tile zoom 13 alone is
     ~250–450 MB, and 13 to 15 together several GB. GitHub Pages caps a site at 1 GB, and git
     keeps every version for good.
   - **Building it** takes 833–7,000 WCS requests, which at the EA's limit is hours to days of
     scraping, broken up by lockouts.
   - **The browser cache** already removes the repeat cost for each visitor. A shared cache (a
     relay with edge storage, as 0015 and 0017 suggested) would remove it across visitors,
     without the repository's size limit.

## Verified (localhost, headless Chrome, during a lockout)
- **Live mode at Dorchester, map zoom 14.2:**
  - The badge appeared after the opening requests.
  - Its text: "England's live heights refused for 41 s. Usually lifts after about 10 min: maybe
    about 9 min more. Next try in 25 s." (The default guess was 10 minutes then. It became 30
    once the probe had measured over 20.)
  - Every tile loaded, using the ready-shaded stand-ins: 12 of them, now kept on disk.
- **Probing:** after the first 3 parallel requests, single requests went out at +3, +11 and
  +27 s.
- **Reloading while limited:** 1 request to the WCS, against 4 before the state was kept. The
  ready-shaded tiles came from disk.
- **The note, with a lockout faked in localStorage (1280 × 800):** it opened on the first
  lockout, 260 px wide beside the zoom buttons. Closing it left the ⏳, with the wait in its
  tooltip, and remembered the choice.
- **Rough Castle, reloaded:** no requests to the Scottish bucket (99 on the first load, as well as
  24 headers already kept from an earlier one).

## Consequences
- **Revisits are fast and cheap.** At most ~0.8 GB of disk per browser is used for this, within
  the browser's quota for the origin. The browser can evict it under storage pressure; nothing
  depends on it being there.
- **Stale data:** the EA's composite and the surveys change rarely. Entries are refetched after
  30 days, and a code change that alters the block layout changes the `ea` key (`<N>x<pad>/z/x/y`).
- **During a lockout England shows the fixed sun of the ready-shaded tiles.** Their tone doesn't
  match every live mode, so the badge says why.
- **The guess is only a guess.** The EA's limit is undocumented and per IP. Several people on one
  network share it, and a network's lockout can start before this browser has sent anything.
