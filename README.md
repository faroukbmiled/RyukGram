<div align="center">

# RyukGram

**The Instagram tweak for iOS power users.**

`v2.3.0` · Instagram 460.0.0 | Instagram 410.1.0

<sub>The Instagram 410 build is for older iOS versions and trails the main build on newer features.</sub>

<p>
  <a href="https://github.com/faroukbmiled/RyukGram/releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20release-7C3AED?style=for-the-badge&labelColor=1F2430" alt="Latest release" height="32"></a>
  <a href="https://t.me/ryukgram"><img src="https://img.shields.io/badge/Telegram-Channel-2AABEE?style=for-the-badge&labelColor=1F2430" alt="Telegram" height="32"></a>
  <a href="https://buymeacoffee.com/axryuk"><img src="https://img.shields.io/badge/Donate-Support%20the%20project-E5484D?style=for-the-badge&labelColor=1F2430" alt="Donate" height="32"></a>
</p>

<p>
  <a href="https://github.com/faroukbmiled/RyukGram/issues">Issues</a>
  ·
  <a href="#translating">Translate</a>
  ·
  <a href="#features">Features</a>
</p>

</div>

---

> [!NOTE]
> RyukGram is [closed source](#credits) for now and will open up again later. Builds and translations stay current here.

## Install

### Add it in one tap

<div align="center">

<a href="https://store.ryuksign.com"><img src="https://img.shields.io/badge/Add%20RyukGram-store.ryuksign.com-7C3AED?style=for-the-badge&labelColor=1F2430" alt="Add RyukGram" height="36"></a>

</div>

Open it on your phone, add it once and updates arrive on their own.

- **Sideload.** Adds the source to **Feather**, **RyukSign**, **SideStore** or **AltStore**. Pick **plugins** normally, or **no plugins** with a free Apple account.
- **Jailbreak.** Adds the repo to **Sileo** or **Zebra**. By hand: `https://source.ryuksign.com/apt/`.

### Build your own IPA

You bring the Instagram IPA, the build adds RyukGram.

**GitHub Actions, no Mac needed.** Fork this repo and run **Build sideloaded IPA from Release Assets** with your IPA. Turn on no-plugins for a free account, and leave links to the official app if you keep both installed.

**By hand** with a tool like cyan:
- Regular build: inject `zxPluginsInject.dylib` into the app and its plugins.
- No-plugins build: inject `NoPluginsPatch.dylib` instead.

### Download the .deb

Both builds are on the [latest release](https://github.com/faroukbmiled/RyukGram/releases/latest).

<table>
  <tr>
    <th align="left">File</th>
    <th align="left">Build</th>
  </tr>
  <tr>
    <td><code>RyukGram_x.x.x_rootless.deb</code></td>
    <td>Rootless</td>
  </tr>
  <tr>
    <td><code>RyukGram_x.x.x_rootful.deb</code></td>
    <td>Rootful</td>
  </tr>
</table>

The rootless .deb also carries the dylib and bundle the sideload builds use.

### TrollStore

Download `RyukGram_trollfools.zip` from the [latest release](https://github.com/faroukbmiled/RyukGram/releases/latest) and inject it into Instagram with TrollFools.

---

Open settings by holding the button at the top of your profile or the home button in the tab bar. Screenshots [below](#opening-settings).

## Features

### General
- Hide ads, Meta AI, Muse, Instagram Plus upsells and the TestFlight popup
- Declutter: every hide switch for suggestions, trending, surveys and promos in one place
- Max media quality in feed, reels and stories on any network, and for the photos you upload
- Reopen where you left off instead of Instagram jumping back to Home
- Start videos with sound on, even on silent, or muted, and silence the camera shutter
- Copy captions, comments, profile info and links, or select part of the text
- Clean shared links of tracking, and open links in a browser or from the clipboard
- Paste a Giphy link into any GIF search, pin favorite GIFs, save or hide image and GIF comments
- Instagram Plus features, native color picker and liquid glass controls
- Anonymous live viewing, accounts first in search and stat pills on Explore
- Notes: hide the tray or friends map, custom note themes, songs that pause your music app
- Add more accounts than Instagram allows
- Safari extension that opens Instagram links in RyukGram
- Open RyukGram from Instagram's settings or the shake menu

### Feed & filters
- Filters for age, type, length, paid partnerships, ads, AI, words, accounts and engagement, per place or shared
- Hide like this: an account, hashtag, word or AI posts in one tap, with undo
- Mute a song everywhere it plays
- Grid feed: your home feed as thumbnails with stats, quick actions and optional scrolling between posts
- Hide the stories tray, suggested posts, reels, threads or the whole feed
- Story tray without watched stories or muted accounts, or close friends only
- Hide people from search and suggestions
- Turn off autoplay in feed and Explore, stop background refresh, confirm pull to refresh
- Reorder or hide post buttons and their counts

### Reels
- Custom tap and hold controls, turn off hold to speed up, enhanced pause and play
- Auto scroll that skips sponsored and photo reels, and full screen that stays on as you scroll
- Playback panel for speed, seek, volume, brightness and picture in picture
- Download every episode of a series
- Unlock password locked reels
- Swipe left for the author's profile, post dates and profile reels sorted by views
- Reels limit per session or day, with breaks, strict mode and allowed places
- Disable reel scrolling everywhere or outside the Reels tab

### Action buttons
- Download, share, copy and expand menus on feed, reels, stories, DMs and profiles
- Pick what tap and hold do, rename actions, change icons and add sections
- One look per place for every button, the action button set apart, or invisible buttons that still work
- Put each story and chat button on screen, in Instagram's menu, or hide it
- Bulk download carousels and stories, save a photo post with its music
- Save the audio of posts, reels, stories and DMs
- Full screen viewer with zoom, speed, reverse, frame steps, Live Text, AirPlay, landscape and picture in picture
- Open, copy or share every link in a story

### Saving
- HD downloads up to 1080p with a quality picker and full resolution photos
- Save, share or copy any sticker, animated ones included
- Save everything from a profile, by count or date, or as a ZIP
- Download manager with history and redownload
- Open videos in VLC, Infuse and other players
- Your own file names for every save, with hidden metadata stripped if you want

### Gallery
- Private library for every download: images, video, audio and GIFs
- Filters, sorting and smart folders that fill themselves
- Repost any photo, video or GIF as a story, post or reel
- Photo, video and audio editor with filters, adjustments, text, speed, trims, added sound and GIFs
- Pick from it to send or post several at once
- Upgrade saved media to HD, save whole folders to Photos or share them as a ZIP
- Lock single folders with your passcode

### Stories
- Mark as seen manually or automatically, with views kept blocked
- Filter, sort and search story viewers, with their reactions
- Archive your stories with their viewers, answers and insights
- History of stories you watched and liked
- Auto-save stories from people you pick
- View mentions, reveal poll and quiz results, bypass Reveal stickers
- Story music up to 45 seconds, and long videos post as back to back parts
- Custom sticker colors, gradient text and fonts
- Add any story to yours, even when the owner turned resharing off
- Peek a story by holding its ring

### Messages
- Keep deleted and unsent messages in a searchable log with insights
- Keep disappearing and view-once media, even while Instagram is closed
- Activity notifications for reads, online, offline, typing and view-once opens, with an activity log
- Accurate active status, and turn yours off for a set time
- Read chats on your device only, hide typing from everyone or chosen chats
- Chat filters: unread, waiting on you, groups and more
- Auto-save photos and videos from people you pick
- Send any audio or video as a voice note with trim, speed, reverse and voice effects, and download voice notes
- Voice messages keep playing outside Instagram
- Private nicknames for people in your chats
- Chat themes with wallpapers, bubble and text colors, schedules and a generator
- Per-chat and per-account notifications, spam prevention and DM sender photos
- Counter that steps through your unread mentions in group chats
- Unsend several messages at once
- Scroll chat previews from the inbox without marking them as seen
- Export chats with their media as a page, PDF, text, JSON or CSV
- Hide shared reels, story rings and the call button

### Instants
- Send Instants from your album in full quality, also to your own lists, with edits and text
- Keep Instants unseen until you mark them
- Confirm with a preview of the exact photo, or watch a video first
- Screenshot Instants, or turn Instants off completely

### Calls
- Record voice and video calls, by hand or automatically for people you pick
- Save clips of the last seconds of a call

### Profiles
- Zoom or save profile pictures and highlight covers
- Follows you back indicator and full counts
- Search a profile's posts and tagged posts
- Spoof your profile details, badges and stats on your device, save them as presets, or clone any profile
- Follow request tracker with bulk confirm
- Browse your watch history, likes, comments and more, and clear them in bulk
- User hub for anyone: private notes, everything saved about them, hide their posts without unfollowing

### Profile analyzer
- Mutuals, non followbacks, new and lost followers and ghost followers, on demand or on a schedule
- Compare any two scans
- Follow, unfollow and remove in bulk
- Change history for names, usernames, bios and profile pictures
- Watchlist that saves new posts, stories and notes from accounts you pick, with import and export
- Log of profiles you visit

### Look & feel
- Themes for the whole app or each tab, with gradients, OLED, profile backgrounds and day & night switching
- Shareable presets that carry your theme, fonts, chat theme and app icon
- Custom fonts, imported or downloaded
- Notification pill with styles, sounds and history
- Reorder and hide tabs, change their icons, and add RyukGram or Instagram screens
- Home shortcut panel with your pinned settings
- Bring back the old Instagram logo
- Confirm likes, follows, reposts, calls and more, with an alert or an undo timer

### Security & privacy
- Ghost mode hides activity, typing, seen and story views, on a schedule or from Shortcuts
- Passcode or Face ID lock for the app, tabs, chats and archives
- Hidden chats per account, kept out of badges, search and notifications
- Mask device identifiers and model, and fake your location
- Everything RyukGram saves is encrypted on the device
- Hide RyukGram's buttons in screenshots and recordings

### Backup & more
- Export and restore the settings pages and data you pick, password-protected or as a plain ZIP
- Automatic backups on your schedule, on the phone or in Google Drive
- Setup profiles that switch with your accounts
- Feature lab with Instagram's hidden flags and tested presets
- Messages-only mode on a schedule
- Installation check that explains signing and notification problems
- Add the RyukGram source to your signing app right from settings
- Shortcuts links that flip any setting
- 18 languages, and Instagram itself in any supported language

## Translating

Export the strings from **Settings, Debug, Localization**, translate the right side of each `"key" = "value";` line, and open a pull request with `src/Localization/Resources/<code>.lproj/Localizable.strings`. Keep specifiers like `%@` and `%lu` as they are. Missing lines fall back to English, so partial work is welcome. Contributions are licensed under the same terms as RyukGram.

## Opening settings

|                                             |                                             |
|:-------------------------------------------:|:-------------------------------------------:|
| <img src="https://i.imgur.com/OnjLpZK.png"> | <img src="https://i.imgur.com/pHIuYTm.jpeg"> |

## Credits

RyukGram got its start from [SCInsta](https://github.com/SoCuul/SCInsta) by [@SoCuul](https://github.com/SoCuul), and I'm grateful for the foundation it gave the project. That code has since been fully rewritten and none of it remains, so RyukGram is its own separate codebase. It went closed source because earlier releases were being lifted and resold as paid tweaks, which is something I can't keep feeding, and I know some of you valued it staying open. Thanks to @SoCuul and the wider iOS tweak scene for paving the way.

- [**@SoCuul**](https://github.com/SoCuul) for SCInsta, the spark for this project
- [**@BandarHL**](https://github.com/BandarHL) for BHInstagram
- [**@VAXMG**](https://t.me/ciesIPAs) for OLED theme inspiration
- [**@euoradan**](https://t.me/euoradan) for experiment flag research
- [**@n3d1117**](https://github.com/n3d1117) for the Following feed
- [**BillyCurtis**](https://github.com/BillyCurtis/OpenInstagramSafariExtension) for the Safari extension base
- [**@asdfzxcvbn**](https://github.com/asdfzxcvbn) for ipapatch and zxPluginsInject
- Furamako, [@ZomkaDEV](https://github.com/ZomkaDEV), [@ch1tmdgus](https://github.com/ch1tmdgus), [@hooray804](https://github.com/hooray804), [@bruuhim](https://github.com/bruuhim), [@jaydenjcpy](https://github.com/jaydenjcpy), [@brunorainha](https://github.com/brunorainha), [@boss74x](https://github.com/boss74x), [@yesnt10](https://github.com/yesnt10), [@tranbinh02](https://github.com/tranbinh02), [@yannouuuu](https://github.com/yannouuuu), [@willybilly981](https://github.com/willybilly981), [@diemasmahendra](https://github.com/diemasmahendra), [@dddaaadddooo](https://github.com/dddaaadddooo), [@deleteBlack666](https://github.com/deleteBlack666), [@Watel2](https://github.com/Watel2), [@enachem681](https://github.com/enachem681), [@Berwiin](https://github.com/Berwiin), and [@Montathar0](https://github.com/Montathar0) for translations

## Support

If RyukGram earns a spot on your phone, you can keep it going here.

<div align="center">

<a href="https://buymeacoffee.com/axryuk"><img src="https://img.shields.io/badge/Donate-Support%20the%20project-E5484D?style=for-the-badge&labelColor=1F2430" alt="Donate" height="32"></a>
<a href="https://github.com/faroukbmiled/RyukGram"><img src="https://img.shields.io/badge/Star-the%20repo-6B7280?style=for-the-badge&labelColor=1F2430" alt="Star the repo" height="32"></a>

</div>
