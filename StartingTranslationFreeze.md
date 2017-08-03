# Starting a Translatable String Freeze

Three weeks before the release is due (two weeks before rc1), master should enter a translatable string freeze. These instructions are for the release manager and document the process for beginning this freeze.

* If you haven't already, make any final corrections to the What's New and add a release blurb.
* If there have been any changes in master since the last automated merge to srt (Friday 00:05 AEST), translations should be merged to srt manually:
 1. Log into exbi and su to nvdal10n; e.g. `sudo su - nvdal10n`
 2. `cd ~/mr/mainNVDACode`
 3. Run: `mr up`
 4. `cd ~/mr/srt`
 5. Run: `mr up`
 6. Run: `mr mergePot`
 7. Run: `mr findRevs`
* Announce the freeze on the nvda-devel and nvda-translations email lists. Include the time the freeze will end, which should be UTC 00:00 on the day rc1 is due.