# [release] RyukGram v2.2.0

### 🆕 New features

#### Interface & theme

- Watch history, likes, comments, exported chats and more can be tabs, home shortcuts or tab holds
- Likes and history in Saved: switch between saved, liked and watched posts on one page
- Thai translation

#### Notifications

- Spam prevention, before called Spam protection, also groups voice and view-once messages sent one after another
- Font downloads, Gallery imports and edits, and reposts can be cancelled too
- Tasks show how many items are done, like 12 of 40

#### Settings & shortcuts

- Installation check names the real problem with your install and how to fix it, and shows once after installing if there is one
- Installation check says when another build fits your certificate better
- Settings your install can't run are greyed out with the reason

#### Feed & filters

- Sort comments by follower count
- No suggested users can be set per place, like messages only and not profiles
- No Instagram prompts also blocks full screens like "Update your iPhone"

#### Reels & player

- Disable hold to speed up, so holding the edge of a reel no longer plays it at 2x

#### Stories & Instants

- Story peek Places: pick the screens where holding a story ring peeks it
- Add any story to yours, even when the owner turned resharing off
- Max upload quality: photos in your stories and posts upload with much less compression
- Full quality Instants can go to your custom lists, not only friends and close friends

#### Messages

- Scroll the chat preview when you hold a chat, older messages included, with nothing marked as seen
- Unsent message indicator: icon tags with an optional circle, strikethrough and a live preview in settings
- Chat exports have no message limit, jump straight to your dates and continue after a restart
- Hold to send takes group chats in Always show and Never show
- Pin people you haven't messaged in the share sheet, and pin from search results

#### Profiles & people

- Clean up activity: browse your watch history, likes, comments, reposts and more, then remove what you pick or everything
- Posts opened from the Gallery, post search, deleted messages or a pasted link open where you are, and back returns there
- Spoofed profile counts can be words, like "a few", and also show on your followers list tabs
- Hide professional dashboard on your own profile

#### Gallery & editors

- File names: pick what goes in, or write your own format with placeholders
- Saving from several people at once makes one Gallery album per person, and every file keeps its own name
- Make GIF picks its size from the Done button

#### Advanced & feature flags

- Feature lab presets: Centered chat header and Notes effects, and Classic navigation brings back the older profile header
- Presets and Meta glasses mode work without turning on Feature lab first
- Every MobileConfig config and field in Instagram 460 is named, with the new ones marked

### 🛠 Fixes

#### Instagram compatibility

- Works on Instagram 460
- Swipe left to profile, Show reel date, Reels limit and the Following feed work again
- Custom sticker colors, and hiding search suggestions, the notes tray and suggested post labels work again
- Native tab bar works on iOS 26 instead of crash looping
- Device masking covers every connection and web page, with iOS versions Instagram accepts for login
- iOS 15: no more crash loop while a post or story is uploading
- iOS 15: no more crash shortly after opening Instagram from the second day on
- iOS 15: fixed more places where Instagram calls features that only exist on iOS 16
- Removed the Hold for 2x on feed videos preset

#### Messages

- Unsend selected messages always offers Unsend, also after Instagram stops showing its delete dialog
- Messages you delete only for yourself are no longer marked or announced as unsent
- Silence incoming calls no longer makes iOS close Instagram when a call comes in
- Locked chats never show a preview when you hold them in the inbox
- Back from a chat opened through its preview returns to the inbox instead of Home
- Hide Blend and Hide Label also clear them from the ... menu in the chat header, and the ... goes away when it's empty
- Chat header buttons no longer touch long names in the centered chat header
- Gallery files edited in the chat picker send again
- Hold to send shows people in your Always show order
- Pinned people in the share sheet keep the grid straight
- Chat exports include the text of story replies
- PDF exports handle very long chats
- Unsent messages keep their color while you hold them
- Chat theme bubbles fill their corners when messages are grouped
- GIFs from a link keep their shape instead of being cropped to a square
- Downloading a voice message from its hold menu no longer leaves the reaction bar on screen

#### Stories & Instants

- Fixed a crash when tapping the story text tool with custom fonts on
- If your fonts still crash the text tool, they turn off there on the next launch and Instagram opens normally
- Fixed crashes opening Instants, and videos from Watched stories
- Story peek opens right away on every avatar with a story ring, and tapping it opens the story
- Story peek no longer opens for people without a story, and Mute in its menu works
- A story waits while a confirmation is open, so your vote or like lands on the right one
- Custom story background colors show on reshared posts
- Spoofed story views also show in the viewers list header
- The story viewers list follows your theme, and its refresh button has its icon back
- The story reply box no longer picks up a chat theme's colors
- Instants buttons show again in Instagram's newer Instants header
- Full quality Instants upload through Instagram's own connection
- Marking an Instant as seen reaches the sender right away and works on every account, even if you close the viewer
- Saved Instants keep the right username, date and file name, and saving all covers everyone's Instants

#### Profiles & filters

- Switching accounts with their own settings profiles is instant again
- Follow requests declined right after sending show as declined, and a stuck check recovers on its own
- Real followers no longer show as "Doesn't follow you" for a moment, or as unfollowed in Profile Tracker
- Bulk actions stop when you switch accounts, and actions still waiting never run on the other one
- Visit count and Follows you no longer overlap on a profile

#### Interface & stability

- Fixed a login crash on sideloaded installs whose shared folder can't be written to
- Turning off video autoplay no longer crashes the feed
- Fixed another crash reading video details on some posts
- Fixed rare crashes in search, music search, the reel menu and profile grids
- Importing a large set of Feature lab changes no longer freezes the app
- Holding a reel opens the playback panel again when Hold controls is set to it
- Declining Confirm refresh no longer leaves the spinner turning
- Only downloads use the progress bubble, other tasks show their progress in a toast
- Importing many files to the Gallery no longer blocks the app
- Gallery sort and filter sheets slide in cleanly
- With several custom tabs, the open one is highlighted instead of the first
- Home shortcut button no longer covers the Following and For you tabs
- Grid feed no longer leaves an empty strip above stories after a cold start
- Two copies of RyukGram on a jailbreak no longer run together, and Installation check tells you

### ⚠️ Known issues

- Region-muted songs may stay silent where Instagram serves the video without audio
- Unfollow confirmation is missing on profiles in Instagram 446 and later
