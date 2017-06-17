[Newgrounds](http://www.newgrounds.com/) is a game page for serving Flash and HTML5 games and by that capable to distribute libGDX GWT games.

## Overview
Newgrounds stable API only supports Flash, but there is a beta API called [NGIO](http://www.newgrounds.io) based on REST services that can be used by HTML5 games.

Newgrounds API supports the following features:
* Achievements (called Medals)
* Leaderboards (called Scoreboards)
* Events

## Configurate your Newgrounds project
Sign up at Newgrounds, create or edit your game project and go to "API Tools". Acitvate the API tools and then enable NGIO API. Disable encryption - it is used for avoiding tampering, but not supported by gdx-gamesvcs-ngio at the moment.

See also: http://www.newgrounds.io/get-started/