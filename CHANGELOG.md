# Changelog

## OmniumGatherum

## Nein 2026-12-05

- Add ability to deeplink from tapes.kglw.net
- Added share button to share a show
- Crop and fit images so they no longer stretch
- Adds link to IA in show description
- Update "album" to include show date (fixes last.fm grouping)
- Added Top Shows based on user reviews on kglw.net

## MarsForTheRich 2026-10-27

- Added artist names for non-KGWL shows
- fixed crashing when try to view shows with "/" in the name
- Added Last.fm scrobbling
- New "My Content" tab with downloaded, favorite and recently played shows, and you can now mark shows as favorites
- Settings redesign: sort recording-type preferences and pick favorite tapers
- Better error messages when archive.org is down
- Tapping the show poster in the player now opens the show
- Recording type is now shown in the source dropdown
- Fixed My Content getting squished on narrow screens
- Fixed show and venue names showing HTML codes, e.g. &#039;s-Hertogenbosch (issue #150)
- Fixed a crash when opening show-note links that start with a space

### Desktop 

- Added media notifications for pausing / playing for Windows, Linux, and macOS 

### Android

- Fixed media-button crashes

## LeRisque 2026-09-26

- Allow offline playback. Shows can be downloaded and played locally, and be saved to play with
other apps.
- Make show source selection more apparent
- Updated Libraries to their latest versions
- Queue is now cleared after the last track in a show has been played

### iOS

- Added Chromecast support for iOS devices
- Fixed issue with headphones buttons not working with the app

### Android

- Fix chromecast playback
- Fixed a bug causing crashes in Android Auto

## KGLW 2026-05-30

- Fix App Icon Not Loading
- Updated UI to new layout. Includes today is gizztory, venues, and search
- added themed icon for Android 13+
- Fix html rendering in show notes

## JOJAM 2026-04-28

- Converted project to kotlin multiplatform
- iOS App 1.0 Released
- Desktop App Beta available

## Ice V 2026-01-11

- Updating to Android SDK 36
- Updating libraries to latest versions
- Migrate from kotlinx.datetime.Instant to kotlin.time.Instant

## Hate Dancin' 2025-08-24

- Fix show notes link

## Gaia 2025-03-16

- Fixed bug where the currently playing track wasn't shown as playing in the show screen
- Highlight the background of the currently playing track on the show screen
- Update api to handle nulls for title in Show and PartialShowData data classes

## Fishing For Fishies 2025-03-02

- Save player state, app restarts will no longer effect where you were left off in a show.
- Fix issue where player loses where it is in the playlist when switching between casting and
local playback.
- added show notes and ability to change recording source
- Fix reddit link in about page

## Evil Death Roll 2024-12-17

- Bug fixes and Performance
- Fixed Image Caching
- Sorting for shows and years
- Show media loading in media player ui

## Dawn of Eternal Night 2024-12-08

- Fix system ui icon being same color as app background
- Fix issue when playing a new show would always play the first song
even when taping other songs in the show.
- Show show title in place of band name in Android Auto
- Add settings screen, with ability to choose default stream type

## Converge-Patch1 2024-11-18

- Removes dependenciesInfo from bundle and apk for f-droid release

## Converge 2024-11-13

- Release for new play store listing
- Updates for f-droid release

## Big Fig Wasp 2024-11-07

- Setup Foss and Full Variants for f-droid release
- Added media player error state and cleaned up the PlayerState
- Display media player errors to the UI in a snackbar
- Added no poster url
- Update Rows Font and Spacing
- Added About Page

## Antarctica 2024-10-07

- Got the app up and running!
