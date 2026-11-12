# Converting Media

You have pictures, sounds or videos from somewhere else, and VPinFE does not use them as they are.  A `wheel.tga` is a picture VPinFE cannot show, and an `.avi` or `.mkv` is a video its screens cannot play.  When you drop files like these on the [Manager](The-Manager), VPinFE offers to convert them as it imports them, so the game ends up with a file it can show.

Nothing is converted without you seeing it first.  Every file that can be converted gets its own choice on the import sheet, one option is marked "Recommended", and each option says what it costs or gains.

## What can be converted

| Kind | VPinFE reads | Becomes | Needs |
|---|---|---|---|
| Pictures | `.tga`, `.tif`, `.tiff`, `.ico`, `.psd`, `.dds`, `.pcx`, `.ppm`, `.avif`, `.jfif`, `.jpe`, `.jp2` | PNG, WebP or JPG | Nothing extra |
| Sounds | `.wav`, `.flac`, `.m4a`, `.aac`, `.wma`, `.aif`, `.aiff`, `.opus`, `.oga` | MP3 or OGG | FFmpeg |
| Videos | `.mkv`, `.avi`, `.mov`, `.m4v`, `.flv`, `.f4v`, `.wmv`, `.mpg`, `.mpeg`, `.ogv`, `.ts`, `.3gp` | MP4 or WebM | FFmpeg |

FFmpeg is the free program VPinFE uses to convert sound and video.  If it is not installed, the sheet says so and offers **Get FFmpeg**, as described [below](#without-ffmpeg).

The file keeps its name and only its ending changes.  `(Playfield) Doom.avi` becomes `(Playfield) Doom.mp4`, and `wheel.tga` becomes `wheel.png`.  It goes to the same place it was headed, so what the file is for never changes.

A file is converted only for a place that takes that kind of file.  A video dropped on a wheel is not converted into a picture, since a wheel needs a picture.  The sheet shows that file with an unchecked, disabled box and says why.

## On the import sheet

Drop the files as [Adding Tables](Adding-Tables) describes.  The rows that can be converted carry a **Convert** choice on their right, with one option marked "Recommended".  The last option of every choice is **Don't Convert**.

![the import sheet with a picture, a sound and a video, each with a Convert choice](images/converting-drop-sheet.png)

The sheet groups what you dropped under **Tables**, **Media** and **Assets**, and shows a heading only when there is more than one group.  The box at the left of each row decides whether it is imported.  A file with nowhere to go, such as a `Manual.docx`, is an unchecked row under **Assets**.  Check it and it is saved in the game folder as it is.

### Pictures

| Choice | What it means |
|---|---|
| PNG - Recommended | Keeps every detail and see-through areas.  The largest files of the three. |
| WebP | Smaller than PNG, keeps see-through areas.  Smaller sizes lose some detail. |
| JPG | The smallest files.  See-through areas fill with black and some detail is lost. |

A picture that is already a JPEG under another name, such as `.jfif` or `.jpe`, is renamed and not converted again, unless you choose PNG.

### Sounds

| Choice | What it means |
|---|---|
| MP3 - Recommended | Plays on every device. |
| OGG | Smaller than MP3 at a similar quality.  Some older Apple devices cannot play it. |

### Videos

A video row has **Convert** for the file type, and the rest sits behind the row's **Settings** summary, which you open with the arrow at its end.

| Choice | What it means |
|---|---|
| MP4 - Recommended | Plays on every device. |
| WebM | VP9 or AV1 video with Opus sound only.  Older Apple devices may not play it. |

A video that is already in a format your devices play is repackaged into the new file type without re-encoding, so nothing is lost and it is quick.  The row says "Repackaged, not re-encoded."  Otherwise it says "Will be re-encoded."

The settings of a video:

| Setting | Choices |
|---|---|
| **Videos** | H.264, VP9 or AV1.  The first one every device you have reported plays is recommended, and an option a device cannot play says which one.  WebM cannot hold H.264, and says so. |
| **Quality** | **Standard** looks the same as the original at normal size, in a reasonable file.  **High** keeps the most detail, with larger files and slower conversion.  **Small** makes the smallest files and converts quickest, with some loss of fine detail. |
| **Sound** | **Keep** leaves the video its sound, converted only where its file type cannot hold it.  **Remove** makes it silent. |

**Quality** also appears on a sound, and on a picture that becomes WebP or JPG.

### Don't Convert

**Don't Convert** imports the file untouched, under the name of the place it was headed.  VPinFE cannot show or play it, so it later appears on the [Media](Media) page as unsupported until you convert it.  Choose it when you want the original in the game folder and mean to deal with it yourself.

### While a table plays

When a video is going to be re-encoded, the sheet asks **While a Table Plays** next to the buttons.  **Wait** pauses the conversion while a table is launching, so the two do not compete for the device.  **Keep Going** carries on, which can slow the launch.  It starts on **Wait**, and it is not asked when nothing is re-encoded.

## Importing

Press **Import** and the choices lock.  Each converted row shows where it is:

- "Waiting" until its turn.
- "Converting to {format}", with a percentage for a video.
- "Converted to {format}" when it is done.

Files are converted one at a time, and the sheet says "Nothing is added until every file is ready".  Only then are they placed in the game.

**Cancel** while converting stops the conversion, says "Import stopped. Nothing was added", and leaves the game as it was.  The same happens if a file cannot be converted: the import fails with the file's name and the reason, and nothing is added.

## Without FFmpeg

A drop with sounds or videos but no FFmpeg shows a yellow notice, "Sounds and videos need FFmpeg to convert.", with **Get FFmpeg**.  Those rows start unchecked with **Don't Convert** chosen, and their convert options are grayed out.  Pictures are not affected, because VPinFE converts them itself.

Choose **Get FFmpeg**, and VPinFE asks before it downloads anything.  Where it has nothing to download, as on Linux, it says how to install FFmpeg instead.  Once FFmpeg is there the rows can be converted, and you can check them again.

## If you convert by hand

A file you converted yourself is yours to keep, and VPinFE never replaces it.  VPinFE uses PNG, JPG, WebP, GIF, BMP and APNG for pictures, MP3 and OGG for sounds, and MP4 and WebM for videos, so a file in one of those can be dropped as it is.

Back to [Adding Tables](Adding-Tables) or [Media](Media).
