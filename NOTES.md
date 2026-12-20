# [release] RyukGram v2.1.0

### 🆕 New features

#### Interface & theme

- Story ring colors for unseen, close friends and seen rings, solid or gradient, plus colors for single profiles
- Paper chat theme, a white monochrome look that pairs with Pitch for day and night
- Chat themes open from the Theme page too

#### Notifications

- Spam protection: a burst of messages alerts once and folds into one notification, with your own limit and window, per chat too
- Notifications for another signed-in account show which account got them
- Sender profile picture can be turned on or off per chat
- Hold the progress bubble to cancel one task or all, and tap it to open the task's screen
- ZIPs, exports, imports, conversions, HD upgrades, story splits and follow request runs can be cancelled
- Other progress can use its own pill or bubble style, apart from media downloads

#### Settings & shortcuts

- Greyed out settings say which setting they need, or which one already covers them

#### Feed & filters

- Watch again in feed replays the reel in place instead of opening Reels
- Muted songs: mute a song from a reel, post, story or audio page menu, and everything using it plays silent
- Hide GIF and photo comments, or both, with no gaps left behind
- Sort comments with Instagram's own menu, remembered across posts
- Hide the comment box under comments
- No Instagram prompts in Declutter hides feed cards like "Your device needs a security update"
- Hide story rings in followers, following, likes, search, activity and comment lists

#### Reels & player

- Hide friend activity removes Liked by, Followed by and Reposted by under reels
- Long videos get volume and brightness sliders and PiP in the Playback panel
- Playback panel opacity, so the video shows through
- Series action button on the series page too, next to Watch this series

#### Stories

- Hide the reply box on other people's stories

#### Messages

- Export chat from the + menu: any range, as a chat page, PDF, text, JSON or CSV, with media and each person's details
- Export chat can save only the media, copy it to the Gallery or Photos, leave people out and keep going in the background
- Exported chats page in Messages settings: preview with search, save as another format, view or save media
- Deleted messages log keeps drawings and stickers someone removes from a message, with the image
- Chat lists for notifications, themes, hidden, locked, typing and excluded chats can add group chats by name

#### Profiles & people

- Search a profile's posts or tagged posts by caption, people, #hashtag or @name, with views, likes, shares and audio
- Hold a search result in any chat or people picker to view the profile
- Story likes in Spoofing, shown as hearts on your viewers

#### Profile analyzer & follow requests

- Sort, filter and group every account list by type, verification, privacy and category, several filters at once

#### Gallery & editors

- Make GIF from any video, with trim, crop and speed
- Share as ZIP for selections, folders and user folders, with one folder per user
- Select folders and user folders too, and Select All takes everything on the page
- Folders show as cards with their name and size under the cover
- Confirm sharing and saving: never, from 20 files or always

#### Security & privacy

- Device model: report another iPhone, iOS version and resolution, from a list or your own
- Device ID reset also clears Instagram's trust token, secure device ID, reinstall markers and iCloud copies
- Device ID shows live whether masking is on and what's active, with a simpler menu on the login screen

#### Advanced & feature flags

- Google Drive backups: connect your account, back up, restore and pick it as an automatic backup destination
- Automatic backups save to this iPhone, Google Drive or both, cleaned up by count, age or size
- Export and Import ask Files or Google Drive when Drive is connected
- Readable ZIP export with your media and data as normal files
- Back up now asks what to include, and the content picker shows what each item holds and its size
- Backup, upload and download show live progress and can be cancelled
- Option to leave the RyukGram version out of backup file names
- Feature lab presets: Hold for 2x on feed videos, Reels save button, Following and For you tabs, Explore shortcuts and more
- Every MobileConfig config and field in Instagram 459 is named, with the new ones marked

### 🛠 Fixes

#### Instagram compatibility

- Works on Instagram 459
- Stop video autoplay, Reels auto-scroll lock, Bypass DM character limit and Disable background refresh work again
- Typing alerts, Following feed, DM video saving and the Fixed or Hide on scroll tab bar work again
- Launch tab lets go when you tap newer tabs like Camera or Friends
- Like confirmation covers likes on comment previews under feed posts
- Keep my place holds your spot on the newer home feed layout
- Story super likes preset works again
- Mark seen, Hide call, Hide Blend, Hide Label and call confirmations work in Instagram's new centered chat header
- With one call type hidden, the call button in the centered chat header starts the other
- View cover works in Instagram's new highlight menu
- iOS 15: professional dashboard and other newer screens no longer crash
- iOS 15: no more crashes from newer date, regex and thumbnail calls

