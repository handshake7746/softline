<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="screenshots/logo-light.svg">
  <img src="screenshots/logo-dark.svg" width="88" height="88" alt="The Softline logo: a film card with its progress bar">
</picture>

# Softline

**A quiet, minimal dark theme for Jellyfin.**<br>
Soft charcoal grays, hairline borders, light primary buttons and one accent color you choose.

![Version 4.13, stable](https://img.shields.io/badge/version-4.13%20stable-ececec?style=flat-square&labelColor=212121)
![Jellyfin Web 12.4](https://img.shields.io/badge/Jellyfin%20Web-12.4-ececec?style=flat-square&labelColor=212121)
![CSS only](https://img.shields.io/badge/CSS%20only-no%20plugins-ececec?style=flat-square&labelColor=212121)

<img src="screenshots/demo.webp" width="100%" alt="Softline in motion: Home, a film page, the movie library and its sort menu, search, a season, and an album playing into Now Playing">

</div>

> [!WARNING]
> **Use at your own risk.** Softline is a personal, vibe-coded theme, written with an AI assistant for my own Jellyfin server. It comes with no quality guarantee, no support, and no promise that it will be maintained or kept working with future Jellyfin versions. Issues and pull requests may go unanswered. If you use it, pin a version and expect to fix things yourself.

The interface stays in quiet grays, so your posters and artwork bring the color. The accent color marks progress, sliders, checked boxes and where you are.

[Install](#install) · [Colors](#colors) · [Options](#options) · [Your own changes](#make-your-own-changes) · [Changelog](CHANGELOG.md)

<br>

<img src="screenshots/home.webp" width="100%" alt="Home: My Media, Continue Watching, Next Up and recently added films">

**Home** is just your library. Progress is a slim bar inside the card, and Play appears when you point at one.

<br>

<img src="screenshots/film.webp" width="100%" alt="The page of the film My Heart in Slow Motion, its artwork fading into the page">

**Film and show pages** let the artwork lead and tint the page around it.

<br>

<table>
<tr>
<td width="50%"><img src="screenshots/library.webp" alt="The movie library with the sort menu open"></td>
<td width="50%"><img src="screenshots/season.webp" alt="A season of Les Vampires with its episodes as large stills"></td>
</tr>
<tr>
<td><b>Libraries</b> with a tidy toolbar and compact menus.</td>
<td><b>Seasons</b> as large stills, with Play on hover.</td>
</tr>
<tr>
<td><img src="screenshots/album.webp" alt="An album page with its cover color across the top and the mini player below"></td>
<td><img src="screenshots/now-playing.webp" alt="Now Playing with the queue beside the cover"></td>
</tr>
<tr>
<td><b>Albums</b> carry the colors of their cover.</td>
<td><b>Now Playing</b> keeps the queue next to it.</td>
</tr>
<tr>
<td><img src="screenshots/search.webp" alt="Search results grouped in a floating panel"></td>
<td><img src="screenshots/signin.webp" alt="The sign-in screen asking who is watching"></td>
</tr>
<tr>
<td><b>Search</b> in one floating panel.</td>
<td><b>Sign-in</b> with large profile tiles.</td>
</tr>
</table>

## Install

1. In Jellyfin, open **Dashboard › General** and find the **Custom CSS** box. This changes the look for everyone. For just you, use **Settings › Display › Custom CSS** instead.
2. Remove any other theme from the box, then paste this line:

   ```css
   @import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/softline.css");
   ```

3. Save, and reload the page with Ctrl+Shift+R (Cmd+Shift+R on a Mac).

That's it. New versions of Softline arrive by themselves, though it can take a few days. To remove it, delete the line.

<details>
<summary><b>Prefer to decide about updates yourself? Paste the whole theme</b></summary>
<br>

Open [softline.css](softline.css), copy everything with the **Copy raw file** button at the top right, and paste it into the same box instead of the line above. Nothing changes until you paste a newer version.

Colors and options work the same way: open the file in [accents](accents) or [options](options), and paste its text below the theme.

</details>

**Works with** Jellyfin Web 12.4 and its **Modern** layout, in Chrome, Edge, Brave and Firefox (151 or newer). Safari is untested. The admin Dashboard keeps Jellyfin's look, because Jellyfin never loads custom CSS there. There is preliminary support for the [Media Bar](https://github.com/IAmParadox27/jellyfin-plugin-media-bar) plugin.

**Fonts** come from Google Fonts, so each visitor's browser connects to Google, and to jsDelivr if you use the lines above. To avoid both, paste the whole theme and delete the two `fonts.googleapis.com` lines near the top. Softline then uses your device's own font and Jellyfin's icons.

## Colors

Softline is blue unless you choose another color. To change it, add **one** color line below the Softline line. For Mist, the whole box looks like this:

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/softline.css");
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/mist.css");
```

For any other color, replace `mist` with its name from the pictures below, in small letters. To go back to blue, delete the color line.

### Soft colors

These color the main buttons, such as Play and Save, as well as progress bars and check marks.

<img src="screenshots/soft-colors.webp" width="100%" alt="A film's Resume button and progress bar in each of the seven soft colors, next to the default">

`mist` · `lavender` · `blush` · `clay` · `sage` · `seafoam` · `terracotta`

### Accent colors

These only color small highlights, such as progress bars and check marks. The main buttons stay light.

<img src="screenshots/accents.png" width="100%" alt="Every accent on the played badge, card progress, seek bar, repeat icon and a checked box">

`violet` · `rose` · `orange` · `amber` · `green` · `mono`

<details>
<summary><b>Ready-made lines for every color</b></summary>
<br>

Copy one and paste it below the Softline line.

**Mist**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/mist.css");
```

**Lavender**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/lavender.css");
```

**Blush**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/blush.css");
```

**Clay**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/clay.css");
```

**Sage**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/sage.css");
```

**Seafoam**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/seafoam.css");
```

**Terracotta**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/terracotta.css");
```

**Violet**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/violet.css");
```

**Rose**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/rose.css");
```

**Orange**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/orange.css");
```

**Amber**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/amber.css");
```

**Green**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/green.css");
```

**Mono**

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/mono.css");
```

</details>

## Options

Three extras, all off at first. To turn one on, copy its line and paste it below the Softline line. To turn it off, delete the line. You can use them together, and with any color.

### My Media as pictures

Shows your libraries on Home as large pictures instead of the compact row. Computers only.

<img src="screenshots/option-my-media.webp" width="100%" alt="My Media as large picture tiles">

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/options/my-media-pictures.css");
```

### Rounded buttons

Rounds everything you press: buttons, tags, the top menu, search and the music bar.

<img src="screenshots/option-rounded.webp" width="100%" alt="A film page with rounded buttons, tags, top menu and search box">

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/options/rounded.css");
```

### Flat logo

Draws the Jellyfin logo at the top left flat, in your color.

<img src="screenshots/option-logo.webp" width="100%" alt="The whole top bar, with the Jellyfin logo drawn flat in the accent color">

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/options/logo-accent.css");
```

### Everything together

Softline with the Sage color and all three options:

```css
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/softline.css");
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/accents/sage.css");
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/options/my-media-pictures.css");
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/options/rounded.css");
@import url("https://cdn.jsdelivr.net/gh/handshake7746/softline@main/options/logo-accent.css");
```

## Make your own changes

You can also set your own color, corners and sizes. Put these **below** all the `@import` lines, because browsers skip an `@import` that comes later. Keep only the lines you want to change:

```css
:root {
  --sl-accent: #14b8a6;    /* your own highlight color */
  --sl-on-accent: #0a0a0a; /* the check mark on top of it */
  --sl-radius: 8px;        /* card corners, normally 12px */
  --sl-bg: #000000;        /* page background, black for OLED screens */
}
```

Every color, corner, shadow and text size you can change is listed at the top of [softline.css](softline.css).

## On a phone

<img src="screenshots/phone.webp" width="100%" alt="Three phone screens: Home, the film A Trip to the Moon, and Now Playing">

The same look, in one column.

## License and credits

Softline is released under the [MIT license](LICENSE).

It is a personal project and not affiliated with Jellyfin. The Jellyfin logo belongs to the [Jellyfin project](https://github.com/jellyfin/jellyfin-ux) and is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), and so is the flat version in the logo option.

The pictures show a test library of old films, books and music, with empty files behind the titles. The artwork is in the public domain: posters, film stills and book covers from [Wikimedia Commons](https://commons.wikimedia.org), and paintings from [The Met's Open Access collection](https://www.metmuseum.org/about-the-met/policies-and-documents/open-access). [ARTWORK.md](ARTWORK.md) lists every picture with its artist and source.
