# Pictures

**Pictures** lists the pictures you took of a table while it was playing, for every game.  You open it to look at them, save the ones you want, keep the ones you do not want cleared out and delete the rest.  It is the **Pictures** tab of **Media & Assets**, under **Library** in the left menu of the [Manager](The-Manager), after [Assets](Assets).  A picture is not [Media](Media): it is yours alone, so nothing downloads it, fills it or replaces it.

![the Pictures page with a picture selected and its panel open](images/pictures-page.png)

## Taking a picture

A picture is taken during play with **Take Picture**, which has no button until you bind one under **Settings > Hardware > Input**.  While a table plays, pressing it pauses the game, pressing it again takes a picture of the screens and **Back** resumes.  [Controls](Controls#take-picture) covers the binding, and [The Remote](The-Remote) has the same button for a mobile device in your hand.

When there is nothing here yet, the page says "No pictures yet; press Take Picture during a game", with **Set a Button for Take Picture** until a button is bound.  A new picture appears in the list and in its game's panel without a refresh.

## The list

One row for each picture, newest first, each with a picture beside the game's name and the table's name under it where the game has more than one.

| Column | What it shows |
|---|---|
| **Game** | The game, with the picture beside it.  **Open the Game** takes you to it. |
| **Taken** | When the picture was taken |
| **Size** | The file's size |
| **Kept** | A lock on a picture automatic cleanup never deletes |

A line over the list counts what is shown, "{count} pictures, {size}", and says what automatic cleanup is set to, as "Automatic cleanup: Off" or "Automatic cleanup: Older than 3 Months, newest 5 pictures per game".  **Search games** narrows the list as you type, and a click on a header sorts it.  [Grids and Panels](Grids-and-Panels) covers the columns, the selection and the menus, which work as they do everywhere else.

Select one or more pictures and the menu offers:

| Action | What it does |
|---|---|
| **Open** | Shows the picture large in a viewer |
| **Download** | Saves the picture, or several as one zip |
| **Keep** | Puts a lock on it.  **Stop Keeping** takes the lock off |
| **Open the Game** | Opens the game in [Games](Games).  It is there for one picture at a time. |
| **Delete** | Asks "Delete this picture?" or "Delete {count} pictures?" once, and says "Deleted pictures cannot be brought back." |

## On a game

A game's panel in [Games](Games) has a **Pictures** section after **Assets**, headed with the count, as "Pictures (3)".  It shows the game's pictures as tiles with the date and size.  A kept picture shows a lock.

- Click a tile to open it in the viewer.
- The menu on a tile has **Open**, **Download**, **Keep** or **Stop Keeping**, and **Delete**.
- **Download All** saves every picture of the game as one zip.
- A deleted picture offers **Undo**, which puts it back, kept if it was kept.

The [Overview](Overview) card for the game you played last says "{count} pictures from this play" for as long as that play has any, and opens the game at its pictures.

## Automatic cleanup

Pictures pile up, so VPinFE can clear them out.  Both settings are under **Settings > Library > Automatic**, and both are off to begin with.

| Setting | What it does |
|---|---|
| **Delete Pictures Older Than** | **Never**, **1 Month**, **3 Months**, **6 Months** or **1 Year**.  Deletes a picture that is older. |
| **Pictures Kept per Game** | **All**, **1**, **3**, **5** or **10**.  Deletes a game's oldest pictures beyond this many. |

It runs when VPinFE starts and then once a day.  It never deletes a kept picture, and a kept picture does not count toward the limit for a game.  It shows in [Jobs](Jobs) as **Delete Old Pictures** only when it deleted something.  [Library Settings](Settings-Library#automatic) covers the page.

## When something goes wrong

- A picture does not appear.  The picture is taken by the frontend while a table runs, so check that **Take Picture** is bound and that its row has no note under it, as [Troubleshooting](Troubleshooting) describes.
- "Couldn't read the pictures" is shown where a game's pictures could not be listed, with the reason.
- A game deleted from disk takes its pictures with it, and the question says how many.
