# Changelog

Softline was built and used privately before this repo was opened, so the list starts with the first public version.

### 4.13

The first public version.

- A dark theme for the whole of Jellyfin Web 12.4 in its Modern layout: Home, libraries, film and show pages, music, books, playlists, Live TV, search, the video player, sign-in, menus and your own settings pages.
- Seven accent colors, and seven soft colors that also color the main buttons.
- Three options: My Media as pictures, a flat logo in your color, and rounded buttons.
- Preliminary support for the Media Bar plugin.

## Known limitations

- **Admin dashboard:** Jellyfin never loads custom CSS there, so it keeps the stock look.
- **Browsers:** desktop Chromium and Firefox are tested. Firefox needs version 151 or newer, and Chrome, Edge and Brave 111 or newer; in older ones, film and album pages lose part of their layout. In Firefox the top bar over backdrops is a plain dark bar instead of the clear one. Safari is untested.
- **Tablets** get a light check; **phones** are a best effort.
- **Right-to-left languages** such as Arabic and Hebrew overlap in places.
- **Classic layout and TV clients** aren't tested.
- **Live TV playback** is the regular video player, but watching a channel isn't tested: the test channels don't play in a headless browser.
- **Escape doesn't close ⋮ menus.** Stock Jellyfin does the same; it isn't the theme.
- **Backdrops** are a per-browser Jellyfin setting (Settings › Display › Backdrops). Turn it on to see artwork behind the pages.
