# [release] RyukGram v2.3.0

### 🆕 New features

#### Interface & theme

- Romanian and Czech translations, and a fully revised Arabic one

#### Feed & filters

- Feature lab presets: For you home, Instagram's new full screen home, and No home switch button to remove its arrows
- Grid feed: scroll between posts, so a tapped post opens with the ones around it
- Explore videos can stay on their covers until you open them

#### Messages

- Feature lab preset: Message bar, Instagram's new glass bar for typing in chats
- Play in background: voice messages keep playing outside Instagram
- Upload audio: 27 of Instagram's own voice effects like Helium, Demonic and Vinyl, made on your phone with no daily limit
- Upload audio: play and send in reverse, plus new Autotune, Woman, Man, Child, Whisper and Choir voices
- Private nicknames: rename people or hide their picture, only you see it. Optional in RyukGram notifications, in-app banners and pushes
- Songs in notes and the song picker can pause your music, then hand it back
- Notifications per account: normal, no sound, quiet or off, also per type or for every account you're not using
- Zoom profile picture also works in chats, so you can save a group's picture
- Mentions button: counts your unread mentions in group chats, @everyone included. Tap to step through them, hold for the full list
- Chat buttons: put each one in the header, in the + menu, or hide it, and pick which rows the + menu shows

#### Stories & Instants

- Story buttons: put each one on the story, in the story menu, or hide it

#### Reels & player

- Full screen: hides everything over a reel and stays on as you scroll, until you exit
- Hide comment bar is now off by default, applies right away and gives the space back to the reel
- New expanded player: play in reverse with sound, step frame by frame, speeds from 0.1x to 4x. Voice messages and audio get it too
- Saving or sharing while a video plays in reverse gives you the reversed copy

#### Profiles & people

- Private notes: write a note about anyone, see it on their profile and in User hub, and find them all in one list
- Ghost followers: show only the ones you follow, or remove someone right from their row
- Profile analyzer lists: Select All, up to 50 people at a time
- Watchlist: import the CSV or JSON you exported, notes included

#### Gallery & editors

- Add sound can take the audio from a video in Photos
- Strip metadata, now in Media saving, removes Instagram's hidden tracking tag from everything you save or share

#### Advanced & feature flags

- RyukGram source: add it to RyukSign, Feather, SideStore, AltStore, LiveContainer, Sileo or Zebra right from Updates in settings
- Pick which settings pages to export or import, separate from the files
- Importing leaves your Device ID masking alone unless you tick it
- Delete one account's saved data from Show data from
- Build option for a second copy: Instagram links and shares stay with the official app

### 🛠 Fixes

#### Messages

- User hub is back in the chat + menu
- Holding the camera, photo or sticker button and the character limit bypass work in Instagram's new chat composer
- Chat filters join the Primary and General row instead of adding a second one, and it no longer turns see-through with app themes
- Chat exports no longer stop early on long chats
- The seen button no longer covers the more button in the centered chat header
- Full last active date and Accurate active status work with the centered chat header too, and keep the name in groups
- Chat header no longer says "Active 20,000 days ago", and stays readable with a light theme in dark mode
- Keep disappearing messages no longer repeats "updated disappearing messages" after every message
- Long theme lists in the chat + menu stay on screen
- App themes also color the strip under the new chat composer
- Chat themes keep the new glass message bar, and icons and typed text stay readable on any bar color
- Send view receipts in a chat and Block view receipts in settings are now one switch, so they always agree
- Chat themes no longer cover the play button and waves of your voice messages
- Chat themes: links stay visible, quoted replies use the theme, link cards no longer leak color, and a held message keeps its look
- Chat themes on a dimmed wallpaper, or one opposite to your light or dark mode, keep names, notices and the message bar readable
- Deleted messages log no longer misses messages that arrived before Instagram was reopened
- Log opened view-once media also saves the ones you play from the inbox, and each one in a row
- Disappearing photos and videos can still be saved, shared and expanded hours after they were sent
- Deleted messages log saves every photo and video of an album, not only a small preview
- Chat theme confirmation asks once, when you apply it
- Chat themes opened from Instagram's theme picker show the chat's name right away
- Automatic call recordings no longer come out as loud distorted noise, and both sides stay in sync
- Upload audio: Robot, Alien, Megaphone, Radio, Underwater and Echo sound like their names, not like static
- Pinned people in the share sheet no longer push everyone aside a moment after it opens

