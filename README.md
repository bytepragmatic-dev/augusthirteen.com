# AugusThirteen website

Static site for augusthirteen.com, served by GitHub Pages. There is no build step: what is in this repository is what visitors get.

- `index.html`: home page, lists every game
- `hive-journey/`: Hive Journey page
- `hive-journey/play/`: Hive Journey demo, one self-contained file
- `hive-journey/support/` and `hive-journey/privacy/`: support page and privacy policy
- `hive-journey/get/`: where invitations from the game lead. It sends each phone to its own store

The app and both stores link to the `get/`, `support/` and `privacy/` addresses and to `app-ads.txt`, so do not move them.
- `app-ads.txt`: names the ad network allowed to sell ads in the games
- `assets/`: pictures, icons and fonts

To add a game, create a folder with its own `index.html`, put its demo in a `play/` folder inside it, and add it to the home page.
