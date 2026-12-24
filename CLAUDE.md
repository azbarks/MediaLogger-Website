# Media Logger Website — Claude Context

Static marketing / support site for the Media Logger iOS app (source: `../MediaLogger-iPhone`).
To be published as GitHub repo **MediaLogger-Website** with GitHub Pages →
https://azbarks.github.io/MediaLogger-Website — the app's About tab links to the home page and
`help.html`, so keep that repo name and `help.html` filename.
Same structure as the BookIt site (`../../BookIt/BookIt-Website`) — plain HTML + one shared `style.css`,
no build step, no JavaScript.

## Pages
- `index.html` — hero (phone mockup of the Watching tab), trust bar, feature grid, "can't see
  streaming history" note, how-it-works, iCloud band. Download button says "Coming soon" —
  swap in the App Store link once the app is live.
- `help.html` — full guide, sidebar of sections; keep in sync with the app's behavior
- `privacy.html` — App Store privacy-policy URL
- `support.html` — App Store support URL (email azbarks@gmail.com)
- `style.css` — tokens + nav/footer/buttons. Colors from the app icon: deep navy `#021147`
  (nav, icon background), app accent navy `#1B2F80` (light) / mint `#02C996` (dark), mint
  `#00A37A` for check-mark green, cream `#FBF8F0` ground. Bitter + Source Sans 3. Light + dark.
  Token names (`--ember`, `--flame`) kept from the GrillIt/BookIt stylesheet.
- `images/` — `icon.png` (256), `favicon.png` (64), `apple-touch-icon.png` (180), resized from
  `../MediaLogger-iPhone/MediaLogger/Assets.xcassets/AppIcon.appiconset/AppIcon.png`

## Keep accurate
- **iPhone only.** Don't mention iPad except the FAQ's "no iPad version".
- **Privacy page must match the app's network calls:** TVMaze (TV search + episode lists),
  iTunes Search API / Apple Podcasts directory (podcast search), each podcast's own RSS feed,
  Wikipedia REST search + page summary (movies, posters), Wikidata wbgetentities (movie series order), plus artwork images from those hosts. Automatic refresh of
  in-progress items every 12h on launch. No permissions at all. If the app adds a network call
  or permission, update `privacy.html` — and the App Store privacy labels.
- Help describes: four statuses (Want to Watch / Watching / Finished / Stopped; podcasts say
  Listen), Watching tab quick-check, Library kind filter + search fields + ••• menu, Up to Here,
  season ••• menu, Watched Today / Date Unknown, Up next rules (after last watched, specials
  excluded, "Caught up · airs"), refresh paths, Where I watch pick list (Add a Source / swipe delete / Restore Deleted Defaults), movies (I Watched It, viewings), podcasts (newest
  first, dropped episodes kept), manual add (Add a Season / Add an Episode, feed URL), archive,
  backup filename `yyyy-MM-dd_HHmm_MediaLogger_Backup.json`, merge-only import.
