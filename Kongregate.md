[Kongregate](http://www.kongregate.com/) is a game page for serving Flash and HTML5 games and by that capable to distribute libGDX GWT games. It is mainly interesting for its good monetization: Players have to view an ad before the game starts, the revenue is around 1 ct per 10 plays.

## Overview
Kongregate provides a working JS library for accessing its API. So the KongClient is very lightweight.

Kongregate API supports the following features:
* Leaderboards (called Highscore)
* Events (called Statistics)

Kongregate grants achievements to users - they are called badges -, but you are not allowed to define them yourself. If your game is a chosen one, Kongregate Team will define badges for it based on your events/statistics. Best approach is to define statistics for your achievements, and for that `KongClient` calls submitEvent with value 1 when you call`unlockAchievement()`.

## Configure your Kongregate game
You define the events and scoreboards via its "Statistics" page. Add /statistics to your game url and go on.

See also: http://docs.kongregate.com/docs/concepts-statistics

## Usage in your libGDX project
Include the Kongregate implementation in your `build.gradle` for your HTML5 project:

        compile "de.golfgl.gdxgamesvcs:gdx-gamesvcs-html-kong:$gamesvcsVersion"
        compile "de.golfgl.gdxgamesvcs:gdx-gamesvcs-html-kong:$gamesvcsVersion:sources"

Add Kongregate's JS library to your webapp/index.html:

       <script src='https://cdn1.kongregate.com/javascripts/kongregate_api.js'></script>

Now you can use `KongClient` in your `HTMLLauncher` class. You don't need any specific Kongregate initialization, Kongregate's JS library does this all for you.

Because Kongregate lets you define the statistic IDs yourself, you even don't need to define a mapping for calling `unlockAchievement()`, `submitToLeaderboard()` and `submitEvent()`.

## What work is undone?
Check the [open issues for Kongregate](https://github.com/MrStahlfelge/gdx-gamesvcs/issues?q=is%3Aopen+is%3Aissue+label%3Akongregate)