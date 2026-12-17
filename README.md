# glasscometgames.org

The Glass Comet Games website: plain HTML and CSS, no build step. It's served by GitHub Pages
from a public repository (GitHub's free plan only serves Pages from public repositories; the
game itself stays in its private repository, where this folder is the source).

- `index.html`: the studio and Shores of Dregmouth
- `privacy.html`: the game's privacy policy (Google Play and AdMob require one; keep it in step
  with what the game collects)
- `press.html`: press kit (fact sheet, description, screenshots, logos)
- `CNAME`: the custom domain; `.nojekyll`: serve files as they are
- `app-ads.txt`: authorises Google (AdMob publisher pub-8367714955954885) to sell the app's ad space; AdMob checks it before serving full ads