#### Messages

- DM peek works again on accounts Instagram stopped offering previews to
- Images and stickers in the DM drawing tool send again, sized and placed like your drawing
- Drawings and stickers no longer vanish when dropped next to a kept unsent message
- Scheduled messages no longer show up as unsent the moment they go out
- Unsent messages get marked again on accounts with many past unsends
- One unsent alert per message, none for removed reactions or messages that never reached this device
- Deleted messages log no longer adds replayable or keep-in-chat media, and logs real view-once media again
- Deleted messages log keeps story replies and swipe replies with what they answered
- View-once open alerts track view-once and replayable media instead of keep-in-chat
- Activity alerts name the person instead of "Someone" when their chat wasn't loaded yet
- Activity status dot no longer flips back after a quick tap or reopening the inbox
- Silence incoming calls no longer blocks joining a call from the chat or inbox
- Group chat notifications show the group picture and name, even on a slow connection
- Notification sender pictures update as soon as someone changes theirs
- Media caught while Instagram is closed is logged for every account in a group
- Show in chat stops loading when the message or chat is gone
- Profile button no longer shows in chat details and other screens that aren't a profile
- Emoji game score can go past 999,999 (tappedspeeds)

#### Stories & Instants

- Story downloads no longer say No media on some stories
- Recent stories also hides the recent stories button in the story viewer
- Only close friends stories hides the others before their stories load
- Hide watched stories works with seen receipts off, by turning on Keep stories visually seen locally
- Story cards stay hidden when Instagram loads a batch that has only cards
- Turn off Instants works without Feature lab turned on

#### Profiles & filters

- Hidden words and accounts apply to posts and reels opened from a chat again, unless Leave DMs alone is on
- Spoofing and Profile Analyzer show each account's own profile picture after switching accounts
- Profile Analyzer opens lists and goes back without lag on big accounts
- Profile Analyzer explains a follower count change when no account in your list changed
- Declutter counts each hidden item once, and now counts suggested users, grid feed ads and highlights too
- Grid feed no longer leaves a second stories tray behind when switching back to the normal feed

#### Interface & stability

- Fixed a crash when reading video details on some posts and reposts
- Reels date updates as you scroll and no longer crashes the app
- Alerts closed without tapping a button no longer leave the app unresponsive
- Open links in external browser keeps Instagram's own links in the app
- Action buttons no longer grow and slide over the other post buttons after a tap
- Action button menus open out of the button again with the iOS 26 glass morph
- Media zoom no longer blocks Instagram's hold gestures on feed videos while it's off
- Reels swipe to profile no longer stalls the back swipe
- Swipe actions in RyukGram lists no longer snap shut when new activity arrives
- Light & dark theme schedule switches the moment the phone changes appearance
- Day & night slots can stay on Default, and picking a look saves to the current slot
- Light, dark and system are greyed out while a color sets the look
- Reset to defaults also clears Day & night, keeping a replaced look in your presets
- Open chats keep the right message bar colors after switching between light and dark
- Chat header stays readable with a dark chat theme in light mode, or a light one in dark mode
- New message screen in DMs follows the theme
- Stories tray no longer shows see-through over posts with gradient themes
- Gradient themes no longer paint a box behind the location button on the friends map
- Gallery folder covers no longer show a half dark overlay or white seams
- Gallery Select All in user folders includes their files, and big shares open again
- Encryption off saves Gallery files under their real names
- Keyboard no longer flickers while typing on the login screen
- Downloads notification settings preview a download instead of a toast
- Notes Background, Text and Emoji buttons stay on one line on smaller iPhones
- Settings fill the whole screen on unfolded foldables, and a custom tab bar color fills the side rail
- iPad: the app no longer snaps back to portrait while a RyukGram screen is open
- RyukGram popups, menus and pickers no longer turn Instagram sideways with rotation lock off
- Setup check no longer lists the bundled FLEX as another tweak
- Unsupported version notice points to the RyukSign store or the official Telegram channel

### ⚠️ Known issues

- Region-muted songs may stay silent where Instagram serves the video without audio
- Unfollow confirmation is missing on profiles in Instagram 446 and later
