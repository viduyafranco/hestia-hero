# hestia-hero

Decides what the banner on Hestia's Home screen shows. Titles only show up for people who have them in their own library.

This repository is public: anyone can see what's in it. Only add pictures and clips you're fine with sharing.

## Changing it

Open [`hero.json`](hero.json) on GitHub, tap the pencil, change it and commit. Then pull down Home in the app. GitHub can take about five minutes to hand out a change.

If something is wrong with the file, the app keeps showing the last version that worked, and **Settings → Home Banner** says what's wrong.

## What it can say

```json
{
  "list": "https://mdblist.com/lists/linaspurinis/top-watched-movies-of-the-week",
  "count": 6,
  "shuffle": false,
  "titles": [
    {
      "link": "https://www.themoviedb.org/movie/603-the-matrix",
      "pin": true,
      "image": "images/matrix.jpg",
      "clip": "clips/matrix.mp4",
      "text": "Free your mind."
    },
    {
      "link": "https://www.themoviedb.org/tv/1396-breaking-bad",
      "text": "Say my name."
    }
  ]
}
```

| Name | Meaning |
| --- | --- |
| `list` | A list on mdblist.com. Titles that aren't in the library are left out. |
| `shows` | A list for shows, next to one with movies in `list`. Without it, Hestia picks shows from what's new and good in the library. Needs Hestia 0.33. |
| `count` | How many titles to show, up to 10. |
| `shuffle` | `true` picks different ones from the list every day. |
| `titles` | Extras for single titles. Without a `list`, these are what the banner shows. |
| `link` | The title's page on themoviedb.org or imdb.com. The only part a title must have. |
| `pin` | `true` always shows it, before the list. Without this, movies that only have a stand-in file, such as Aggregarr's, are left out. |
| `image` | An upright picture without text. Also used on the title's own page. |
| `clip` | An upright video. It plays without sound and repeats. |
| `text` | Replaces the description. |
| `moment` | Where the app's own clip starts, such as `0:42:10`. `none` leaves the title without one. |

Titles without a `clip` get a square one that the phone makes from the movie or its trailer. `moment` counts in the movie, or in a show's first episode.

Put a comma between titles, but none after the last one.

## Pictures and clips

Open the `images` or `clips` folder on GitHub and choose **Add file → Upload files**.

- Pictures: JPEG, about 1290 × 2400.
- Clips: MP4 with H.264 or HEVC, about 1080 × 2010, 8 to 30 seconds, under 10 MB. Phones download them, also away from home.
- Keep the important part in the upper two thirds. The logo, text and buttons cover the rest.
- When replacing one, give it a new file name, because phones keep the old one.

## Logos for seasons

[`season-logos.json`](season-logos.json) says which logo belongs to which season of a show, for everyone who uses Hestia with a TMDB key. The show is its path at TMDB, a season is a number or a range, and the logo is the name of a picture at TMDB:

```json
{ "tv/12345": { "1-16": "/aBcDeF.png", "17+": "/gHiJkL.png" } }
```

What someone picks in the app comes first on their own phone. **Copy Report** in the app has a line for each pick, starting with `Season logo:`.

[`season-posters.json`](season-posters.json) does the same for posters. Those that have the show's name on them end with `#titled`, like `/name.jpg#titled`, so that no logo is shown together with them.

Both files also have movies, like `movie/603`. `"title"` instead of a season is for the whole movie or show. Posters for those come in three kinds:

- `/name.jpg`: one without text. The logo goes on top.
- `/name.jpg#titled`: one with the name on it. Only the title's own page shows it, without a logo.
- `/name.jpg#wide=35`: a wide picture without text. The number says which part of it fills the upright screen, from 0 at the left to 100 at the right.

The last two need Hestia 0.32.

## Keeping titles off Home

[`hidden.json`](hidden.json) is for everyone, like the others:

```json
{ "tv/12345": { "title": "hidden" }, "movie/678": { "title": "shown" } }
```

A hidden title doesn't turn up in the banner, ideas, moods and lists, even if `hero.json` names it. It stays in libraries and in search. Hestia keeps explicit titles out by itself, and `shown` is for those where it's wrong. Anyone can read this file.

## The page for all of this


There's a page for setting them, so nobody has to write these files by hand: [`logos/index.html`](logos/index.html). Only those who may write to this repository can save. It needs a key for TMDB, and works from a computer as a file, or in any browser once GitHub Pages is on for this repository.
