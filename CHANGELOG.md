# Changelog

1.0 and later are on [Google Play](https://play.google.com/store/apps/details?id=dev.voidos.launcher). The 0.x open beta is on the [releases page](../../releases).

## 1.6

App icons on the notification bar, a gesture for Android's own notifications and quick settings, and a notification panel that can open over all your widgets.

**New**
- App icons on the notification bar: instead of the word Notifications, it shows the icon of every app with something waiting, then how many there are. To go back, turn off Show app icons under Settings > Notifications
- System panel gesture: swipe down, swipe up or double tap the home screen to open Android's notifications and quick settings. Off by default, under Settings > System panel gesture. It adds Android's permission to expand the status bar, which it grants without asking
- Each gesture starts one thing: one that is taken says what uses it, and picking it asks before turning the other off. The swipe that closes Void OS's notifications can still open Android's panel when they are already closed
- Overlap all: a new choice under Settings > Notifications > Widget conflict. The notification panel opens over every widget, the first one too, and none of them move

## 1.5

More commands and answers right in search, Android 14 support, a double tap to lock your phone, quick actions when you hold a favorite, and your own fonts.

**New**
- Quick actions: hold a favorite on the home screen and what that app offers, like New tab in Chrome, is at the top of the menu, up to four. Void OS has to be your home app for this
- Mark as read: hold a notification in the panel and choose Mark as read, and it is read in its app too, for apps that put a Mark as read button on their notifications, like most messaging apps. Dismiss is in the same menu
- Call someone: type cl and a number, or with Search contacts on, cl and a name; matching numbers show as you type. Your phone app opens with the number ready, and the call starts when you press Call. No new permissions
- Command history: the searches, places and numbers you use most come back as suggestions after their command (type fl and a space to see them), and the people you call most come first. Settings > Commands: turn it off, choose how many to remember, or clear it. Kept on the phone only
- Commands page in Settings: rename ws, fl and cl to anything up to 6 letters (with Reset and Reset all), pick the web search site and maps app, set the command color, and show contacts only under cl instead of in ordinary search
- Faint icons beside each row of the main Settings list
- More commands: ps searches the Play Store, st opens one of Android's settings pages (st wifi), tm starts a timer (tm 10m tea), al sets an alarm (al 7:30 or al 6pm gym), pl asks your music app to play something (pl daft punk), and tr opens your translation app, or a web search when the phone has none. Each can be renamed in Settings > Commands. Timers and alarms add Android's Set an alarm permission, which it grants without asking
- Answers in search: type a sum with = before or after it (= 12*7.5 or 12*7.5 =), or convert units with cv (cv 5 mi km, cv 70 f c). The answer shows as a row, and tapping it copies it. Nothing goes online
- With the status bar hidden, search and the app list now reach the top of the screen, and a widget at the top keeps a little room from the edge
- An X at the top right of every hold menu closes it
- The setup and shortcuts guides cover the commands, Mark as read, quick actions and the gestures, with new animations. The shortcuts guide shows once more after this update
- Hide status bar: under Settings > Customize look, off by default. Android's status bar goes away while Void OS is on screen, and a swipe down from the top edge shows it for a moment. Nothing is drawn under the camera
- Your own fonts: import a TTF or OTF file under Settings > Customize look > Font. Profiles remember the font, and an exported profile carries a copy of it
- Notification gesture: swipe up on the home screen to open the notifications and down to close them, or the other way round with the inverted choice. Off by default, under Settings > Notification gesture
- Lock gesture: double tap an empty spot on the home screen to lock your phone, and still unlock it with your fingerprint. Off by default, under Settings > Lock gesture. It needs Android's accessibility access, which Void OS uses only to lock the screen; turning the gesture off gives the access back
- Added Android 14 support (previously required Android 15)
- On a nearly square screen with Android 14, Void OS turns with the phone when auto-rotate is on; everywhere else it stays in portrait

**Fixes**
- The fl and ws commands work with Japanese and Chinese keyboards: the wide letters and wide space they type (ｆｌ　東京) count as the command, and the search box no longer asks the keyboard for English letters only

## 1.4

Profiles that save all your settings, app shortcuts in the app list and search, a second widget, square widgets you can resize, and an A–Z rail that is easier to hit.

**New**
- Profiles, at the top of Settings: save all your settings under a name and switch between setups with a tap. Each one is shown in its own accent color. A profile covers search, look, notifications, favorites, hidden apps, custom names, tags and icons, and app shortcuts; widgets stay as they are. Export one to a folder you pick, and import it again later or on another phone
- Find a place: type fl, a space and what you're looking for, like fl coffee, and the best result opens it in Google Maps or Waze. Pick which under Settings > Search settings > Find location; with neither app, it opens Google Maps in your browser
- App shortcuts in the app list: hold an app and choose Shortcuts to see what it offers, like New tab in Chrome. Tap one to open it, or turn it on to keep it in the app list and search, where you can rename it, tag it or give it its own icon. Settings > Search settings > App shortcuts has every app's shortcuts in one place. Void OS has to be your home app for this
- A second widget: hold the first one and choose Add a widget, or hold an empty spot. It goes below the first, or beside it when one is Square, left and the other Square, right; each has its own size, shape and place. On a short screen the open notification panel goes over the widgets, which show through it, or hides them while open: Settings > Notifications > Widget conflict
- Square widgets can be made taller or shorter: hold the widget, Resize widget, drag, Done. Make it square again puts it back

**Fixes**
- The A–Z rail answers to touches a little further from the screen edge, and as soon as your finger lands instead of after it moves
- The menu for holding an app scrolls when it is taller than the screen
- The resize handle no longer slips under the notification pill when a widget is stretched all the way down, and it follows your finger exactly
- The notification panel no longer jumps in size for a moment when it opens with a widget on the home screen
- A rare crash right after Void OS was updated or restarted, while it was reconnecting to your notifications

## 1.3

Void OS icons and Play Store icon packs on a new Icon themes page, square widgets, search that ignores accents, and keyboard fixes: hold menus only open from the screen, and Backspace leaves an empty search again with keyboard apps such as Titan Keys.

**New**
- Icon packs from the Play Store (ones made for Nova and other launchers) under Settings > Customize look > Icon themes. Pick one as your icon theme, or hold an app, choose Custom icon and pick any single icon from a pack
- Widgets can be a 2x2 square on the left or right of the home screen: hold the widget and pick a shape
- Search ignores accents, so meteo finds Météo (Settings > Search settings > Ignore accents, on by default)
- Notification panel Max height has a new Auto option: the panel fits your notifications and grows up to the widget or the top of the screen. Large, which always fills that space, is now the default
- On touch-screen phones, set how see-through the on-screen keyboard is (Settings > Keyboard > Opacity); the letters stay solid
- Choose the color of the notification count on the home screen (Settings > Notifications > Count color)

**Look**
- Icon themes (Settings > Customize look, under Theme): Void OS icons, the launcher's own line icons for everyday apps like Phone, Messages, Camera and Calendar and popular apps like Spotify, WhatsApp and YouTube, Google apps like Drive, Meet and Gemini, and Titan tools like FM Radio, NFC and Game mode, in three kits: Void (a thin light outline on black), Ghost (no tile, just the icon) and Quiet (dim grey). With a kit on, the Void mark and list button on Home become tiles in the same style and size as the favorites (without the outline in Void), a little bolder, and in your accent color when Match accent color is on. Themed icons is its own switch for the other apps; custom icons always win. Replaces Advanced options
- The bottom of Settings shows the Voidberry logo

**Fixes**
- Fixed: with a tall widget and little room, the opened notification panel slid up behind the bottom of the widget; the widget now makes room while the panel is open
- Fixed: on the Titan with the scroll assistant on, resting a finger on the keyboard opened Add a widget or other hold menus; holds now only count on the screen
- Fixed: with some keyboard apps, such as Titan Keys, Backspace in an empty search no longer went back to the home screen

## 1.2

A fix for on-screen keyboards such as Kika: search sits right on top of the keyboard again.

**Fixes**
- Fixed: with an on-screen keyboard such as Kika, search left a big gap between the search bar and the keyboard
- The custom web search box in Settings now scrolls fully above the on-screen keyboard

## 1.1

Themed icons, your choice of web search site, sizing for custom icons, how many contacts search shows, and widget fixes.

**New**
- Choose the web search site under Settings > Search settings > Web search: Brave Search (the default), DuckDuckGo, Google, Bing or Kagi, or paste your own search address with %s where the words go. Try it runs a test search
- Icon size screen for custom icons: after you pick an image, a live preview and a Size slider (50% to 150%) set how big it sits in the icon, then Set icon or Cancel. Smaller shows the whole image on a dark plate; on a keyboard, left and right change the size and Enter sets it

**Fixes**
- Fixed: Replace widget kept showing the old widget instead of the new one
- Fixed: a newly placed widget could stay blank until you held it; it now gets its size and draws right away
- Backing out of a widget's setup screen or the allow prompt while replacing a widget now keeps the widget you had, instead of leaving the space empty
- Fixed: the widget jumped, resized and flickered every time you came back to the home screen from the app list or search
- Going back to the home screen from the app list or search is instant, with no pause

**Settings**
- Settings > Search settings > Contacts shown: choose how many contacts search lists (1, 2, 3, 5 or 10) when Search contacts is on

**Look**
- Themed icons (Settings > Customize look > Advanced options): shows each app's one-color icon tinted with your phone's system colors, like themed icons on a Pixel. Off by default; apps without a one-color icon keep their usual icon, and custom icons stay as they are

## 1.0

The first Google Play release: everything in the 0.4 beta, plus custom app icons and web search from the search box.

**New**
- Custom app icons: hold an app, choose Custom icon and pick an image; it replaces that app's icon everywhere. Change icon and Remove custom icon are in the same menu
- Web search: type ws and a space before your words, and the best result opens Brave Search with them in your default browser. Void OS itself still has no internet permission
- The ws shows in its own command color once you type the space after it, pink to start with; change it under Settings > Customize look > Command color

**Fixes**
- Fixed: turning the phone sideways with a widget on the home screen closed the launcher

**Guides**
- The shortcuts guide has a new Search the web page, right after Type to search

**Look**
- The default accent color is white instead of red; any color you picked stays

**App icon**
- The app icon is the Void OS mark in white on black, instead of red

**Keyboard**
- Phones without a hardware keyboard now get an on-screen keyboard on the home screen, in search and in the app list; phones with a physical keyboard are unchanged
- New Settings > Keyboard page (touch phones only): Flat (quiet dark keys), Hardware keys (numbers and symbols printed on the keys, typed with alt) or your phone's own System keyboard
- Swipe typing: slide across the letters to spell an app's name, rename or tag. On by default, with a toggle in Settings > Keyboard
- Swipe typing works right from the edge of the screen: a word that starts on q, a, p or l no longer sets off the phone's Back gesture
- Key preview above your finger, optional vibration on each keypress, and hold backspace to delete quickly
- On the Flat keyboard, the Go key reads Go or Done to match the box you're typing in
- Types into every text box in the launcher, including rename, tags and the settings search fields; in Settings it only appears while you're typing in a box
- Back, a swipe down on the keys or a straight stroke down off the letters hides the keyboard; a tap brings it back
- Space opens and closes the notifications panel, same as the space bar on a hardware keyboard
- With the System keyboard, it stays up as you move between the home screen and the app list instead of closing and reopening

**Notifications**
- New "Always open" option under Settings > Notifications > Show on home screen: the panel stays open on the home screen instead of hiding behind the pill
- "Show when empty" keeps the open panel up even with no notifications, with a quiet "Nothing new" line
- Fixed: chat notifications from some apps (like Reddit) didn't show up

**Search**
- Results scroll: as many as fit on screen show, best match nearest the search box, the rest a scroll up. New Settings > Search settings > Results shown: All (the new default, up from 5) or up to 5, 10 or 20
- Tags that match what you type are highlighted in your accent color too, like a matching name, and shown in place of the app's first tag
- Letters that match what you type are highlighted in your accent color
- Fixed: with a dark text color, the best search result sat on a dark highlight and couldn't be read; it now gets a light one

**Favorites**
- Fixed: with several favorites or a large size, some favorites shrank while others stayed big. They now always stay one size, and the Favorites slider stops at the largest size where they all fit

**Home screen**
- Stays upright: the home screen no longer turns sideways with the phone

**Settings**
- Settings > Keyboard only appears on touch-screen phones; phones with a hardware keyboard no longer see it
- The Default home app row is gone from Settings; switch launchers from your phone's own Settings > Apps > Default apps

**Guides**
- The setup and shortcuts guides now match your phone: on touch-screen phones they talk about the on-screen keyboard, with a new page on putting it away and bringing it back

## 0.4 — beta

An on-screen keyboard with swipe typing for phones without a hardware one, a notifications panel that can stay open, scrolling search results with highlighted matches and tags, and favorites that always stay one size.

**Keyboard**
- Phones without a hardware keyboard now get an on-screen keyboard on the home screen, in search and in the app list; phones with a physical keyboard are unchanged
- New Settings > Keyboard page (touch phones only): Flat (quiet dark keys), Hardware keys (numbers and symbols printed on the keys, typed with alt) or your phone's own System keyboard
- Swipe typing: slide across the letters to spell an app's name, rename or tag. On by default, with a toggle in Settings > Keyboard
- Swipe typing works right from the edge of the screen: a word that starts on q, a, p or l no longer sets off the phone's Back gesture
- Key preview above your finger, optional vibration on each keypress, and hold backspace to delete quickly
- On the Flat keyboard, the Go key reads Go or Done to match the box you're typing in
- Types into every text box in the launcher, including rename, tags and the settings search fields; in Settings it only appears while you're typing in a box
- Back, a swipe down on the keys or a straight stroke down off the letters hides the keyboard; a tap brings it back
- Space opens and closes the notifications panel, same as the space bar on a hardware keyboard
- With the System keyboard, it stays up as you move between the home screen and the app list instead of closing and reopening

**Notifications**
- New "Always open" option under Settings > Notifications > Show on home screen: the panel stays open on the home screen instead of hiding behind the pill
- "Show when empty" keeps the open panel up even with no notifications, with a quiet "Nothing new" line

**Search**
- Results scroll: as many as fit on screen show, best match nearest the search box, the rest a scroll up. New Settings > Search settings > Results shown: All (the new default, up from 5) or up to 5, 10 or 20
- Tags that match what you type are highlighted in your accent color too, like a matching name, and shown in place of the app's first tag
- Letters that match what you type are highlighted in your accent color
- Fixed: with a dark text color, the best search result sat on a dark highlight and couldn't be read; it now gets a light one

**Favorites**
- Fixed: with several favorites or a large size, some favorites shrank while others stayed big. They now always stay one size, and the Favorites slider stops at the largest size where they all fit

**Settings**
- Settings that only work on touch-screen phones say so on phones with a hardware keyboard, instead of being hidden

**Guides**
- The setup and shortcuts guides now match your phone: on touch-screen phones they talk about the on-screen keyboard, with a new page on putting it away and bringing it back

## 0.3 — beta

Keyboard shortcuts for getting around, widget previews and resizing, a smarter favorites default, a custom bold text color, crisper app icon edges, and a swipeable guide to it all.

**Shortcuts guide**
- A short, swipeable guide to type-to-search, the space bar, swiping to clear a notification, backspace, long-press, hold-and-drag and adding a widget, each with a small animation — shown once after setup on a fresh install, and once again after any update that touches it
- Reachable any time from Settings > About > Shortcuts guide

**Home screen**
- Space bar opens and closes the notifications panel, same as tapping the pill

**Search**
- Backspace on an empty search box now returns to the home screen

**App list**
- Backspace now returns to the home screen, same as the list button

**Settings**
- Backspace now goes back a page, same as the arrow (typing in a search box still just deletes)

**Widget**
- Add a widget now shows a preview image and a Small/Medium/Large size estimate for each one
- Resizable widgets can be resized: hold the widget, Resize widget, drag, Done

**Favorites**
- First run (and Reset) now starts with fewer favorites on a narrower screen, instead of always trying for 7

**Appearance**
- The "Dark text" toggle is now a Text section: a full color picker (hue, saturation, lightness, or a hex code, with its own Reset color) plus a Bold text toggle, for search results, the app list and anything else drawn straight on the wallpaper
- Fixed: the top search result ignored the chosen text color; it now matches the rest of the list
- Default font changed to Roboto, now bundled like the other three fonts instead of whatever the phone's own default happens to be

**Notifications**
- New color pickers for the sender, message and app name in the notification panel
- The "Notifications" label on the home screen pill now follows the custom text color too

**App icons**
- Corners and the hairline outline are now baked into each icon with a real anti-aliased edge, instead of relying on the system's own rounding, which was showing jagged, stair-stepped corners on this screen
- Screen background is a near-black instead of pure black, which softens the glow some screens show around bright, saturated icons sitting right against true black

## 0.2 — beta

A performance pass, redesigned dialogs, a custom accent color, and a smarter notification panel.

**Performance**
- Startup work, hot-path allocations and idle wakeups trimmed
- App icons prewarm right after the index loads (and again if the icon-size slider changes), instead of decoding mid-scroll
- Icons fade in instead of popping in when they have to be rendered fresh

**Notifications**
- Group chats stack by member name instead of one line per message
- Tapping a notification opens its own conversation, not just the app
- Swipe either direction to dismiss a single notification
- Panel height is adjustable: Small, Medium or Large

**App list**
- Long-press menu redrawn with icons and a divider before Uninstall
- Added App info and Uninstall to the long-press menu
- Uninstall now asks you to confirm first, before Android's own confirm screen
- Fixed Uninstall: a missing system permission could stop Android's own confirmation from ever appearing
- A–Z rail ticks with haptic feedback while dragging between letters, and the jump bubble fades in and out

**Apps**
- Tags are now removable chips instead of a comma-separated line

**Appearance**
- Custom accent color: pick any hue, not just the six presets
- Settings icon redrawn as the Void OS mark
- New toggle: tint the settings and list icons with the accent color instead of grey

## 0.1 — first beta

**Home screen**
- Empty black home; up to 7 favorites, hold to reorder
- One optional widget slot
- Notifications collapse into a single pill, expanding to a panel grouped by app
- Dots on favorites with something new
- Adjustable wallpaper visibility, down to solid black

**Search**
- No search bar: type on the keyboard and results appear
- Matches app names, your custom names, and tags
- Enter opens the best match
- Optional contact and system-settings search
- Frequently opened apps win ties; app names only, no timestamps

**App list**
- A–Z rail, tap or drag
- Long-press an app to favorite, rename, tag or hide it

**Notifications**
- Read-only and in memory only; never stored
- Show always, never, or auto-hide after a set time
- Per app: sender and message, count only, or off
- Ongoing, media and progress notifications filtered out

**Appearance**
- Six accent colors, used only for dots, badges, the cursor and the A–Z rail
- Four fonts
- Size sliders for favorites, icons, and list and search
- Notification opacity; dark text for light wallpapers
- App icons keep their own colors

**Privacy**
- No internet permission
- No analytics, accounts or ads
- Contacts requested only if you turn on contact search
- System backup off

**Setup**
- First-run guide, reachable again from Settings
- Default home app shortcut
- Open-source licenses
