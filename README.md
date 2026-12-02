# MusicSCAN Retail 0.8.0 BETA1 HOTFIX2 — 12.1.7 compatibility

Target: **World of Warcraft Retail 12.1.7.71240**, interface **120107**.

## Changes

- Update the addon interface declaration from120105 (12.1.5) to120107 (12.1.7).
- Audit sound-handle and CVar API signatures against the Blizzard UI source mirror
  at commit b742986394310dcfa430a38362b9a36bd3b30d4e, labeled12.1.7(71240).
- Retain the existing playback engine, all5,493 catalog entries and themed views.
  No new-patch music coverage or future12.2 support is claimed by this update.

## Existing features and hotfixes retained

Split-screen library; Cities, Forests, Taverns, PvP, Dungeons and Raids; Favorites;
automatic Next and Repeat. Play captures your ordered library/search queue.
Browsing and Favorite edits leave that queue unchanged. Next advances and wraps
even with Repeat ON. Login/reload remain idle; loading recovery restarts the active track.

Play temporarily enables **Sound in Background** to avoid false Next/Repeat when
tabbing out. Stop, failure, loading suspension and logout/reload restore the previous
preference. Other enabled game sounds can also play while tabbed out. Turning
background audio OFF during playback stops the queue and respects that change.

Chat diagnostics remain **OFF by default**. Use **/msc debug on**, **/msc debug off**,
or **/msc debug**; explicit **/msc status** and **/msc help** work while debug is OFF.
The rapid-restart cutoff remains and may stop unusually short consecutive tracks.

## Audio limitation — please read

Selected music still uses **Master Volume**, bypassing the Music Volume slider.
MusicSCAN temporarily sets Music Volume to zero to suppress normal zone music,
then restores its previous value on Stop. This compatibility release does not fix
the separately reported volume-control limitation or include the failed experimental
Music-channel build. Set Master Volume appropriately before playback.

Use **/msc restore** to stop and retry pending audio-setting restoration. Following
a hard crash, check both Music Volume and Sound in Background manually if cleanup
could not run. Sound-handle termination cannot distinguish every interruption
from a natural ending; failed files stop the queue instead of endlessly skipping.

## Install

Download **MusicSCAN-0.8.0-BETA1-HOTFIX2.zip** from
[GitHub Releases](https://github.com/Scandallisk/MusicSCAN/releases/tag/v0.8.0-beta.1-hotfix.2)
or the CurseForge Beta file once approved. Fully exit Retail, back up your addon,
and replace **MusicSCAN/** inside **_retail_/Interface/AddOns/**. MusicSCAN.toc must
be directly inside that folder. Preserve WTF/SavedVariables. Restart Retail and
open **/msc**. Use **/msc reset** for the default760x560 layout if desired.

Use this Retail package only; Forever retains its separate release. No audio files
are bundled/downloaded and no other addon is required.

## Verification and feedback

The installed Retail executable and launcher manifest report12.1.7.71240. Lua5.1/5.4
mocked integration checks, theme regeneration and package validation cover catalog
identities, queues, Next/Repeat, Favorites, background-audio ownership, restoration,
loading, errors and quiet debug mode. No new12.1.7 in-game listening or travel test
has been performed for this release. Older owner-confirmed Forever playback behavior
is not an independent Retail12.1.7 listening result. Metadata-based theme associations
and provisional catalog labels remain unchanged.

[Report issues](https://github.com/Scandallisk/MusicSCAN/issues) with the exact client
build, track/FileDataID, reproduction steps and requested debug/status output.
Do not attach account details or full SavedVariables files.

Blizzard patch notes: https://worldofwarcraft.blizzard.com/en-us/news/24317868/midnight-echoes-of-the-worldcore-content-update-notes
API audit source: https://github.com/Gethe/wow-ui-source/tree/b742986394310dcfa430a38362b9a36bd3b30d4e

SCAN | Kilobytes Development · https://kilobytes.dev/musicscan/
All Rights Reserved; personal installation/local modification per LICENSE.txt.
Blizzard music and third-party metadata retain their rights.
