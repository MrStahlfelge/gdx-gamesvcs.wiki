Welcome to the gdx-gamesvcs wiki!

See the pages for the game services for the documentation how to integrate them into your project. For integrating the Interface API in your project, see the [Main Readme](https://github.com/MrStahlfelge/gdx-gamesvcs).

## Feature overview
This table gives you a quick overview which features the different game services provide and which are supported by this library's implementations. See the wiki pages for the game services for more information.

| Game service    | Ach.  | incr. A. | Leader | Events | Cloud |
| --------------- |:-----:|---------:|-------:| ------:|------:|
| **Play Games**  | yes   | yes      | yes    | yes    | yes   |
|  - Android      | yes   | yes      | yes    | yes    | yes   |
|  - Desktop      | yes   | yes      | yes    | no     | yes   |
| **Game Circle** | yes   | yes      | yes    | no     | yes   |
|  - Android      | yes   | yes      | yes    |        | yes   |
| **Game Jolt**   | yes   | no       | yes*   | (yes)  | yes   |
|  - Core         | yes   |          | yes*   | (yes)  | no    |
| **Kongregrate** | (yes) | (yes)    | yes    | (yes*) | no    |
|  - HTML         | (yes) | (yes)    | yes    | (yes*) |       |

Remarks:
* GameJolt leaderboards allow guest scoring
* Kongregate events are not accessible for analytics