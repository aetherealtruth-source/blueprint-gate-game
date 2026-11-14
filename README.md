# Blueprint! — The Gate Game

The standalone Android app for Blueprint! — The Gate Game (Temple room 12 of
human-design-labyrinth.com). The game lives inside the app: no wrapper, no
browser bar, offline solo and pass-and-play.

Built in the cloud by GitHub Actions (see .github/workflows/build.yml): the
build fetches the game's voices from the live site and generates the launcher
icons from the site icon, then produces an unsigned AAB which is saved to the
'builds' branch and signed at home with the Play upload key.

Package: com.humandesignlabyrinth.gategame
