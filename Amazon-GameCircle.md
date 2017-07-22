[Amazon GameCircle](https://developer.amazon.com/de/gamecircle) is a games service primarily used on Amazon's Fire devices. It is useable on every other Android device, too.

## Overview
For setting up Amazon GameCircle with your app, you need to upload your signed APK to the Amazon App Store in order to set it up. It does only work with a correctly signed app then.

Amazon GameCircle supports the following features:
* Achievements
* Leaderboards
* Cloud save

## Configure your GameCircle project
According to Amazon's documentation.

## Usage in your libGDX project
Add the dependency to your Android project:

    compile "de.golfgl.gdxgamesvcs:gdx-gamesvcs-android-amazongc:$gamsvcsVersion"

Add the following lines to your AndroidManifest.xml and insert the following lines:

    (here comes much)

Place api_key.txt from GameCircle configuration in android/assets folder.

Change your `AndroidLauncher` to use the `GameCircleClient` and initialize it:

        GdxGame game = new GdxGameSvcsApp();
        GameCircleClient gameCircleClient = new GameCircleClient();
        gameCircleClient.intialize(this).setAchievementsEnabled(true)
                .setLeaderboardsEnabled(true);
        game.gsClient = gameCircleClient;
        initialize(game, config);

See [sample app's Amazon branch](https://github.com/MrStahlfelge/gdx-gamesvcs-app/tree/feature/amazongc) for a full example.

## Work undone
* Cloud save is supported by GameCircle, but not yet implemented