Welcome to the gdx-gamesvcs wiki!

See the pages for the game services for the documentation how to integrate them into your project. For integrating the Interface API in your project, see the [Main Readme](https://github.com/MrStahlfelge/gdx-gamesvcs).

## Feature overview
This table gives you a quick overview which features the different game services provide and which are supported by this library's implementations. See the wiki pages for the game services for more information.

| Game service    | Ach.  | incr. A. | Leader | Events | Data  |
| --------------- |:-----:|---------:|-------:| ------:|------:|
| **Play Games**  | yes   | yes      | yes[3] | yes    | yes   |
|  - Android      | yes   | yes      | yes[3] | yes    | yes   |
|  - Desktop[5]   | yes   | yes      | yes[3] | no     | yes   |
|  - HTML[6]      | | | | | |
| **Game Circle** | yes   | yes      | yes[3] | no     | yes   |
|  - Android      | yes   | yes      | yes[3] |        | yes   |
| **Game Jolt**   | yes   | no       | yes[1] | yes[1] | yes   |
|  - Core         | yes   |          | yes[1] | yes[1] | yes[5]|
| **Kongregrate** | yes[2]| yes[2]   | yes    | yes[4] | no    |
|  - HTML         | yes   | yes      | yes[2] | yes    |       |
| **Newgrounds**  | yes   | no       | yes    | yes[1] | no    |
|  - HTML         | yes   |          | yes    | yes[1] |       |

Remarks:

[1] allows submitting without user session

[2] not fetchable 

[3] not fetchable without authenticated user session

[4] not accessible for analytics

[5] not available before gdx-gamesvcs v0.2

[6] current WIP, see issue #17.

## Versioning

Current working versions: 0.2.1-SNAPSHOT

Current stable version: 0.2.0

Versioning of this lib follow 0.version.patch

Version number is incremented if core behaviour or interface changes, patch version is incremented for bug fixes or minor enhancements that do not affect the usage of the lib.