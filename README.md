# AniManga Ranker

Rank your AniList anime or manga from best to worst by picking between two shows at a time.

**[Open AniManga Ranker](https://joeytheduck1.github.io/AniManga-Ranker/)**, no install or login needed.

[Changelog](https://github.com/Joeytheduck1/AniManga-Ranker/wiki/Changelog) | [Planned Features](https://github.com/Joeytheduck1/AniManga-Ranker/wiki/Planned-Features)

<!-- SCREENSHOT: main comparison screen (two cards side by side). Replace this comment with your image. -->

> **Who made this:** I'm not a programmer. GitHub Copilot wrote almost all of the original code from my instructions, and Claude (Claude Code) later cleaned it up, fixed bugs and added the newer features. My part was deciding what it should do and testing it.

> **Not affiliated with AniList.** AniManga Ranker is a fan-made tool. It only reads your public list through the AniList API.

## Before you start

Ranking a whole list takes a while. A list of about 250 shows needs roughly 1,000 to 1,500 picks, which is one and a half to two hours at five seconds a pick. Your progress saves in your browser automatically, so you can close the tab and come back later.

Your AniList profile must be **public**.

## How to use it

1. Enter your AniList username.
2. In **Settings**, choose:
   - which lists to rank: Completed, Watching/Reading, Paused, Dropped
   - which formats to include (TV, Movie, OVA, Manga, Novel and so on)
   - **Include Images** to show covers
   - **Group Prequels/Sequels** to rank a whole series (its seasons, sequels, side stories and movies) as one entry, scored with the average of your scores
3. Click **Fetch Anime List** or **Fetch Manga List**.
4. Pick the one you rank higher. Click it, or use the keyboard:
   - **←** or **1** picks the left one
   - **→** or **2** picks the right one
   - **Ctrl+Z** undoes your last pick
5. Keep going until every show is placed. The progress bar shows how far you are and about how many picks are left.
6. Your final ranking opens in a window where you can copy it or download it as a .txt or .csv file.

<!-- SCREENSHOT: Settings card with the list and format checkboxes. Replace this comment with your image. -->

<!-- SCREENSHOT: a grouped series card showing all its posters. Replace this comment with your image. -->

## Other tools

- **Undo:** takes back your last pick, up to 200 picks back, even after reloading.
- **Edit Sorted List:** fix your ranking by hand. Drag shows around, or search for a title, click it and move it to a position number.
- **Finish List Early:** shows your ranking so far, ready to copy or download.
- **Season and Year:** rank only the shows from one season or year.

<!-- SCREENSHOT: Edit Sorted List window. Replace this comment with your image. -->

<!-- SCREENSHOT: Final Ranking window with the copy and download buttons. Replace this comment with your image. -->

## How the ranking works

The ranking is built by inserting one show at a time into a sorted list, like sorting a hand of cards.

1. Your list is fetched from AniList and ordered by your score. Shows with the same score are shuffled.
2. The first two shows are compared, and that starts the sorted list.
3. Each new show is placed by asking you to compare it with shows already in the list, narrowing down its spot until there is only one place it can go.

The order of the questions is guided by your AniList scores. The app works out where the new show most likely belongs, based on its score and on how closely your picks have followed your scores so far. Each question then splits the likely spots in half. If your scores are a good guide, a show is placed in a few picks. If you rank something very differently from its score, it costs only one or two extra picks.

Every pick still decides the order, so the final ranking matches your answers exactly. The scores only change which questions are asked, not where a show ends up.

## Credits

- List data and cover images from the [AniList API](https://anilist.co).
- Runs in the browser with [PyScript](https://pyscript.net).
