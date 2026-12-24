# Canonical calendar

A calendar of the 364-day canonical year, counted from 1829 in six-year cycles. It shows the 24 priestly courses, the stations, the feasts and the moon, and runs from May 1, 1799 to 2187. Underlined words open a short description, summarized from *The Blessings of the Fathers*.

It is a plain web page with no build step and nothing to install.

## Put it online with GitHub Pages

1. Create a new repository on GitHub. On a free account it must be public.
2. Choose **Add file > Upload files**, and upload everything in this folder. The files must sit at the top level of the repository, not inside another folder.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, set the source to **Deploy from a branch**, choose **main** and **/ (root)**, and save.
5. After a minute or two the calendar is at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

If the hidden file `.nojekyll` does not upload, that is fine. The calendar works without it.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole calendar |
| `manifest.webmanifest`, `icon.svg`, `icon-*.png` | Let it be added to a phone's Home Screen |
| `sw.js` | Lets it open without a connection after the first visit |
| `.nojekyll` | Tells GitHub to serve the files as they are |

## How it is counted

The courses are counted in unbroken weeks from Friday, May 15, 1829, taken as the last day of Abijah's week. No record says John the Baptist came in his course's week, so this is a premise. The canonical year is counted from Wednesday, March 25, 1829, in years of 364 days with nothing added. Years before 1829 are the same count carried backward.

To change either anchor, edit `Y0` (the opening of the year) or `A0` (the start of Abijah's week) near the top of the script in `index.html`.