#### Stories & Instants

- Hide story rings in lists keeps rings hidden after a refresh, and no longer hides the one on profiles
- Holding a tab no longer opens a story hidden behind the tab bar
- Peeking a story is no longer reported to Instagram
- Confirm sticker interaction works again when set to reactions only
- Marking a story as seen right before closing it is sent right away again
- Hide all promo cards hides every card between stories right away, and the Surveys and Suggested accounts switches work too
- Instants from your gallery no longer come out with torn or blurry text when an effect or the selfie bubble is on
- Gallery photos with an Instants effect or a gallery selfie upload much sharper, in their original colors

#### Reels & player

- Add comment at the bottom of opened reels no longer goes missing or ignores taps
- Expanded view keeps the video in place while comments are open

#### Profiles & filters

- Your likes list no longer starts over after you remove posts
- Filter & sort works again in followers, following and likes lists
- Filters no longer miss posts and reels whose counts, date or paid label Instagram loads late
- The notice for a hidden reel or post you opened stays longer, and tapping it opens Filters
- Profile analyzer no longer brings back people you followed, unfollowed or removed, even if you leave right away or a scan is running
- Merging a backup no longer lists people twice or unwatches them, and lists it already broke are repaired
- Profile analyzer picks up follows, unfollows and removed followers from outside it, no new scan needed
- Hide people from search: holding 🔍 works as soon as search opens, and hidden people no longer show as suggestions with their picture
- People hidden only in search no longer count as having their posts hidden, and you can show them again from their profile panel

#### Interface & stability

- Home shortcut button no longer covers the feed tabs or jumps around next to them
- The old Instagram logo is no longer drawn over the "For you" title
- Expandable menu layout folds every related row in the chat + menu and story menu, not only the seen ones
- Action button menus start shorter, everything else waits under Hidden
- Turning on the Gallery puts Download to Gallery in the menus you never edited
- Story super likes preset is gone, Instagram refuses to send them. If you had it on, reset it under Changed in Feature lab
- A damaged Gallery database rebuilds itself instead of crashing on every save
- Liquid glass surfaces no longer delays or removes the blur under the tab bar in reels
- Resetting an action menu no longer turns every action on
- Less battery use in the background: a request that never gets a reply no longer keeps Instagram awake
- Lighter while you scroll: features you turned off no longer wake up each time Instagram saves something
- Fixed a possible crash while many chats update at once
- Grid feed no longer shows posts twice or opens the wrong one, and marks who you follow correctly
- New tags in settings lead all the way to what changed, also in Declutter, Grid feed and Backup & Profiles
- Long values in settings no longer squeeze the row's title
- Clearing or restoring one kind of data no longer resets switches, and a reset account leaves Show data from
- Fixed a crash right after opening or signing in on some sideloaded installs
- Login screen no longer gets stuck over the app after signing in on a fresh install
- Fixed a crash with app themes when the page behind an open sheet closed
- Play unavailable audio is gone, Instagram doesn't send the sound for those songs
- iOS 15: name and buttons show on profiles again, and the camera and launch crashes are fixed
- iOS 15: the audio editor plays sound again, and missing icons are back
- iOS 15 and 16.0: no more crash while scrolling the feed or stories when an ad for an app loads

### ⚠️ Known issues

- Unfollow confirmation is missing on profiles in Instagram 446 and later
