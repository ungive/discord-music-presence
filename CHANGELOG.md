# Changelog

## 2.3.7

- You can now hide the logo of streaming services by disabling the respective music API. Previously, the streaming service logo was always shown, even when the music API wasn't used. Since most music APIs are enabled by default, you will have to disable the respective music API under Discord > Services > Music APIs, in order for the logo to be hidden. Implements [#46](https://github.com/ungive/discord-music-presence/issues/46)
- Added the option to use music APIs with third-party clients of streaming services. You can now enable the Spotify, Apple Music, TIDAL or Deezer API for third-party clients of those streaming services. Note that at this time, this will then universally show the streaming service's logo to comply with music API terms. Implements [#965](https://github.com/ungive/discord-music-presence/issues/965)
- Added a setting to display the album name underneath your name. Due to Discord RPC limitations, this is only possible when the album name is shown on the first or second line of your presence. To be able to use this feature, you need to configure your presence that way, otherwise the "Album line" option under "Display type" is greyed out and shows a little help text. Implements [#406](https://github.com/ungive/discord-music-presence/issues/406)
- You now get a lot more control over how paused media is shown in your presence:
  - Added a setting to limit the amount of time paused media is shown in your status. You can choose a duration between 10 seconds and 1 hour, in 10 second increments, or a duration up to 24 hours, in 1 hour increments. Implements [#645](https://github.com/ungive/discord-music-presence/issues/645)
  - Added a setting to only show paused media after it played. Some media players report paused media before it is being played, this setting prevents this media from showing up then. This is enabled by default, but you can go back to the old behavior by disabling it under Discord > Appearance > General > Paused media. Implements [#1082](https://github.com/ungive/discord-music-presence/issues/1082)
  - Added a setting to never show media that finished playing as paused. Some media players report the last song that played as paused when there are no more songs in the queue, this setting prevents them from being displayed in your status. This setting is enabled by default. Implements [#1114](https://github.com/ungive/discord-music-presence/issues/1114)
  - Added a button to the tray menu to clear your status while paused media is active. This is useful when you don't want paused media to be shown after listening to music on certain occassions, without having to disable paused media entirely. Implements [#1089](https://github.com/ungive/discord-music-presence/issues/1089)
- Added two settings to hide the title and artist in the presence respectively. This way you can toggle between showing the title, artist and album individually. Implements [#900](https://github.com/ungive/discord-music-presence/issues/900)
- Added a setting to hide the album name when it matches the title. Implements [#898](<https://github.com/ungive/discord-music-presence/issues/898>)
- Significantly reduced the time until the first presence is visible on your profile and the time it takes to reconnect to Discord when switching between media players while using "Player name" for the "Profile display text" appearance setting. Fixes [#1112](https://github.com/ungive/discord-music-presence/issues/1112). Check the linked issue for more details
- Added a setting to change the display style of text. You can choose "Lowercase" and "Uppercase" to show all text in your status in lowercase or uppercase respectively. If you have ideas for new styles, feel free to open an issue! Implements [#1116](https://github.com/ungive/discord-music-presence/issues/1116)
- The app is now available as a native Windows ARM executable. Note that the installer itself remains x86_64, but it installs the ARM version of the app. Implements [#1135](https://github.com/ungive/discord-music-presence/issues/1135)
- Bug fixes and other improvements
  - Covers: Fixed premature cancellation of ongoing connection attempts to the cover image proxy server under certain circumstances, which lead to covers not being shown. Fixes [#911](https://github.com/ungive/discord-music-presence/issues/911)
  - Fixed very rare freezes of the app due to a bug in the cover image proxy client that caused thread starvation. Fixes [#902](<https://github.com/ungive/discord-music-presence/issues/902>)
  - TIDAL: Fixed the TIDAL API not working anymore due to a breaking change in their API that made all API requests fail. Fixes [#979](<https://github.com/ungive/discord-music-presence/issues/979>)
  - Linux: Fixed fatal media detection errors with some media players. Failing players now do not cause fatal errors anymore. Fixes [#930](<https://github.com/ungive/discord-music-presence/issues/930>)
  - Fixed changes to some player-specific metadata edits not being stored properly. Fixes [#884](<https://github.com/ungive/discord-music-presence/issues/884>)
  - Fixed some Unicode characters not appearing in the Discord presence. Fixes [#885](<https://github.com/ungive/discord-music-presence/issues/885>)
  - Linux: Players with the suffix `.pid<digits>` can now be detected by Music Presence. Fixes [#963](<https://github.com/ungive/discord-music-presence/issues/963>)
  - Fixed consistent "SSL server verification failed" errors for a relatively large group of people. Fixes [#972](<https://github.com/ungive/discord-music-presence/issues/972>)
  - Spotify: Fixed Spotify podcast settings not working anymore. Fixes [#884](<https://github.com/ungive/discord-music-presence/issues/884>)
  - mpv (Linux): Fixed mpv detection by matching instance suffixes with letters in them. Fixes [#1034](https://github.com/ungive/discord-music-presence/issues/1034)
  - When "Title line" or "Artist line" is selected for "Display text", the configured "Profile display text" is shown as the display text instead, when both the title or artist are not known or disabled
  - Fixed the album name being shown in place of the artist when settings like "Show the song title and artist on a single line" were enabled
  - Covers (Windows): Fixed missing cover images when using certain system-wide tunneling/proxying or VPN software that didn't work with IPv6 or had IPv6 disabled. Fixes [#839](https://github.com/ungive/discord-music-presence/issues/839)
  - Apple Music: Added a metadata preset to filter out media with only the title "Not Playing" in the latest Apple Music desktop app. This is enabled by default. Fixes [#1047](https://github.com/ungive/discord-music-presence/issues/1047)
  - Fixed album names erroneously being an empty string, when the album is not reported by a player. This was a regression caused by the addition of metadata edits/presets. This also fixes songs not being found with certain music APIs. Fixes [#1046](https://github.com/ungive/discord-music-presence/issues/1046)
  - Fixed missing album URL in the status, when the album name is not reported by the media player and is guessed from the API results
  - Apple Music (website): Added a fix for the Apple Music website, which consistently reports incorrect playback positions and track durations. If something breaks or malfunctions, this fix can be disabled in the advanced settings of Music Presence, to restore the original behavior. Fixes [#1041](https://github.com/ungive/discord-music-presence/issues/1041)
  - Improved player detection and identification to include documentation of caveats and quirks of specific media player implementations. This allows executing specific fixes only for specific player implementations that actually need those fixes
  - Implemented matching of the product name on Windows with media player identification, to allow for more fine-grained media player identification and more accurate documentation of media player caveats
  - Spotify: Fixed local files on Spotify sometimes being filtered out by the Spotify advertisement filter. Removed the filter from Metadata > Edits > Presets > Basic filters and turned it into a switch under the Advanced settings, as pure metadata filtering is insufficient to detect advertisements. This fix works with the Spotify desktop app on all operating systems. If you use the Spotify website or you installed it as on Windows 11 via Edge using an ad blocker is recommended, as ads cannot be detected reliably then. Fixes [#1050](https://github.com/ungive/discord-music-presence/issues/1050)
  - Deezer Removed the filter Deezer advertisement filter from Metadata > Edits > Presets > Basic filters. Deezer advertisements cannot be detected reliably anymore, as they are reported with normal song metadata, which makes them effectively indistinguishable from real songs. See [#1091](https://github.com/ungive/discord-music-presence/issues/1091)
  - Fixed the album URL not being shown, when the cover image is missing and the placeholder image is shown
  - Fixed the playing icon not being shown in some cases, when the large image is the player logo
  - Spotify: Fixed status not showing playing media from other media players, when Spotify is playing a Podcast and podcasts are never shown or when Spotify is playing a normal song and only podcasts are shown
  - AppleScript: Fixed slow media detection on app startup due to media not being polled immediately. Instead it was polled only after the poll interval elapsed once. Fixes [#1120](https://github.com/ungive/discord-music-presence/issues/1120)
  - AppleScript: Fixed old media information being reported when switching between AppleScript and MediaRemote. Fixes [#1122](https://github.com/ungive/discord-music-presence/issues/1122)
  - Fixed tray menu updates being delayed. This was because the rate limits for the Discord RPC were applied first before the tray menu was updated. The tray menu now updates instantly, which means you can also clear paused media instantly. Fixes [#1116](https://github.com/ungive/discord-music-presence/issues/1116)
  - TIDAL: Fixed media showing up in the Discord status that contained the current playlist name or user profile that is opened in the app. Fixes [#1124](https://github.com/ungive/discord-music-presence/issues/1124)
  - Metadata edits now show all filters and edits that are applied. This adds the "Remove bad start-up metadata" filter to the list of basic filters in Metadata > Edits > Presets in the settings, which was previously hidden
  - Settings: Fixed high CPU usage while the welcome panel of the settings window is opened. Fixes [#1125](https://github.com/ungive/discord-music-presence/issues/1125)
  - Spotify: Improved podcast identification and added a toggle in the Advanced settings to turn it off. Podcasts are now reliably identified in the Spotify desktop app on Linux and on Mac, when using the AppleScript media source. On other operating systems it's still guessed by checking for a missing artist, which can be unreliable and interfere with local files, when a local file doesn't have an artist, but it does have an album. Fixes [#1094](https://github.com/ungive/discord-music-presence/issues/1094)
  - Spotify on Mac via AppleScript: Fixed status showing track URLs like `spotify:local:<...>` when playing a local file. Only track and podcast episode URLs are shown in the Discord status now
  - Spotify: Fixed some songs not being found with the Spotify API. Fixes [#1095](https://github.com/ungive/discord-music-presence/issues/1095)
- New languages
  - TODO
- Added media players
  - Windows: TODO
  - Mac: TODO
  - Linux: TODO
  - Websites (Linux only): TODO

## 2.3.6

This is another maintenance release that adds a couple new features, fixes various bugs and comes with better documentation. Scrobbling to Last.fm will be released shortly after this update in version 2.4.0!

- Added links to track, artist and album pages for supported streaming services (Spotify, Apple Music, TIDAL and Deezer), if the respective music API is enabled under Discord > Services. You can now click the title, artist or album and the respective page will open in your browser. Implements [#345](https://github.com/ungive/discord-music-presence/issues/345)
  - The song link button ("Play on ...") is now disabled by default and optional, since clicking the track title now links to the song page. That means the status for streaming services can be completely button-free. This button can be enabled again though, if desired
- Added an option to add a custom button to your Discord status with custom text and a custom website link (optional). The custom button is always shown above other buttons. Implements [#773](https://github.com/ungive/discord-music-presence/issues/773)
- The presence is now set for all Discord clients that are running on the device, not just one. Toggling individual Discord accounts in the settings also properly toggles the status for that account with each client. Thank you to [@NotAFour](https://github.com/NotAFour) for the PR that makes this possible: [ungive/discord-rpc#1](<https://github.com/ungive/discord-rpc/pull/1>). Implements [#781](https://github.com/ungive/discord-music-presence/issues/781)
- Added toggles for presets that are applied to song metadata, like the removal of "- Single" and "- EP" with Apple Music, fixes for broken metadata and advertisement filters. You can find it under Metadata > Edits. More ways to edit metadata will come in version 2.4.0
- The Spotify API is now disabled by default under Discord > Services. This is in response to an [update to the Spotify API](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security) that added the requirement for Spotify Premium to use the API in Development Mode. Since Music Presence is not eligible for Production Mode and Development Mode applications are heavily rate-limited, you now need to enter your own Spotify API credentials and it will only work, if you have Spotify Premium
  - The individual player settings from the "Appearance" settings were moved here
- Increased the default image resolution for album covers from music APIs to 200x200 pixels instead of 100x100 pixels. You can now also select your preferred image size for album covers from music APIs under Discord > Services > Music API configuration. This is e.g. useful, if other tools make use of your current Discord status and you need higher-resolution cover images. Note that this currently does not apply to local cover images that are uploaded to the proxy server. Implements [#751](https://github.com/ungive/discord-music-presence/issues/751)
- Added a Welcome panel to the settings window with an introduction to the app, its features, how to get started and helpful links. It is opened automatically at first launch of the app. This should greatly help new users with setting up Music Presence and finding the information they need. Also added introduction panels for each major settings category
- Slowly migrating the documentation over to [docs.musicpresence.app](https://docs.musicpresence.app). You can still find the old documentation [here](https://github.com/ungive/discord-music-presence/tree/master/documentation). Contributions are highly appreciated in the documentation source code repository: [music-presence/documentation](https://github.com/music-presence/documentation). Thank you to [@StroepWafel](https://github.com/StroepWafel) for bringing my attention to [Zensical](https://zensical.org). Implements [#331](https://github.com/ungive/discord-music-presence/issues/331)
- The privacy policy is now located on the documentation website at [docs.musicpresence.app](https://docs.musicpresence.app) instead of in the GitHub repository. It's also updated to account for changes in the upcoming 2.4.0 update related to scrobbling. The sections and paragraphs related to scrobbling are not relevant for version 2.3.6
- Added a "Donate" panel to the settings window with a list of all donation options, information on how donating supports the project and links to the website. The "Donate" button in the tray menu now opens this panel instead of going straight to the website
- Bug fixes and other improvements
  - Reduced memory usage while all windows and menus are closed
    by not caching all media player icons in memory
  - Covers: Fixed local cover images not showing up in the status, when the device preferred IPv6, but the cover image proxy server was not reachable by the client via IPv6. This is fixed now by connecting via IPv6 and IPv4 in parallel. Implemented in [paullouisageneau/libdatachannel#1596](https://github.com/paullouisageneau/libdatachannel/pull/1596). Fixes [#623](https://github.com/ungive/discord-music-presence/issues/623)
  - Covers: Fixed some cover images consistently failing to upload.
    Fixes [#624](https://github.com/ungive/discord-music-presence/issues/624)
  - Covers: Increased the maximum cover image size
    for the custom/self-hosted cover image proxy
    from 128 pixels to to 1024 pixels.
    You can now show higher quality covers by self-hosting
    a [loon](https://github.com/ungive/loon) server
  - Linux: Now stripping any `.profile*` suffix from D-Bus service names
    so players like `JellyfinDesktop.profile...` can be detected
    without the random component.
    See [#605](<https://github.com/ungive/discord-music-presence/issues/605>)
  - Settings: Fixed input placeholder text color
    sometimes being hard to read in dark mode for some people.
    The color is now set explicitly, it wasn't before
  - Settings: The width of the category list on the side
    now dynamically adjusts to the longest word,
    based on the currently selected language
  - Linux: Fixed WebP covers, e.g. from Feishin,
    not showing up in the Discord status.
    Fixes [#727](https://github.com/ungive/discord-music-presence/issues/727)
  - Discord: The log file now displays the IPC file that is connected and the last 4 digits of the connected user ID for each operation, which should help with debugging, if there are issues with a Discord client not connecting or a Discord status not being set correctly for a specific account
  - Discord: Fixed empty album or artist names sometimes being shown in the Discord status
  - Discord: Now logging API error responses and message to assist with troubleshooting
  - Discord/Services: Fixed normal and animated album covers for TIDAL. This was broken because the TIDAL API now requires additional parameters to fetch cover art in one request. This caused normal and video album artwork to not show in the status. Fixes [#831](https://github.com/ungive/discord-music-presence/issues/831)
  - Discord/Services: Fixed an HTTP 400 error code with the Apple Music API when a country code is used that is not a valid storefront. The used country code is now validated by first retrieving all valid storefronts and the app falls back to "US", if the country is not supported. Fixes [#702](https://github.com/ungive/discord-music-presence/issues/702)
  - Discord/Services: Fixed an HTTP 400 error code with the Spotify API, when an invalid country code is used. Country codes are now validated against a list of all vlaid ISO 3166-1 alpha-2 country codes and the app falls back to "US", if the country code is invalid. Fixes [#667](https://github.com/ungive/discord-music-presence/issues/667)
  - Discord/Services: Fixed seemingly random HTTP 400 error codes with the Spotify API, which was caused by a change to the Spotify API that restricted the search result limit from 50 to 10 search results. Fixes [#667](https://github.com/ungive/discord-music-presence/issues/667)
  - Discord/Services: Fixed the Apple Music API not working anymore due to an error extracting the API key from the Apple Music website. Fixes [#838](https://github.com/ungive/discord-music-presence/issues/838)
  - Mac: Fixed TIFF cover images not showing up in the Discord status. Fixes [#835](https://github.com/ungive/discord-music-presence/issues/835)
  - Linux: Fixed music APIs overwriting the cover image URL that is directly reported by a media player. This sometimes caused the wrong cover image to be shown. Fixes [#843](https://github.com/ungive/discord-music-presence/issues/843)
  - Linux: Discord/Services: Fixed locally available cover image URLs being overwritten with music API URLs. This sometimes caused the status to show the wrong album cover image
  - Windows: Fixed newer settings that were introduced by a version that was installed via automatic updates being overwritten, when the app was launched with an older version that did not have this setting, e.g. from a ZIP archive. Fixes [#662](https://github.com/ungive/discord-music-presence/issues/662)
  - Mac: Fixed single-character songs not showing up in the status. This was due to an issue detecting a suitable UTF-8 locale. Fixes [#701](https://github.com/ungive/discord-music-presence/issues/701)
  - Settings: Improved the appearance of tabs under Discord > Appearance to look more modern
  - Discord: Improved responsiveness of status updates when skipping a lot of songs by limiting updates to 1 update per 4 seconds instead of the previous 2 updates per 5 seconds combined with 5 updates per 20 seconds (Discord limit), which would sometimes lead to long delays after skipping. Fixes [#825](https://github.com/ungive/discord-music-presence/issues/825)
  - Mac: Fixed Apple Music API not working for songs with certain non-ASCII characters like "Ÿ" in "JAŸ-Z". This was due to a bug in cpp-httplib: [yhirose/cpp-httplib#2482](https://github.com/yhirose/cpp-httplib/issues/2482). Fixes [#864](https://github.com/ungive/discord-music-presence/issues/864)
  - Spotify: Fixed some songs not being found due to a Spotify API bug where newer releases are not found, when the album name is explicitly used to search, even though the album name matches exactly. See [#873](https://github.com/ungive/discord-music-presence/issues/873)
  - Improved reliability of the hint that shows at first launch of the app, which explains that Music Presence lives in the tray menu, by requiring it to be confirmed or closed at least once in order to not be shown again, since there were some reports of people never seeing this hint
  - Moved to a new link redirect mechanism so external links in the app load faster
  - Linux: Added a workaround for an issue where the notifications are seemingly clicked without user interaction. Notifications that open links now open the link only on first click on Linux. Fixes [#622](https://github.com/ungive/discord-music-presence/issues/622)
  - Settings: Disabled scrolling for dropdown menus, as it would interrupt normal scrolling and often lead to changing a setting unintentionally, without a simple way to revert it
  - Updated Qt to 6.11.1. This raises the minimum macOS version from macOS 12 to macOS 13
- New languages
  - Added Serbian / српски &nbsp;—&nbsp; Thank you [Marko XCX](https://github.com/markoxcx)
- Added media players
  - Windows: Aiiko Music, Astra, Audion, Bloomee, Eclipse, Hummingbird, KKBOX, KuGou, Lyra, ncspot, NetEase Cloud Music, Psysonic, Qishui, Rune, ShairportQt, Sidra, Silphium, SiriusXM, Sonosano, Strawberry, Swing Music, Telegram, Trdo, VacuumTube, Voxity, WaveFlow, Windows Media Player, WindowsSpin
  - Mac: AdAmp, ampcast, AirPlay (Control Center), Bandcamp, Chromatix, ClassicTunes, Evervideo, Feishin, Finamp, Finer, Flacbox, HiFidelity, Hummingbird, JRiver, Kaset, KuGou, Nuage, NullPlayer, Optimus Player, Petrichor, Psysonic, QBZ, Qishui, SomaFM, Tunebar, TuneIn
  - Linux: ampcast, Aonsoku, Harmony, Jellyfin, mtoc, Namida, Parachord, Psysonic, QBZ, QMPlay2, ratune, Seanime, Shairport Sync, Shortwave, Sidra, SMPlayer, SONE, Voxity, Wora
  - Websites (Linux only): kugou.com, music.douyin.com, youtube-nocookie.com

## 2.3.5

This is a maintenance release to fix various bugs
and introduce a couple new features.
Meanwhile **Last.fm**&nbsp;**scrobbling** is currently in beta on the
[Discord server](https://discord.com/invite/7rc8dWD4ug),
if you are curious how far the progress is getting along
and if you want to give it a try!
Feel free to join the server and drop a message,
if you want to get access.
More information under "Scrobbling" in the settings window of the app.

- Added the option to display custom text in your status
  by setting a custom Discord application ID under Discord > Appearance.
  This can be done globally or per media player.
  You can select "Custom" for "Display text" or "Profile display text"
  and an example ID will be pre-filled alongside a useful help text. Implements
  [#520](https://github.com/ungive/discord-music-presence/issues/520)
- Added the option to enter your own music API credentials
  for Spotify and TIDAL.
  This helps with retrieving additional song metadata more reliably,
  especially for Spotify, whose API unfortunately gets rate limited heavily.
  In the settings, go to Discord > Services, then scroll down
  to find instructions how to create and enter your own credentials.
  Implements [#555](https://github.com/ungive/discord-music-presence/issues/555)
  - For instance, if you want all artists to show up for a song consistently,
    you should follow these steps to enter your own API credentials
    for the streaming services that you are using
  - The credentials you enter are stored locally on your device in stats.json.
    Do not share this file with anyone.
    Note that these credentials do not grant access to your Spotify account,
    so in the event that you do accidentally share them,
    someone else won't be able access your account with these credentials.
    Read the [documentation](https://github.com/ungive/discord-music-presence/blob/master/documentation/music-presence-files.md)
    to find out where this file is located
- Added the option to self-host a cover image proxy server
  and use it with Music Presence!
  Open the settings and go to Discord > Services,
  then scroll all the way down to "Custom cover proxy server".
  For instructions on how to get started, read the
  [documentation](https://github.com/ungive/discord-music-presence/blob/master/documentation/self-hosted-cover-image-proxy.md).
  - Self-hosting a cover proxy server allows you to show
    higher quality album covers in your Discord status,
    be independent of any outages of the server
    that is shared amongst all Music Presence users
    and takes some pressure off of the shared server
- Added the option to toggle your presence per Discord account.
  If you are using multiple accounts,
  you can now selectively disable the Discord presence for each account.
  The setting is located under Settings > Discord and
  by default the presence is enabled for all accounts you use
  - The IDs and usernames of the accounts you use Music Presence with
    are stored locally on your device in stats.json.
    Do not share this file with anyone,
    if you don't want to reveal which Discord accounts are your alt accounts!
    Read the [documentation](https://github.com/ungive/discord-music-presence/blob/master/documentation/music-presence-files.md)
    to find out where this file is located
- Added the option to hide the tray icon and to open the settings window
  when launching the application while it's already running.
  Also added the option on Windows to open the settings window
  when left-clicking the tray icon, which is disabled by default,
  in order to not break old behaviour. On Linux this is already the default.
  You can find these settings under General > Interaction. Implements
  [#503](https://github.com/ungive/discord-music-presence/issues/503)
- Added the option to explicitly set the country code
  to be used for music API requests.
  This can be necessary when your device's country is different
  from your streaming service account's country,
  which can lead to some songs not being found
  that have slightly different metadata in different countries
- Several improvements to the settings window:
  - Drastically improved startup time.
    Opening the settings should now feel instant
  - The settings window is now opened when the app is launched again.
    This is enabled by default and can be disabled in the General settings.
    This behaviour is always enabled, when the tray icon is disabled. Implements
    [#503](https://github.com/ungive/discord-music-presence/issues/503)
  - Added the option on Windows to open the settings window
    when left-clicking the tray icon. This is disabled by default,
    in order to not make it seem like the tray menu has been removed.
    On Linux this is already the default.
    This can be enabled under General > Interaction
  - Improved highlighting of selected and hovered categories in the sidebar
  - Reduced the use of lines and improved visibility of individual sections
  - Removed black borders around media player logos in the app
- Bug fixes and other improvements
  - Covers: Fixed the Discord status not updating anymore
    when the connection to the cover image server
    is unstable or lost frequently.
    This was due to Qt's WebSocket library sometimes freezing indefinitely
    causing all Discord status updates to be halted.
    The library that powers cover images
    ("[loon](https://github.com/ungive/loon)")
    now uses the magnificent
    [libdatachannel](https://github.com/paullouisageneau/libdatachannel)
    library for WebSocket communication.
    Fixes [#559](https://github.com/ungive/discord-music-presence/issues/559)
  - Covers (Apple Music):
    Fixed unnecessary connections to the cover image proxy server
    for Apple Music users, which lead to more load on the server than necessary.
    This bug was introduced in version 2.3.2
    when a second API was added for Apple Music,
    which lead to out of order processing and the proxy client connecting,
    even though the API loaded a cover URL from the API.
    Fixes [#368](https://github.com/ungive/discord-music-presence/issues/368)
  - Covers (Linux): Reusing previously uploaded cover images,
    if the image contents haven't changed,
    but the reported file path to the cover image changed.
    This is noticable e.g. with Strawberry,
    which changes the file path when changing the song,
    even when the cover image is the same
  - Linux: Music Presence is now built using GCC 10 instead of GCC 13,
    which should allow it to run on systems with an older version of libstdc++.
    Fixes [#440](https://github.com/ungive/discord-music-presence/issues/440)
  - Linux: Fixed MPRIS instance-suffixes not being parsed properly
    with some applications (e.g. "firefox.instance_1_2") and
    settings.json being flooded with "unknown" media player entries
  - Linux: Fixed occassional fatal media detection failure,
    when an application is closed.
    A warning message is logged instead now
  - Linux: Fixed fatal media detection error, when a media player would be used
    that does not wrap properties in a D-Bus "variant" type,
    like Harmonoid.
    Fixes [#444](https://github.com/ungive/discord-music-presence/issues/444)
  - Linux: Fixed occassional fatal media detection failure,
    when subscribing to updates from a media player
    immediately after discovering it fails
  - Apple Music: Fixed failing API requests with long song names due to
    the search query being limited to 100 characters
  - Linux: Implemented detection of media players
    which can only be uniquely identified by their D-Bus property
    "org.mpris.MediaPlayer2.Identity", but not by their service name.
    This adds support for VacuumTube
    ([#475](https://github.com/ungive/discord-music-presence/issues/475))
    and certain Cider installations
    ([#524](https://github.com/ungive/discord-music-presence/issues/524))
  - Windows: Added a "User-Agent" header to GitHub API requests
    to hopefully fix random automatic update errors for certain users
    [#348](https://github.com/ungive/discord-music-presence/issues/348)
  - Updated bundled OpenSSL to version 3.0 (LTS) and httplib to version 0.27.0
    and removed statically linked OpenSSL, which sometimes could cause crashes
    when used together with dynamically linked OpenSSL.
    Switched to managing dependencies with Conan instead of vcpkg.
    On Linux, the AppImage now bundles OpenSSL libraries
    and the deb and rpm packages properly declare OpenSSL as a dependency
  - Linux: Fixed startup failure on Linux, when Xwayland is not installed,
    and the warning message, when Xwayland was used for compatibility.
    On Wayland, the settings window now also has a proper window icon.
    Fixes [#465](https://github.com/ungive/discord-music-presence/issues/465)
  - Linux: Fixed some cover image URLs that contain or resolve to IP addresses
    in private networks being incorrectly identified as internet-accessible.
    Now all covers that are hosted in private networks
    are downloaded locally and then uploaded to the cover image proxy server.
    Fixes [#515](https://github.com/ungive/discord-music-presence/issues/515)
  - Apple Music: Fixed personal data showing in the Discord status,
    when the name of the station that is being listened to is in the track title
    instead of the artist or album field.
    Fixes [#449](https://github.com/ungive/discord-music-presence/issues/449)
  - Apple Music: Now filtering out tracks that only have "Connecting..."
    in their title and that have no other metadata.
    Fixes [#448](https://github.com/ungive/discord-music-presence/issues/448)
  - TIDAL: Fixed some tracks not being found with the TIDAL API
    due to an ambiguously formatted and thereby misinterpreted API response.
    Fixes [#525](https://github.com/ungive/discord-music-presence/issues/525)
  - All music APIs: Fixed an issue where tracks without an artist or album
    incorrectly had a random artist assigned to them.
    API requests are now only made when the title is non-empty
    and either the artist or album name is present
  - All music APIs: Fixed random additional artists being added to songs,
    when the API wouldn't find the right song by the artist,
    but other songs with a matching title
  - All music APIs: Fixed incorrect songs being matched
    that are not similar enough to the queried song title
  - Settings: Fixed "Profile display text" not changing
    for a specific media player, while being overridden
  - Settings: You can now override a Discord appearance setting
    for a media player to the same setting that is set globally
    by selecting it again. Previously, selecting it again would do nothing
  - Settings: Added suitable window size constraints. On Linux,
    if you are using a tiling window manager,
    the settings window should now be floating by default
  - Fixed the status showing up for a split-second
    after switching Discord accounts.
    The status is now cleared when Discord is closed or the account is switched
  - Windows: Fixed installer deleting all files
    in the selected install directory,
    when it's not the default installation directory.
    Since this can cause data loss when choosing directory with personal files,
    files are now not deleted anymore.
    Fixes [#498](https://github.com/ungive/discord-music-presence/issues/498)
- Added media players
  - Windows: Chillhop, Feishin, Fladder, FocalSonic, Freefy, Grover Podcast, Murglar, Musicloud, Nagi, Neutron
  - Mac: Apple TV, Audible, Discrete, IINA, Manet, Overcast, Prologue, Samply, VOX
  - Linux: DeaDBeeF, Feishin, Finamp, gmusicbrowser, Haruna, High Tide, Kasts, Metrolist, OuterTune, Poweramp, Rhythmbox, Sayonara, VacuumTube, Valent

## 2.3.4

This version fixes a bug that was introduced in version 2.3.3,
which caused the "Apple Music API" or "iTunes API" setting
to not stay enabled across app restarts.

## 2.3.3

Linux support is finally here!
The app should work just the same way as on Windows and Mac,
with one major difference: Websites are detected by default!
25 media players and 24 websites are supported out of the box.
This update also comes with a lot of
stability and reliability improvements for the Mac version
and several general bug fixes.

- Music Presence is now available for Linux!
  You can download the app as an AppImage, Debian package (deb),
  RPM package (rpm) or as a plain file archive (tar.gz).
  For distribution through other channels and availability with package
  managers, please follow the progress in this GitHub issue:
  [#425](https://github.com/ungive/discord-music-presence/issues/425)
  - 25 media players and 24 websites are supported out of the box!
    MPRIS is used to detect playing media and the app works with media players
    and websites alike. This means you can use the web player of your streaming
    service and it will be detected the same way as its desktop version.
    For a full list of supported media players
    read the list at the bottom of this changelog
  - The AppImage and tar.gz archive bundle all dependencies (via linuxdeployqt),
    while the Debian and RPM package properly declare their dependencies and
    only ship with binaries that cannot be provided by a system package
  - If you are running into problems, please
    [open an issue](https://github.com/ungive/discord-music-presence/issues)
- Various bug fixes and improvements for the Mac version
  - Added a new setting "Switch to AppleScript when an error occurs",
    which is useful when media detection through the native system interface
    (MediaRemote) breaks again in a future macOS update
    ([it has happened before](https://github.com/ungive/discord-music-presence/issues/165)).
    You can find this setting in the "Advanced" settings section.
    This setting is enabled by default.
    Closes [#403](https://github.com/ungive/discord-music-presence/issues/403)
  - In addition to this, you can now toggle between the native system
    interface (MediaRemote) and AppleScript automation without needing
    to restart the app. The app now instantly switches between the two
  - Fixed a memory leak with media detection which caused the
    associated Perl process to take up a lot of memory over time.
    Perl is used to detect media on your device, see the respective
    [source code](https://github.com/ungive/mediaremote-adapter)
  - Added detection of the parent application bundle identifier,
    which allows media players to be supported, which report e.g. as
    `com.apple.WebKit.GPU` in their bundle identifier. This can e.g. be the case
    with media players that use WebKit, Tauri or similar for their UI.
    Closes [#371](https://github.com/ungive/discord-music-presence/issues/371)
  - Fixed only one player working with AppleScript, when the AppleScript
    automation permission check is performed for two players at the same time,
    e.g. when launching Music Presence with Spotify and Apple Music both
    opened
  - Fixed a rare potential for a freeze when closing the app due to
    AppleScript blocking indefinitely sometimes
  - Fixed media not being cleared while using the native system
    interface, when the player stops reporting any media without being fully
    closed
  - Fixed tracks without a title being shown in the status,
    which happened sometimes e.g. when switching tracks in the TIDAL app
  - Fixed an issue with TIDAL where the title updates first
    and the artist updates about half a second later.
    The fix only applies to TIDAL.
    If you have a similar issue with another media player, please
    [open an issue](https://github.com/ungive/discord-music-presence/issues).
    Fixes [#438](https://github.com/ungive/discord-music-presence/issues/438)
  - Switched to using the MediaRemote framework
    via the [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter)
    on macOS Sonoma and earlier.
    The app was still using the old code which stopped working with macOS 15.4,
    but the adapter should now be stable enough
    to justify using it on all macOS versions.
    Should there be any problems, please
    [open an issue](https://github.com/ungive/discord-music-presence/issues)
- Other bug fixes and improvements
  - Fixed a disconnect/reconnect loop from the cover image server that affected
    Apple Music users only, due to a subtle bug that only occured when two APIs
    were considered for use (the iTunes and Apple Music API in this case).
    This also lead to being connected to the server, in cases where it wasn't
    needed.
    Fixes [#368](https://github.com/ungive/discord-music-presence/issues/368)
  - Fixed an issue where only one track is picked up by Music Presence
    when you are playing multiple tracks in the same media player.
    You can now play any number of tracks and the one that was last updated
    is shown in your status.
    Fixes [#394](https://github.com/ungive/discord-music-presence/issues/394)
  - Fixed incorrect interpretation of part of the TIDAL API response
    that would make most API requests fail
  - Fixed a crash when opening the settings window and a player is shown
    which has no icon (only affected Linux)
  - Fixed neither the Apple Music API nor the iTunes API being enabled by
    default, while other APIs are enabled by default
- New languages
  - Added Greek / Ελληνικά &nbsp;—&nbsp; Thank you [Jim The Cow](https://github.com/jimthecow001)
  - Added Portuguese (Brazil) / Português (Brasil) &nbsp;—&nbsp; Thank you [SoundBlaster1998](https://github.com/SoundBlaster1998)
- Added media players
  - Linux: Amberol, Audacious, Cider, Clementine, cmus, Elisa, foobar2000, fooyin, Gapless, GNOME Music, Harmonoid, KDE Connect, kew, Lollypop, MPD, mpv, MusicBee, Quod Libet, Recordbox, Spotify, Strawberry, Tauon, TIDAL, VLC, YouTube Music
  - Websites (Linux only): Amazon Music, Anghami, Apple Music, Apple Podcasts, Bandcamp, Deezer, iBroadcast, IDAGIO, JioSaavn, KHInsider, NetEase Cloud Music, 网易云音乐, Pandora, Plex, Pocket Casts, Podurama, Qobuz, QQ Music, SoundCloud, Spotify, TIDAL, Yandex Music, YouTube, YouTube Music
  - Windows: Chromatix, FluentCast, iBroadcast, IDAGIO, KHInsider, Musbox, Rise Media Player, untitled
  - Mac: Amperfy, Anghami, Aonsoku, Eter, Infuse, Longplay, Swinsian, Triode

## 2.3.2

This update comes with a feature many of you waited for:
"Listening to Artist"! Instead of the player name you can now show
the artist you are listening to or even the title of the song
after the "Listening to" text under your name.
You now also have the option to use the "Watching" activity type
and I added new controls in the "Discord" and "Services" settings tabs.
For Apple Music users, there are also animated album covers now!

- Added "Listening to Artist" and
  "Listening to Title" options to the settings,
  which show the name of the artist or the media title
  in the text under your name respectively, instead of the player name.
  This setting is located under the new "Display text" option
  in the Discord "Appearance" settings and is enabled by default.
  Note that this shows the entire line that contains the artist or title.
  Implements [#229](https://github.com/ungive/discord-music-presence/issues/229)
  - You can always go back to showing the player name or "Music"
    after "Listening to" by setting "Display text"
    to "Player name" or "Media type" in the "Appearance" settings
  - If you do show the artist or the title,
    you can also configure whether the media player name
    or the media type shows in the activity on your profile card
    with the "Profile display text" setting
  - Thank you to [@foxfirecodes](https://github.com/foxfirecodes)
    and [@advaith1](https://github.com/advaith1) for
    [making the necessary changes](https://github.com/discord/discord-api-docs/pull/7674)
    in the Discord API!
- Added animated album covers for Apple Music.
  You need to enable this manually by checking "Get animated album covers"
  in the new "Music API configuration" section of the "Services" category in the settings.
  Animated album covers may take 10-20 seconds to load at the moment,
  but this [will be improved](https://github.com/ungive/video-conversion-service/issues/1).
  The "Apple Music API" must be enabled under "External services" for this to work.
  This feature is **experimental** and may stop working in the future
  or be removed entirely without notice.
  Powered by [ungive/video-conversion-service](https://github.com/ungive/video-conversion-service).
  Implements [#123](https://github.com/ungive/discord-music-presence/issues/123)
- Added "Watching" as an option under the new "Activity type" setting.
  You can now choose between all available activity types:
  "Listening", "Watching" and "Playing".
  Currently all players use "Listening" by default.
  Better defaults for video players will be added in a future update.
  Implements [#297](https://github.com/ungive/discord-music-presence/issues/297)
- Added new settings under the "Discord" category:
  You can now see all enabled media players at once
  and enable or disable them without having to play media first.
  Players can also be disabled by default
  and you can reset all player states back to their default setting.
  This should make it much clearer what media will be shared and which won't.
  Implements [#300](https://github.com/ungive/discord-music-presence/issues/300)
- Added new settings and improvements for external services and music APIs
  - Added a new settings category "Music API configuration" under "Services"
  - Country codes are removed from links to streaming services in your status
    and thereby don't indirectly reveal in which country you live anymore.
    This is done on a best-effort basis as
    removing the country code is a [manual text replacement](https://github.com/ungive/discord-music-presence/issues/336#issuecomment-3075076617).
    Check your status for each streaming service, to be sure.
    If you see a country code in a link, please
    [report this](https://github.com/ungive/discord-music-presence/issues/new?template=bug.yml).
    Fixes [#336](https://github.com/ungive/discord-music-presence/issues/336)
  - Added the Apple Music API as an alternative to the iTunes API
    in the "Services" category of the settings. When updating,
    the Apple Music API is enabled automatically inplace of the iTunes API,
    if the iTunes API was enabled before.
    This improves support for additional artists
    and allows you to have animated album covers
  - Added the "Get additional artists" setting to control
    if all artists for a song are retrieved from music APIs
    and shown in your status.
    Part of [#332](https://github.com/ungive/discord-music-presence/issues/332)
  - Added the "Get album cover images" setting to control
    whether cover images are retrieved from music APIs and used in your status.
    Cover images from media players are not used when this is enabled.
    Part of [#332](https://github.com/ungive/discord-music-presence/issues/332)
  - Added the "Guess the album when it's missing" setting
    for the case when a media player does not report the album name.
    The album name is then guessed.
    This must be enabled to show cover images retrieved from music APIs
    for players that do not report the album name, e.g. TIDAL on Windows.
    You can disable this if the wrong album name is showing in your status.
    When incorrect album covers show,
    you can try enabling "Always use local cover images" in the settings first.
    Part of [#332](https://github.com/ungive/discord-music-presence/issues/332)
  - Added a setting "Send your country code"
    which uses your country code with music APIs.
    This is required by some APIs and can improve search results
    and might be needed to find songs
    that are unavailable in certain countries.
    When disabled, "US" is used as a fallback
    for APIs that require a country code.
    For this setting to take effect on previously listened to songs
    you will need to restart the app or wait for the internal cache to clear.
    This is enabled by default.
    Part of [#332](https://github.com/ungive/discord-music-presence/issues/332)
    and [#336](https://github.com/ungive/discord-music-presence/issues/336)
- Bug fixes and other small improvements
  - Added a toggle "Never show podcasts" to the Spotify settings
    to filter out podcasts
    for better feature-parity with the official Spotify integration.
    Implements [#314](https://github.com/ungive/discord-music-presence/issues/314)
  - Spotify podcasts now show the album name
    in the "state" or "details" fields (first or second line)
    instead of "large_image_text" field (hover text of the large image).
    This allows you to swap the episode name and podcast name
    or show them on the same line and shows the podcast name
    when "Artist line" is selected under "Display text".
    Enabling "Show the album name when the artist is missing"
    basically treats the album name as if it is the artist now
  - Improved length limit handling of strings sent via Discord RPC.
    All strings that are too long or too short are truncated/adjusted now
    with a proper warning in the log file.
    Also fixed truncated URLs always being malformed,
    which caused setting the status to fail
    (happened often when using the iTunes API)
  - Updated [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter)
    to v0.4.2 which fixes a rare fatal error that caused media detection to stop until restarting the app.
    Fixes [#306](https://github.com/ungive/discord-music-presence/issues/306)
  - Fixed use of the beta TIDAL API to accomodate for the
    [breaking changes](https://github.com/orgs/tidal-music/discussions/170)
    made on June 16. Requests to it are now about 2x slower because
    of [another likely uncircumventable roundtrip](https://github.com/orgs/tidal-music/discussions/170#discussioncomment-13751140)
    to get cover artworks
  - Fixed duplicate artists displaying in the status with the iTunes API.
    This is only a limited fix because this API reports all artists combined in a single field.
    Use the Apple Music API for better multi-artist support
  - Fixed a rare deadlock within the media processing pipeline
  - Added an "Enable presence" setting to the "Discord" settings category
  - Removed the "Show 'Music' instead of the player name" setting
    in favor of the "Media type" option under the "Display text" setting.
    If you had "Music" enabled before then the "Media type" option
    is selected automatically for you under "Profile display text"
  - Removed the "Display your status as a 'Playing' activity" setting
    in favor of the new "Activity type" setting.
    If you had this enabled, then the "Playing" option
    is selected automatically for you.
  - Fixed "Always show 'a Podcast' when listening to podcasts" not working for Deezer
  - Added an explanation for AppleScript automation to the "Advanced" settings on Mac. Implements [#308](https://github.com/ungive/discord-music-presence/issues/308)
  - Fixed crash when the updater fails to initialize (rarely happens)
  - Fixed autostart being disabled on Windows
    after uninstalling and reinstalling the app.
    The autostart setting is now saved in settings.json
    and restored when the app is reinstalled.
    Fixes [#293](https://github.com/ungive/discord-music-presence/issues/293)
- New languages
  - Added Turkish / Türkçe &nbsp;—&nbsp; Thank you [yura](https://github.com/yurabyte) and [Cane](https://github.com/caneabi)
  - Added Belarusian / беларуская &nbsp;—&nbsp; Thank you [owl](https://github.com/thaiowl)
  - Added Hebrew / עברית &nbsp;—&nbsp; Thank you [Macro](https://github.com/qadqod)
  - Added Chinese (Simplified) / 简体中文 &nbsp;—&nbsp; Thank you [Estarmel](https://translate.codeberg.org/user/Estarmel)
- Added media players
  - Windows: Bandcamp, Namida, Pandora
  - Mac: Apple Books, Musicer

## 2.3.1

- Added a settings window to replace the three menus in the tray
  - The "Appearance", "Player" and "Settings" menus are now removed
    and all settings that were accessible there
    have been moved into a dedicated window.
    To open it, press "Settings" in the tray menu. This implements
    [#44](https://github.com/ungive/discord-music-presence/issues/44)
  - This was a much needed change to allow deeper customization in the future
    and to allow for more complex configuration. See
    [scrobbling](https://github.com/ungive/discord-music-presence/issues/53),
    [showing the artist name](https://github.com/ungive/discord-music-presence/issues/229),
    [fine-grained status customization](https://github.com/ungive/discord-music-presence/issues/42) and
    [blacklisting tracks](https://github.com/ungive/discord-music-presence/issues/62)
  - Modifying settings should now be much more accessible than before.
    Player-specific settings are organized into tabs in the Appearance menu
    and you can modify settings for all players at the same time
- Fixed all media detection for all Mac versions, including macOS 15.4 and above
  - Music Presence now works with all media players again.
    This fix is enabled by default.
    See [#245](https://github.com/ungive/discord-music-presence/issues/245)
  - If you want to keep using the original fix for macOS,
    which used Automation with AppleScript,
    you can switch back to it under
    "Settings" > "Advanced" > "Use AppleScript automation".
    Make sure to fully restart the app for the change to take effect.
    Note that AppleScript automation only works with Apple Music and Spotify
- Music Presence for Mac is now signed and notarized!
  - You will no longer get the "unidentified developer" warning
    and you no longer have to perform workarounds
    in order to bypass Gatekeeper and open the app.
    My developer ID is "Jonas van den Berg (U64422JR94)"
  - Donations are welcome, if you want to help sustain the costs
    of the Apple Developer account that is needed for notarization:
    [donate.musicpresence.app](https://donate.musicpresence.app)
  - Animated cover images for Apple Music will arrive
    in one of the next updates!
    See [#123](https://github.com/ungive/discord-music-presence/issues/123)
- Added app news. You will now get a popup on app start whenever there are
  news regarding Music Presence development
  - News will only be published occassionally and only
    when the news are important enough
    that all Music Presence users need to be reached.
    If you want to get all the news, feel free to
    [join the Discord server](https://discord-invite.musicpresence.app/)!
  - I will publish the first news a few weeks after version 2.3.1 released.
    Stay tuned!
- Bug fixes and improvements
  - Added the option to manually override the tray icon and app theme.
    Implements [#190](https://github.com/ungive/discord-music-presence/issues/190)
  - Fixed the Mac app icon to follow Apple design guidelines.
    Fixes [#223](https://github.com/ungive/discord-music-presence/issues/223)
  - Fixed Windows autostart setting not being removed when uninstalling the app.
    Fixes [#250](https://github.com/ungive/discord-music-presence/issues/250)
  - Fixed the potential for some deadlocks,
    when toggling the presence on and off
    and within the media processing pipeline
  - Fixed a bug in the media processing pipeline
    which did not fire a pipeline run (and a Discord status update)
    when multiple pipeline hooks were configured at the same time
  - Fixed the "View changelog" button which was not working
    when "Notify when a new version is available" was disabled
  - Fixed updates installing multiple times for the same version,
    when clicking "Check for updates" after installing an update
  - The section for offline players now has an explanation text,
    thanks to the settings window.
    This fixes [#36](https://github.com/ungive/discord-music-presence/issues/136)
  - Added an option "Show the album name when the artist is missing",
    mainly for podcasts which often do not have artist information.
    Fixes [#193](https://github.com/ungive/discord-music-presence/issues/193)
  - Added an option to always use local cover images,
    for cases where an album cover from an API would be a different version.
    This is disabled by default. Part of
    [#219](https://github.com/ungive/discord-music-presence/issues/219)
  - Added an option to alternatively display the "Listen to this song" button
    as "Play&nbsp;on&nbsp;..." for better feature parity
    with the official Spotify integration. Part of
    [#219](https://github.com/ungive/discord-music-presence/issues/219)
  - Fixed an app freeze on Mac when using AppleScript automation.
    Fixes [#227](https://github.com/ungive/discord-music-presence/issues/227)
  - Fixed a bug with cover images, where the proxy client would
    disconnect and reconnect again when reusing a previously uploaded image,
    due to not being put out of idling
- Languages
  - Added Arabic / العربية &nbsp;—&nbsp; Thank you [Mystic](https://github.com/Mysticnotthemighty)
  - Added Portuguese (Portugal) / português europeu &nbsp;—&nbsp; Thank you [SoundBlaster1998](https://github.com/SoundBlaster1998)
- Added media players
  - Windows: QQ Music (QQ音乐), Screenbox, Stream Music, WSA (Windows Subsystem for Android), YesPlayMusic (NetEase Cloud Music, 网易云音乐)
  - Mac: Cog, DaftCloud, Plexamp, Submariner

## 2.3.0

- This updates comes with a lot of changes to the source code of the app
  that drastically improve maintainability and extensibility for the future.
  The app now processes media in a structured and modular way
  which allows detected media to be prepared for multiple uses cases,
  not just a Discord status.
  Previously a Discord status was the only feature in mind,
  now it is possible to very easily add more ways to handle media,
  which lays the foundation for future developments!
  - I will be working on last.fm scrobbling next, stay tuned!
    The progress is tracked in
    [#53](https://github.com/ungive/discord-music-presence/issues/53)
  - For more information about these changes see the related GitHub issue:
    [#84](https://github.com/ungive/discord-music-presence/issues/84)
  - For a roadmap of features I am planning to work on in the future,
    click [here](https://roadmap.musicpresence.app)
- Great news for macOS users:
  Music Presence now works again with macOS 15.4 and newer!
  Although it is compatible with far less players
  due to the changes Apple has introduced with version 15.4 of macOS.
  - On devices that use macOS 15.4 or newer,
    Music Presence now only works with Apple Music and Spotify.
    In a future update TIDAL and possibly YouTube Music will work as well.
    Music Presence still works like before with macOS versions older than 15.4.
  - Automation of these media players is mandatory for this
    and needs to be granted when prompted.
    You will get the automation prompt automatically
    once you start any of these two media players
    while Music Presence is running.
    Denying automation will disable the player
    until it is manually granted in the system settings.
    This fixes [#165](https://github.com/ungive/discord-music-presence/issues/165)
  - Support for TIDAL is tracked in this issue:
    [#211](https://github.com/ungive/discord-music-presence/issues/211)
  - Support for YouTube Music is tracked in this issue:
    [#211](https://github.com/ungive/discord-music-presence/issues/212)
- Bug fixes and improvements
  - Integrated the Spotify API for Spotify,
    which adds additional artists of a song
    and a "Listen to this song" button to your status.
    [#166](https://github.com/ungive/discord-music-presence/issues/166)
  - Integrated the iTunes API for Apple Music,
    which adds a "Listen to this song" button to your status
    and adds a progress bar to your status for some users
    where the Apple Music app does not report the song duration.
    Closes [#159](https://github.com/ungive/discord-music-presence/issues/159)
    and [#166](https://github.com/ungive/discord-music-presence/issues/166)
  - Fixed integration of the TIDAL API.
    TIDAL now shows all artists and animated album covers again.
    Fixes [#150](https://github.com/ungive/discord-music-presence/issues/150)
  - Fixed occassional incorrect matches with search results from music APIs
    where a song would be selected that only partially matches
    with the actual song title
  - Applications are now ordered alphabetically in the tray menu
  - Fixed cover images showing a question mark when the proxy client disconnects
    instead of attempting to reconnect or using a fallback image
  - Fixed Player menu to not show disabled players anymore,
    to always show the player that is currently active
    and to update when a player is disabled.
    When no player is enabled, the player that had the latest media changes
    is shown in the Player menu
  - Fixed a rare crash on Windows when the SMTC library would
    return empty values for certain media properties
  - Fixed improper handling of irrecoverable SMTC errors on Windows.
    Media detection is now restarted whenever such an error occurs,
    e.g. "The RPC server is unavailable" or "The remote procedure call failed"
  - Fixed not handling the media with the most recent metadata updates.
    Detected media is tagged with a timestamp,
    which is now only updated when there are metadata updates.
  - The song duration is now rounded to the nearest second
    instead of being floored.
  - Removed the MusicBrainz API as it does not serve much purpose,
    it often does not yield any search results
    and it is rather slow.
    I recommend to properly tag your local files
    or use a media player that reports all song metadata,
    not just partial data.
    If you have a use case for it, feel free to
    [open an issue](https://github.com/ungive/discord-music-presence/issues)
- Privacy Policy ([link](https://github.com/ungive/discord-music-presence/blob/master/PRIVACY.md))
  - Mentioned the use of the Spotify API and iTunes API (Apple)
  - Clarified under which circumstances these and other APIs are used
- Languages
  - Added Finish / Suomi &nbsp;—&nbsp; Thank you [ekimeister](https://github.com/ekimeister)
  - Added Romanian / Română &nbsp;—&nbsp; Thank you [Liviu](https://github.com/liviu-hariton)
  - Added Czech / Čeština &nbsp;—&nbsp; Thank you [Ondřej Kučera](https://github.com/kucendro)
- Media players
  - Added (Windows):
    ampcast, Emby, JioSaavn, Mini Radio Player, Moosync, MPC-HC,
    PotPlayer, Roon, Saturn (Deezer), Sonixd, Supersonic, Tauon and Wora
  - Added (Mac): Doppler, Moosync, Plex, re:AMP, Roon and VLC &mdash;
    These only work with versions of macOS prior to 15.4
  - Better support for existing players with added player identifiers
    - Windows: foobar2000, iTunes, Podurama, Spotube, WACUP, Yandex Music
    - Mac (prior to macOS 15.4): Dopamine, Pocket Casts
  - Miscellaneous
    - iTunes can now be displayed as "Apple Music"
- This update involves around 25.000 new lines of code in nearly 1500 commits
  and took months to complete.
  Most of these are attributed to the new way of handling media.
  About 8.000 lines of code are mere software tests to ensure proper function.
- If you want to support my work, you can find several donation options [here](https://donate.musicpresence.app).
  A small monthly donation allows me put more time into this project and
  make [planned features](https://roadmap.musicpresence.app) a reality quicker. 
  Thank you to everyone who has been supporting me this far!

## 2.2.8

- Added alternative placeholder images for the case
  when there is no cover image available.
  In the "Settings" menu
  you can now choose between the media player logo (the default),
  a music note, a physical CD, the playback status (playing/paused symbol)
  and the Music Presence logo
- Third-party clients for streaming services
  now have an option in the "Player" menu
  to display the player as the streaming service itself
  but without the logo/branding for that streaming service
  - Spotube can now be displayed as "Spotify"
  - Cider can now be displayed as "Apple Music"
  - Any future supported third-party client will have this option too
- Updated the internal list of media players to version 3
  which is a big improvement over the previous version
  that makes maintaining known media players much easier and efficient
  and opens up new possibilities for features in the future
  - Source: https://github.com/music-presence/media-players
  - Versions of Music Presence prior to 2.2.8
    won't get updates for supported media players anymore.
    If your media player is not detected as of this version,
    then you will have to update Music Presence
- Bug fixes and improvements
  - Fixed update failure when another new version is installed
    while a restart is pending for a previously installed update.
    Fixes [#89](https://github.com/ungive/discord-music-presence/issues/89)
  - Fixed setting "Show Music instead of the player name"
    showing as overridden, when any setting for the current media player
    is overridden.
    Fixes [#90](https://github.com/ungive/discord-music-presence/issues/90)
  - Fixed crash on Mac when changing the language,
    caused by improper termination of still-running threads
    that attempt to access deallocated memory.
    Fixes [#92](https://github.com/ungive/discord-music-presence/issues/92)
  - Fixed crash on Mac when changing the language,
    caused by not unregistering now playing notification observers
    and old observers attempting to read deallocated memory
  - Fixed a small memory leak with media detection on Mac on an application reload,
    e.g. when changing the language in the settings
  - Fixed negative numbers in the progress bar of the status
    when the duration of media is too high by limiting the duration
    and removing the duration entirely
    when the duration is unrealistically high
  - Fixed certain TIDAL songs showing as the incorrect version in the status
    due to how the TIDAL API formats versions of some songs
  - Fixed a potential for incomplete player icon downloads
    when media players are updated at the start of Music Presence
  - Downloaded icons of supported media players
    (located in `%APPDATA%\Music Presence\assets` on Windows
    and `~/Library/Application Support/Music Presence/assets` on Mac)
    are now re-downloaded whenever they got an update
    and old unused icons are now automatically deleted.
    Music Presence now also only downloads supported players and icons
    for the platform it is running on instead of all players for all platforms
- Languages
  - Added Slovak / Slovenčina &nbsp;—&nbsp; Thank you [Tibor Stegmann](https://github.com/stegmann-tibor)
  - Added Japanese / 日本語 &nbsp;—&nbsp; Thank you [momizi06](https://github.com/momizi06)
  - Added Vietnamese / Tiếng Việt &nbsp;—&nbsp; Thank you [longnuub](https://github.com/coderheck)
  - Added Hungarian / Magyar &nbsp;—&nbsp; Thank you cobra525
- Media players
  - Added Apple Podcasts on Mac

## 2.2.7

- Fixed language selection not working for English.
  Fixes [#86](https://github.com/ungive/discord-music-presence/issues/86)
- Improved changelog popup to show all versions since the last feature release

## 2.2.6

- Added **translations to other languages** and a language selection setting!
  - Music Presence will now be displayed in your system language by default.
    You can change the language by navigating to "Settings" (gear icon)
    and then choosing a language under the "Language" menu item
  - Do you want to help with translating?
    Read [here](https://github.com/ungive/discord-music-presence/blob/master/documentation/translations.md) for more information
    or come by and say Hi in the `#translations` channel
    on our [Discord server](https://discord-invite.musicpresence.app)!
  - Music Presence is now available in the following languages:
    - **English**
    - **Afrikaans**
    - **Deutsch** / German
    - **Español** / Spanish
    - **Français** / French
    - **Hrvatski** / Croatian
    - **Indonesia** / Indonesian
    - **Italiano** / Italian
    - **한국어** / Korean
    - **Nederlands** / Dutch
    - **Polski** / Polish
    - **Русский** / Russian
    - **українська** / Ukrainian
    - **正體中文** / Traditional Chinese
- Added an "About" window to the "Help" menu
  - Everyone who has helped with translations is mentioned here
- Bug fixes and improvements
  - Fixed missing cover image in the status
    when the media player reports a cover image
    but claims it has a different image type,
    like Apple Music does on Apple Silicon.
    Fixes [#77](https://github.com/ungive/discord-music-presence/issues/77)
  - Fixed album and artist splitting for Apple Music
    which sometimes split at the wrong position with multibyte characters
    causing the status to contain scrambled song information
  - Improved app shutdown time, mainly so that it reloads faster
    when changing the language of the application
  - When enabling the setting
    to show the artist and album name on the same line,
    the album name setting is now automatically enabled, if it was disabled
  - The player name is now shown by default instead of "Music"
  - Fixed use of "C" locale on Mac instead of the proper system locale
  - Fixed improper selection of the UTF-8 locale variant on Mac
  - Removed some icons in the tray menu on Mac to make it look less cluttered
    since menu icons shift the text to the right
    which can look inconsistent in some cases.
    Links that open a website still always have an "open" icon
- Media players
  - Added Windows 11 identifier for Cider
  - Added Jellyfin Media Player on Windows

## 2.2.5

- Added [more donation options](https://donate.musicpresence.app)
  to the tray menu, including
  [buymeacoffee.com](https://buymeacoffee.com/jonasvandenberg).
  Thank you for supporting my work!
- Added the option for a **paused icon for streaming services**.
  When you pause media you will see a paused icon
  instead of the streaming service logo,
  to more clearly indicate that the media is not playing,
  as this was pretty unclear up until now.
  Playing media from streaming services
  will still always show the player's logo.
- Added the option to show a **frozen progress bar for paused media**.
  Enable this in the settings using the
  "Freeze the progress bar for paused media" option.
  You can now show no progress bar, a frozen one
  or how long the media is paused.
  Note that "frozen" means stuck at 0:00
  since Discord doesn't offer a way to pin it to a specific time
- Added the option to **show the artist and the album on the same line**,
  separated by a dash. This is great if want to show the album name
  without showing three lines of text
- Added support for **animated cover images** for TIDAL
  - Animated covers are enabled by default,
    but you can disable them in the settings, if you want to
  - The video is automatically converted to a GIF using our own online service,
    for which you can find the source code here:
    https://github.com/ungive/video-conversion-service
- Apple Music on Windows:
  Automatically removing the Apple Music user name
  from songs that are played from a personalized "Station",
  The name of the station usually contains the user's name
- The option to use the MusicBrainz API will be removed in a future version
  and is automatically disabled upon launching this version.
  You can still enable it again, but if you rely on it, please let me know by
  [opening an issue](https://github.com/ungive/discord-music-presence/issues)
  or [joining the Discord](https://discord-invite.musicpresence.app),
  otherwise it will disappear soon
- Bug fixes and improvements
  - Fixed missing cover images in your status (appearing as a question mark),
    when you have an unstable internet connection.
    Fixes [#52](https://github.com/ungive/discord-music-presence/issues/52)
  - Fixed crash when disconnecting your internet while listening to music
    and using cover images from media players.
    This possibly also fixes crashes that happen with unstable connections
  - Fixed continuous disconnects and reconnects from the proxy server
    when the album cover image that the media player reports has zero bytes.
    Images with such a size are now treated as if there was no image.
    Also logging and ignoring cover images
    for which conversion to a smaller format
    results in an image with zero bytes.
    Fixes [#59](https://github.com/ungive/discord-music-presence/issues/59)
  - Fixed the possibility of disconnecting from the proxy server continuously
    and spamming the log file, when the Discord RPC would not report
    when it disconnected from Discord
  - Fixed duplicate artists in the Discord status with media players
    that rely on an external API.
    Fixes [#67](https://github.com/ungive/discord-music-presence/issues/67)
  - Fixed rectangle cover images being cropped incorrectly
    Fixes [#69](https://github.com/ungive/discord-music-presence/issues/69)
  - Fixed random crashes on Windows
    (rare for some users, more frequent for others)
    related to how media is detected
  - Fixed segmentation fault (crash) on Mac
    when an app without a bundle identifier
    (i.e. an app that is not located in the Applications directory)
    was playing and reporting media
  - Improved release file naming.
    Files now follow a more consistent and descriptive naming scheme
    which should make it easier to find the right file you are looking for.
    Also added a `legacy` file for Windows
    so that automatic updates do not break for versions prior to 2.2.5
    (it has the same content as the ZIP file for Windows)
  - Starting with this version releases of Music Presence
    are built automatically instead of manually
    using a custom CI pipeline.
    This lays the foundation for a preview build channel in the future,
    where users can get releases of the newest changes much earlier
  - Now using the user's country code for the TIDAL API
    to get more accurate search results, see the `countryCode` parameter in the
    [TIDAL API documentation](https://developer.tidal.com/apiref?spec=search-v2&ref=get-searchresults-v2)
- Media players
  - Added Yandex.Music on Windows
  - Added Windows 11 identifier for YouTube Music on Windows
  - Added Podurama for Windows (via WebCatalog)
  - Added identifier for SoundCloud on Windows (via WebCatalog)
  - Added YouTube on Windows (via WebCatalog)
  - Added Cider on Mac
  - Added mpv on Mac and Windows
  - Added iTunes on Windows

## 2.2.4

This version comes with better support for podcasts,
the option to change certain global settings for specific players only,
additional individual settings for some players,
the option to show paused media for streaming services
and an overall better synergy with Spotify.
Read more below!

*Consider supporting my ongoing efforts to improve Music Presence*
*by becoming a [**Patreon member**](https://patreon.com/musicpresence).*
*Thank&nbsp;you to all my supporters&nbsp;🤍*

- **Better support for podcasts** with Spotify and other players!
  - Spotify and Deezer will now show "Listening to a Podcast" instead of "Music"
    when listening to a podcast
  - For Spotify specifically you have the option
    to *only* show podcasts in your status.
    That means you can use Music Presence
    together with the official Spotify status
    in order to share both your music and the podcasts you listen to!
  - Pocket Casts now always shows "Listening to a Podcast" instead of "Music"
- Added **individual settings per player**.
  This includes both the possibility
  to override certain global settings for one specific player,
  as well as player-specific options that aren't available for other players.
  - This menu is called "Player" and should be pretty intuitive to use.
    You need to first play media
    in order to configure the player that is playing the media.
    You can still configure that player when it's paused
    until another player starts playing media.
    You will also get a visual clue in the "Appearance" menu,
    if any settings are overridden for the currently active player.
    To revert back to using the global setting either
    hold SHIFT while clicking the overridden setting
    or click "Reset all overridden settings"
  - You can override these global settings per player at the moment:
    - *Show the name of the player instead of "Music"*
    - *Show paused media in your status*
    - *Show a playing icon when music is playing* (non-service players only)
    - *Show the logo of a media player* (non-service players only)
    - If you feel like another setting should be overridable per player,
      please [let me know](https://github.com/ungive/discord-music-presence/issues)!
  - There are also individual settings per player, namely the following:
    - Spotify: Option to try and filter out advertisements (enabled by default).
      This might not be reliable or break in the future.
      Check if it's still working when you update Spotify!
      You can always keep an eye on the tray icon when an ad is playing
    - Spotify: Option to always show "Listening to a Podcast" for podcasts.
      This means it will show that
      even when you enabled player names ("Listening to Spotify").
      Listening to music would therefore show "Spotify",
      but podcasts "a Podcast" (disabled by default)
    - Spotify: Option to *only* share podcasts, but not music from Spotify.
      This is useful if you want to use the official Spotify status for music
      and Music Presence to show podcasts (disabled by default)
    - Apple Music: Splitting album and artist, which are reported together,
      separated by a hyphen (enabled by default).
      If you liked the way it looked before you can uncheck this setting
    - Deezer: Option to try and filter out advertisements (enabled by default).
      Sometimes this doesn't work because while an ad is being played
      Deezer reports it as if it were the song you just played,
      which is impossible to detect
- **Paused media is now also shown for streaming services**!
  There won't be any paused icon,
  but you can show a timer for how long media is paused.
  This might be further improved in the future
- Improved cropping of local cover images to remove unnecessary transparency
  - Now cropping covers to the largest center square
    without too many surrounding transparent pixels
  - This has the added benefit that Spotify's album cover images 
    do not appear in your status with the Spotify logo/brand at the bottom,
    which is redundant
    because the Spotify logo is already shown as a small icon.
    Before and after: [https://i.imgur.com/hy9nJOL.png](https://i.imgur.com/hy9nJOL.png)
  - Cover images are also never cropped too much (currently at most 50%)
- Added the option to use the Deezer API to retrieve missing song information
  - The Deezer API is only used for Deezer and can be disabled in the settings
  - This is used to retrieve the missing album name, the song duration
    and the correct cover image for podcasts.
    The local cover image for podcasts is merely a simple icon for some reason
- Bug fixes and improvements
  - Updated automatic update library
    [`ungive/update`](https://github.com/ungive/update)
    to commit
    [`fd38aa6e`](https://github.com/ungive/update/compare/8f12c40...fd38aa6e)
    - Updates do not fail anymore
      when updating any existing start menu shortcut fails.
      This has caused a handful of automatic update failures
      which should now be fixed
    - Properly encoding paths as UTF-8 for ZIP extraction.
      Extracting the ZIP file failed for some users,
      mainly those that likely had non-ASCII characters in their Windows username.
      This has caused a few automatic update failures which should now be fixed
    - Now logging the results of successful SHA256 checksum verifications
      and cryptographic signature verifications
      in addition to logging when these checks fail
    - Added logging of purely informational, non-fatal error messages
    - Improved error messages
  - Cancelling automatic updates for one week, if they keep failing too often.
    Otherwise the download counter on GitHub keeps increasing for failed updates
    which incorrectly reflects how often a new version is downloaded.
    This currently amounts to a maximum of 16 allowed update failures per month
  - Fixed the potential for a crash when starting
    a new version of Music Presence
    if it was never installed to the default installation directory
  - Fixed paused media duration not showing when timestamps are disabled
  - Fixed the potential for a very unlikely deadlock (application freeze)
    under specific conditions
  - Added a workaround for another potential but unlikely deadlock
    when using cover images from media players.
    This is caused by the Qt websocket library freezing
    when attempting to send data using a connection that isn't opened yet.
    See [e8b08c5](https://github.com/ungive/loon/commit/e8b08c5)
  - Fixed a crash when updating the Discord status
    for a media player that is not whitelisted
    (which practically never happens)
  - Showing the app name and currently shared song in the tray tooltip text.
    Fixes [#48](https://github.com/ungive/discord-music-presence/issues/48)
  - Fixed "See what's new when launching a new version"
    incorrectly toggling the checkbox and setting for
    "Notify when a new version is available".
    Fixes [#50](https://github.com/ungive/discord-music-presence/issues/50)
  - Fixed album name not showing when there is no cover image
  - Fixed accidentally increasing the size of TIDAL API query parameters
    and sending a lot of URL-encoded null bytes
  - Fixed the tray icon being stuck at an incorrect state
    in some cases when no media player was detected
  - Using the MusicBrainz API to retrieve missing song durations as well now,
    so the status shows a progress bar whenever that information is available
- Media players
  - Added Harmonoid on Windows
  - Added Pocket Casts (Podcasts) on Windows
  - Added Windows 11 identifier for Deezer

## 2.2.3

This version comes with the option to show paused media in your Discord status
for **offline** media players and a few bug fixes and small improvements.

- Offline media players now have the option to show paused media in your status.
  Note that this does **not** work with streaming services at this time
  (read below for more information)
  - This is disabled by default and must be enabled in the appearance settings
  - When you enable paused media for your status
    the playback progress bar/timer disappears,
    since the media is not playing anymore.
    The rest of the song information remains visible
  - Paused media shows a small paused icon (two vertical bars)
    by default when you enable it,
    but you can uncheck that option again, if you don't want it
  - Playing media can have a small playing icon (a triangle)
    which you can explicitly enable in the settings.
    This will replace the player logo for playing media
  - You can also show for how long your media is paused,
    if you want to. This will count the time from the point the media is paused.
    Note that this timer might be reset by scrubbing the song!
  - This is not availabe for streaming services
    and I'm not planning to add it at this time,
    as I always want to show the service brand/logo whenever I can
    and showing paused media would not be very meaningful
    without at least showing a paused icon.
    If you really want this for streaming services too though,
    please let me know by opening an issue
    [here](https://github.com/ungive/discord-music-presence/issues/new/choose)
    or by letting me know on our
    [Discord server](https://discord-invite.musicpresence.app)
- Bug fixes and small improvements
  - Fixed an issue with the Discord status not updating
    when the artist name, song title or album name
    is a single unicode character.
    This was due to improper calculation of the text length
    with multibytes characters
    and Discord requiring the text to be 2 characters or longer
  - Fixed Music Presence not setting the status any longer
    until a program restart when a Discord RPC error occurs.
    This was due to assuming Discord RPC disconnects on every error
  - Moved the option to hide the player logo
    for non-service (i.e. offline) media players
    into "Settings for offline music players"
    and changed the name to "Show the logo of the media player"
  - The help menu entry "My media player is not detected" now opens
    the [troubleshooting](https://troubleshooting.musicpresence.app) page
    to serve as first aid for users of media players
    that need additional steps to work.
    You can still submit detected media players
    by clicking on "Submit detected media players" in the help menu
  - Explicitly setting the program locale to the system locale
    and attempting to use a UTF-8 variant of that locale on program startup.
    This is necessary for proper text length calculation with multibyte strings

## 2.2.2

- **Redesigned the Music Presence tray icon and logo.**  
  The tray icon is now more defined and has better contrast.
  Sharing music in your status is now symbolized by a triangle
  in the bottom right corner of the tray icon,
  with the app logo remaining to be recognizable and easily identifiable.
  - The icon color automatically adapts to the system theme
    (changes to either black or white)
  - You can read more about this 
    [here](https://github.com/ungive/discord-music-presence/issues/36)
- If you previously installed version 2.2.1
  and you are now seeing the same changelog appear again,
  that is because 2.2.1 contained a bug that would crash the app
  which is fixed in this version.
  Read more [here](https://github.com/ungive/discord-music-presence/issues/39)
- Added the option to hide the player logo for media players
  that are not streaming services.
  You can hide it for e.g. foobar2000 or MusicBee,
  but not players like TIDAL, Spotify or Apple Music at the moment
- Improvements and bug fixes for cover images from media players
  ("use cover images from media players")
  - The cover image from the media player is now also used
    when Music Presence reconnects to the proxy server after a disconnect
    or when it takes longer to connect than the initial timeout.
    This should help with unstable or slow internet connections
  - Fixed Discord account switching or Discord restarts
    not causing the app to disconnect from the proxy server
    and instead entering an idle disconnect/reconnect loop
    and wrongfully reusing proxy links that aren't valid anymore
  - When the proxy client disconnects the status is updated
    to use a different cover image (if available)
    so that it does not show nothing
  - When there is no correct cover image URL from an API or the proxy,
    the status falls back to a guessed cover image (if available),
    so that there is at least something to show
  - Increased the idle timeout to 60 seconds (from 30 seconds)
    to accomodate for bad internet connections
    and give enough time to reconnect to the proxy server, if needed
  - Increased the interval at which the app
    attempts to reconnect to the proxy server,
    in case the client disconnects or fails to connect
- When starting Music Presence for the first time
  the application now shows a small popup instead of a notification
  to inform you that it sits in the tray menu.
  First-time users should now have an easier time finding the app.
- Left-clicking on the tray icon now opens the tray menu as well.
  Previously the tray menu could only be opened by right-clicking it (Windows)
- Fixed system theme changes not being reflected properly in the app
  (not detected reliably in version 2.1.3 and prior,
  temporarily disabled in version 2.2.0).
  Now all colours and icons in the tray menu are properly updated,
  when you change your system theme
- When installing this update from within the app,
  either via automatic updates or by manually clicking install,
  the start menu shortcut on Windows should be updated automatically
  to reflect the app icon change
- The application logs now show if the media has a cover image available,
  whether it is used in the status or if an API's cover image is used
  - If the media player has a cover image, the log shows `cover:image`
  - If the cover image from the media player is shown in the status
    using the proxy server, the log shows `cover:image/proxy`
  - Otherwise the domain name of the image URL is shown,
    e.g. `resources.tidal.com` for TIDAL images
- Changed the following default settings:
  - MusicBrainz is now disabled by default for new users.
    The reason for this is that since the last update
    it does not add much value to the status anymore
    and just increases the delay until the Discord status is visible.
    It also only gets useful information sometimes, not all the time.
    Since Music Presence is slowly growing in popularity,
    I want to make sure the MusicBrainz API is not strained unnecessarily
    for information that is not needed in most cases anway.
    If you want to use it, you can always enable it manually
  - Using the "Listening to" activity type by default now
    and removed the "(BETA)" status
  - The artist ("by") and album prefix ("on") is not enabled by default anymore
  - Title and artist are now shown on separate lines by default,
    assuming most users will prefer to have it this way
- Added support for the following media players:
  - SoundCloud on Windows
  - Next-Player (DryForest) on Windows
  - Winamp and WACUP on Windows
  - Nora on Windows
  - Dopamine on Windows
  - MediaMonkey on Windows
  - VLC Media Player on Windows

## 2.2.1

This version is identical to version 2.2.2,
but it contains a bug which crashes Music Presence under certain conditions.
See [here](https://github.com/ungive/discord-music-presence/issues/39)
for more information.
If you see this message in the in-app pop-up,
consider updating to version 2.2.2.

## 2.2.0

This version introduces the option
to show the cover image from your media player in your status,
update installation directly within the app,
including automatic cryptographic verification
and automatic installation whenever a new version is available,
a revamped tray menu which is better organized and more user-friendly,
controls over which external services are used to get additional song metadata
and more.
Read below for details.

### Cover images from media players

Added the option to use the album cover image directly from the media player.
You will now always have a cover image in your status,
if your media player supplies one.

- Media players like foobar2000 and MusicBee,
  which play local files, like MP3 and FLAC,
  will show the cover image that is embedded in the music file
  or detected otherwise by your media player.
- How does this work? A small version of the cover image
  (100x100, less than 50KB) is temporarily uploaded to our own service
  and stored only for the duration that the Discord status is visible.
  This has minimal impact on your internet bandwidth.
  For more information read the
  [documentation](https://github.com/ungive/discord-music-presence/blob/master/documentation/cover-images-proxy.md)
  and the [privacy notice](https://github.com/ungive/discord-music-presence/blob/master/PRIVACY.md).
- The code that powers this feature is open-source! See
  [https://github.com/ungive/loon](https://github.com/ungive/loon).
- Why? Some media players do not report the name of the album the song is from.
  Because of this it is impossible to tell
  which album cover image is the correct one
  and sometimes the Discord status would show the wrong image
  (or no image at all).
  With this update the status will always show the correct cover image.
  Additionally Music Presence does not rely
  on an external service like the TIDAL API anymore
  to have a cover image in the status.
- If this feature is disabled or an error is encountered,
  then Music Presence falls back to the old behaviour
  and works exactly like previous versions by using
  an appropriate API service to get a cover image
  (given that these are enabled in the settings).
- Music Presence only contacts our service when its enabled in the settings,
  when the Discord status is enabled and music is actively playing
  and being shared in your Discord status.
  When you stop listening,
  Music Presence disconnects after a short idle timeout.
- The application logs show exactly when Music Presence connects to the proxy,
  when it disconnects and when a cover image is uploaded.

### Automatic updates

The application now installs updates automatically.
A number of checks are made before an update is actually installed,
including but not limited to
cryptographically strong authentication of the source.

- For information about the security of the updater read the
  [documentation](https://github.com/ungive/discord-music-presence/blob/master/documentation/automatic-updates.md).
- This feature is enabled by default, but can be disabled in the settings.
- Updates are downloaded from the
  [GitHub release page](https://github.com/ungive/discord-music-presence/releases),
  just like you would to manually update.
- The following checks are made before any downloaded update is installed:
  - The [integrity](https://en.wikipedia.org/wiki/Data_integrity)
    of the downloaded update's content is verified with a SHA256 checksum.
  - The [authenticity](https://en.wikipedia.org/wiki/Message_authentication)
    of the downloaded update's content is verified
    with an Ed25519 cryptographic signature.
  - The update is only installed when the version is newer
    than the currently running version.
    This check is also authenticated with the same cryptographic signature.
- The source code of the updater component is open-source (too)! See
  [https://github.com/ungive/libupdate](https://github.com/ungive/libupdate).
- The update installation does not require elevated administator privileges.
- Why? There are a lot of features
  [planned](https://github.com/ungive/discord-music-presence/blob/master/documentation/roadmap.md),
  which is why automatic updates were introduced.
  Automatic updates allow me to make more frequent and smaller releases
  which can be adopted much more quickly than before.
  This feature also saves the manual download step that was necessary before
  and verifies the integrity and authenticity of the downloaded update,
  so you do not have to do it manually.
- Downloaded updates are only applied and executed on program startup.
  Whenever an update is installed,
  you are required to manually restart the application
  or wait until you run Music Presence the next time.
- If you disable automatic updates,
  any downloaded updates will be deleted immediately.
  So in case an update was installed automatically,
  but you don't want it to be executed,
  you can simply disable the feature
  and remain using the currently installed version.
- Because of the introduction of this update,
  each release now also has a `sha256sum.txt` and `sha256sum.txt.sig` file,
  which contain the SHA256 checksum and the Ed25519 signature respectively.
  If you want to, you can use these files to verify your download yourself,
  by following the steps
  [here](https://github.com/ungive/discord-music-presence/blob/master/documentation/automatic-updates.md#verifying-releases).
- This feature is currently only available to Windows users,
  but Mac users will get automatic updates in the future too.

### Changelog popup

- When automatic updates are enabled and a new version is launched,
  you will see a popup with the latest changes,
  so you won't miss out on what was added in the latest update.
- You can also open the changelog popup from the settings window,
  if you ever think you missed something.
- When a new version is available and automatic updates are disabled,
  the application shows a popup window with the changelog of the newest version
  and a button to install the update.
  This can be disabled in the settings.
- The application now shows a popup with the latest changelog
  whenever you start a new version.
  This can be disabled in the settings,
  but I recommend you leave it on,
  so you don't miss out on what was added in the latest update.
  This popup is not shown if you launch Music Presence
  for the very first time.

### Tray menu improvements

- When clicking a checkbox, the tray menu is not closed anymore.
  That way it should be easier to change multiple settings in one go
  instead of having to reopen the menu every time after changing a setting.
- Separated settings into two new submenus "Appearance" and "Settings".
  "Appearance" contains all settings
  in regard to what your Discord presence looks like.
  "Settings" contains all other settings.
- Added controls for which external services are enabled and used.
  You can now enable or disable the use of the TIDAL API and MusicBrainz API.
  These services are used to get cover images,
  additional artists and other song metadata that might be missing.
  If other services are added in the future,
  controls for them will appear here.
  If an API for a specific streaming service is enabled,
  it will generally only be used
  when its respective media player is playing music.
- Appearance settings for "Playing" and "Listening to" are retained
  when switching between them. You can now switch to one
  without losing your settings for the other.
  Before "Playing" and "Listening to" were reset to the default settings,
  whenever you switched between them.
  This has been fixed.

### Other improvements

- Media without an artist is not skipped anymore.
  You can now share songs from e.g. MP3 files that aren't properly tagged.
  Previously media without an artist was skipped by Music Presence.
- MusicBrainz API results now add additional artists, if available,
  and make a best-effort guess at the album name, if it is missing.
- Showing the album name on the third line in the Discord status,
  when using the "Playing" type,
  the title and artist are shown on a single line
  and showing the album name is enabled in the settings.
- The autostart path is updated when the application starts.
  Previously, if you launched Music Presence
  from a different install location,
  autostart would appear disabled for that installation
  until enabled manually.
  This fixes that.
- Moved the update information banner to the bottom of the tray menu,
  so it's not in the way, but still clearly visible.
- Now saving a backup of the settings file if it contains syntax errors,
  such that editing it does not cause it to be completely reset,
  in case any syntax errors are introduced by the user.
- Removed the setting to enable or disable Discord invite notifications,
  as that notification is only shown once per installation anyway.
- Long title and/or artist names are shortened in the tray menu,
  so that the menu does not get overly wide.
  Hovering over the song information shows the entire title and artist.
- The Windows installer does not require elevated privileges anymore,
  unless you have a version prior to Music Presence version 2.2.0 installed,
  in which case the "uninstaller.exe" will require elevated privileges
  in order to uninstall it from the program files directory.
- Renamed the setting "Show the song title and artist on separate lines"
  to "Show the song title and artist on a single line".

### Bug fixes

- Fixed Discord RPC and TIDAL API errors
  when song or artist names are too long.
- Fixed an issue with UTF-16 characters in filesystem paths,
  where configuration and log files would not be saved correctly or at all.
  Fixes [#34](https://github.com/ungive/discord-music-presence/issues/34).

### Technical changes

- The `--launch` parameter of `launcher.exe` on Windows
  now behaves the same way as the `--launch-if-closed` parameter,
  only launching the application if it is not running already.
- Added a `--local-launch` parameter to `launcher.exe` on Windows,
  which applies any updates that have been downloaded
  to `%LOCALAPPDATA%\Music Presence` and starts the latest version.
  To clarify, `--launch` only launches the executable that is
  in the same directory as the launcher, while `--local-launch`
  launches any installation in the local app data directory.

## 2.1.3

- Added the option to use the "Listening" activity type instead of "Playing".
  This option is **disabled by default** and must be enabled explicitly.
  The listening activity type does not show any playback duration though,
  due to Discord seemingly ignoring the timestamp fields at this time.
  The text on the large image is also put on the last line,
  so when using the "on" prefix the text that pops up
  when hovering over the album image will contain "on" as well.
  Closes [#29](https://github.com/ungive/discord-music-presence/issues/29).
- Showing all artists for songs from TIDAL, not just the main artist.
- Added the option to enable/disable the "by" prefix for the artist name.
- Added the option to enable/disable an "on" prefix for the album name.
- Added the option to enable/disable the album name.
- Added the option to enable/disable the playback duration.
- Improvements and bug fixes
  - Logging the version of Music Presence on program startup.
  - Renamed the setting `Show the name of the player after "Playing"` to
    `Show the name of the player instead of "Music"`.

## 2.1.2

- Added the option to show the name of the media player you are using after "Playing",
  so e.g. "Playing TIDAL" or "Playing Amazon Music" as an alternative to "Playing Music".
  Visit the settings to enable this feature!
- Added the option to start Music Presence at login on Windows.
  When you're updating or installing Music Presence for the first time,
  the application will be registered to start at login automatically,
  you do not have to enable this yourself
  - You can disable autostart in the settings menu of the application
    or by opening the task manager and disabling the entry for Music Presence
    under the "Autostart" tab
  - Autostart on Mac will be added in a future update
- Added a launcher executable `launcher.exe` on Windows which aids with the following:
  - Starting Music Presence multiple times will make sure it's only running once
    (if started with the Start Menu shortcut or directly with the launcher executable)
  - The uninstaller makes use of the launcher
    to close all running instances of Music Presence
    before proceeding to uninstall the old version
    and then installing the new version
    (solves [#24](https://github.com/ungive/discord-music-presence/issues/24))
  - The launcher executable takes the following command line arguments:
    - `--launch-if-closed`: Launches Music Presence if it's not running
    - `--launch`: Simply launches Music Presence, without any checks
    - `--close-all`: Closes all instances of Music Presence.
      The launcher exits once all instances of Music Presence have terminated.
    - No arguments: Behaves the same as with `--launch-if-closed` only.
    - You can start the launcher with multiple arguments
      and each of them will be evaluated in the order they were used.
      For instance, to restart Music Presence you can use
      `launcher.exe --close-all --launch`
- Media players
  - Added Windows Media Player on Windows (disabled by default)
    - The reason why it is disabled by default is
      that users might not expect media from the Windows Media Player
      to show up in their status, if they mainly use it to watch video files
  - Added more application identifiers for Apple Music on Windows
- Improvements and bug fixes
  - Added "by" prefix to artist name when title and artist are shown on separate lines,
    so that it's clear which one resembles the artist
  - Using the album artist on Windows, if it is available and the media player
    does not report any artist. Mitigates an issue with Apple Music on Windows
    (see [#20](https://github.com/ungive/discord-music-presence/issues/20))
  - Added product, copyright and version information to the main Windows executable
  - Added `--version` command line flag to print the current version
    - Also closing the application if it's called with any other command line arguments
  - In light of the new autolaunch feature on Windows
    and the possibilty that many users have added Music Presence to `shell:startup`,
    the main executable will exit if it detects that it's already running.
    Otherwise the application might be launched twice with the new update
  - Changed the Windows app icon back to the same one as the tray icon
  - Disabled requests to music APIs while Discord wasn't even connected
  - Fixed presence updates sometimes being wrongfully cancelled

## 2.1.1

- Features
  - Added option to show title and artist on separate lines
- Improvements and bug fixes
  - Fixed a problem with multiple instances of the same media player,
    where songs from those two instances would continuously conflict
    and cause the media observer to detect "changes" even though there are none
  - Fixed never clearing presence when it's queued for clearing too frequently
    (the presence is always cleared after a short delay),
    which happened a lot with the previous bug
  - Only clearing the presence once and not again, if it's already cleared
  - Clearing the presence when a Discord RPC error occurs
  - Fixed a bug with text in the presence that is only one character long,
    which would cause a Discord error and break the presence
- Other
  - Changed my username on GitHub to "ungive" which is reflected in the application

## 2.1.0

- Added release for Mac OS (required version is 11.0 or newer)
- Added some necessary limits and delays to presence updates:
  - An enforced hard limit of 5 presence updates per 20 seconds (as required by Discord):
    https://discord.com/developers/docs/topics/gateway-events#activity-object-example-activity-with-rich-presence
  - A configurable limit of 2 updates per 5000 milliseconds
    (see [#14](https://github.com/ungive/discord-music-presence/issues/14)).
    For information on how to customize this limit see
    [here](https://github.com/ungive/discord-music-presence/issues/14#issuecomment-2117614770).
    If you play around with it, please let me know in the linked issue
    which values work best for you. Thank you!
  - Any update that falls outside of the allowed range
    is delayed until a point in time where this limit would not be violated.
    If many updates are delayed in a row, only the latest one
    will be shown in the Discord presence.
- Other improvements and bug fixes:
  - Added a banner and button to the tray menu
    to inform the user when a new version is available
  - Removed repeated Presence updates in cases where the media didn't change at all
  - Fixed a bug where songs that were being played on repeat
    did not reset their playback position back to 0:00
  - Settings are not saved when the application is closed anymore,
    so that the user can edit the settings file while Music Presence is opened
    and restart the application without the changes being deleted

## 2.0.1

- Media player support:
  - Added more application identifiers for TIDAL on Windows
  - Added MusicBee, Deezer and Apple Music on Windows
- Improvements and bug fixes:
  - Fixed out of sync playback positions or the remaining time showing "0:00".
  - Fixed a bug where sometimes media wouldn't show in the status
    for some media players
    ([#7](https://github.com/ungive/discord-music-presence/issues/7))
  - Improved detection of when the Discord presence should be updated,
    so it's updated only as frequently as needed.
  - Improved caching of music API requests to reduce the number of requests that are made
  - Improved Music API error handling and logging
  - Improved handling of erroneous playback position data from some media players
  - Fixed an issue where media with a duration of 0 seconds would be stuck at "0:00 left"
  - Reduced the number of similar or less meaningful messages in the logs
  - Fixed crash when there is a new version on GitHub
- Added a Windows ZIP archive release, for those who want it

## 2.0.0

- Complete rewrite of the software, featuring substantial changes, including:
  - Media playback is detected for all media players, not just TIDAL,
    which allows the user to use the software with a broader range of players
    and which makes the software more universal.
  - Uses actual system APIs instead of reading and parsing a window title,
    which makes the software a lot more reliable and future-proof.
  - Fine-grained control over which media is shared with Discord,
    by providing explicit controls on a per application basis.
  - New task menu layout with improved controls.
  - Shows an icon in the Discord status
    to indicate which application or streaming service is playing the media.
  - Whenever support for a new media player is added,
    the user does not need to install a new version.
    All necessary information about new media players
    is updated whenever the software is started.
  - For media players other than TIDAL the MusicBrainz API is used.
  - The Discord status now show the exact playback position in real time.
  - The Discord status for TIDAL contains a button
    that allows others to open the song in a browser
    for various popular streaming services.
- While all media on the system is detected,
  only a set of whitelisted players is shared with Discord for the moment.
  The rationale behind this is outlined in [this issue](
    https://github.com/ungive/discord-music-presence/issues/4).
  Users can easily suggest the addition of a new player by:
  - Opening an appropriate issue [here](
      https://github.com/ungive/discord-music-presence/issues/new/choose)
  - Clicking on "My media player is not detected" in the tray menu.
- Now includes a detailed privacy policy that outlines:
  - Which data is collected by the software.
  - Which online services the data is sent to.
  - How the user can control their data.
  - To read the entire privacy policy, see
    [PRIVACY.md](https://github.com/ungive/discord-music-presence/blob/master/PRIVACY.md).
- Released under the name "Music Presence", without using the Discord brand name.
- Licensed under different terms,
  since the software has been rewritten from the ground up.
  See [LICENSE.md](https://github.com/ungive/discord-music-presence/blob/master/LICENSE.md) for details.
- Currently only works on Windows, but support for Mac and Linux is underway.
- Future plans are outlined in [the roadmap](https://github.com/ungive/discord-music-presence/blob/master/documentation/roadmap.md).
- If you would like to fund the project, see
  [FUNDING.md](https://github.com/ungive/discord-music-presence/blob/master/FUNDING.md).

## 1.4.1

- Showing "Playing Music" in the status by default now,
  instead of "Playing TIDAL".
- Fixed version numbers,
  which caused permanent "new version available notifications",
  even though there is no new version available.
- When a new version is available, show its version number in the notification.
- Updated the Discord Game SDK to version 3.2.1 (from version 2).

## 1.4.0

- Allow the use of a custom Discord application ID.
- Only show the Discord status while a song is playing and at no other time.
- Changes to the appearance of the Discord status.
- These changes were initially part of a pull request:  
  [purpl3F0x/TIDAL-Discord-Rich-Presence-UNOFFICIAL#100](
    https://github.com/purpl3F0x/TIDAL-Discord-Rich-Presence-UNOFFICIAL/pull/100)
