# red-oxide logo

The rusted steel home plate mark, with the RED-OXIDE wordmark.

| File | Use |
| --- | --- |
| `svg/red-oxide-logo.svg` | Main logo on light backgrounds |
| `svg/red-oxide-logo-dark.svg` | Main logo on dark backgrounds |
| `svg/red-oxide-mark.svg` | The mark alone (avatars, social, square spots) |
| `png/` | Raster copies of the above (logo at 200/400/800 px tall; mark at 64/512/1024) |
| `favicon/` | Everything for a website root |

Colors: oxide `#9A3B26`, dark oxide `#5A2216`, cream `#F3F2EF`, ink `#17171A`.

## Website favicon

Copy everything in `favicon/` to the site's web root, then add to `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
```

`favicon.ico` holds 16, 32 and 48 px. The 16 px size leaves out the rust
texture and rivets so it stays legible.

## License

The logo, mark and favicons are licensed under
[Creative Commons Attribution-ShareAlike 4.0](LICENSES/CC-BY-SA-4.0.txt).
The lettering is Space Grotesk Bold converted to outlines; the font is under
the [SIL Open Font License 1.1](LICENSES/OFL-1.1.txt). No font files are
included.

The red-oxide name and logo identify red-oxide. The licenses above cover
copyright, not trademarks: you're welcome to use the logo to refer to
red-oxide, but forks and derived projects must use their own name and logo.
