# Settings Reference

Every setting the Manager offers, grouped the way **Settings** groups them. Each table is one page of the group named above it; the key is the name the setting has in the configuration file.

## VPinFE

### VPinFE > Network

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Port** | `network.http_port` | `8001` |  |
| **Reachable From** | `network.http_bind` | `0.0.0.0` | This Device Only shuts out the Remote too. Choices: `0.0.0.0` (Your Network), `127.0.0.1` (This Device Only). |
| **Window Port** | `network.ws_port` | `8002` | Used only on this device. |
| **Library** | `network.library_url` | empty | Which device this one reads its library from. |
| **Verify Shared Library** | `network.verify_shared_library` | `false` | Compares files at startup and changes nothing. |

### VPinFE > Logging

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Log Verbosity** | `logger.level` | `debug` | Choices: `debug` (Debug), `info` (Info), `warning` (Warning), `error` (Error). |
| **Log to Terminal** | `logger.terminal` | `true` |  |

### VPinFE > Backups

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Backups Folder** | `backups.folder` | empty | Changing it asks whether to move the backups already made. |

### VPinFE > Manager

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Appearance** | `manager.appearance` | `synthwave` | Choices: `synthwave` (Synthwave), `dark` (Dark), `light` (Light), `system` (System). |
| **Show** | `manager.thumbnail` | `wheel` | Choices: `none` (None), `wheel` (Wheel), `backglass` (Backglass), `playfield` (Playfield), `logo` (Logo). |
| **Shape** | `manager.thumbnail_shape` | `auto` | Automatic draws wheels square and the rest wide. Choices: `auto` (Automatic), `square` (Square), `wide` (Wide). |
| **Height** | `manager.thumbnail_height` | `small` | Choices: `small` (Small), `medium` (Medium), `large` (Large). |
| **Frame** | `manager.thumbnail_frame` | `true` | Keeps light images readable on a light background. |
| **Thumbnail Cache Limit** | `manager.thumb_cache_max_mb` | `500` |  |
| **Date Format** | `manager.dates` | `language` | Choices: `language` (22 Sep 2026 (Language)), `iso` (2026-09-22 (ISO)), `mm/dd/yyyy` (09/22/2026 (MM/DD/YYYY)), `dd/mm/yyyy` (22/09/2026 (DD/MM/YYYY)), `dd.mm.yyyy` (22.09.2026 (DD.MM.YYYY)), `yyyy/mm/dd` (2026/09/22 (YYYY/MM/DD)). |
| **Time Format** | `manager.times` | `24h` | Choices: `24h` (14:05 (24-hour)), `12h` (2:05 PM (12-hour)). |
| **Relative Dates** | `manager.relative_dates` | `true` | Shows recent dates as “3 days ago”. |
| **Units** | `manager.units` | `region` | Choices: `region` (Automatic), `cm` (Centimeters (cm)), `in` (Inches (in)). |
| **Open Links In** | `manager.open_links` | `new` | Choices: `new` (A New Tab Each Time), `reuse` (One Tab I Keep Using). |
| **Rows to Hide** | `manager.hidden_overview` | empty | Overview rows that stay quiet. A row left on reports whatever it finds. |

### VPinFE > Commands

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Give Each Command** | `commands.timeout` | `15` |  |
| **When VPinFE Starts** | `commands.on_vpinfe_start` | empty | One command per line, run before VPinFE's services start. |
| **When VPinFE Exits** | `commands.on_vpinfe_exit` | empty | Run last, even when VPinFE stops because of an error. |

### VPinFE > Tools

| Setting | Key | Default | What it does |
|---|---|---|---|
| **RAR Tool Path** | `tools.rar_path` | empty | Needed to import RAR archives: unar, unrar, 7-Zip or bsdtar. |
| **FFmpeg Path** | `tools.ffmpeg_path` | empty | Needed to record media. |
| **grim Path** | `tools.grim_path` | empty | Needed for Take Picture and for recording images of the screens. |
| **wf-recorder Path** | `tools.wf_recorder_path` | empty | Needed to record video of the screens. |
| **GStreamer Path** | `tools.gstreamer_path` | empty | Needed to record on KDE Plasma and GNOME. |
| **wtype Path** | `tools.wtype_path` | empty | Needed on Wayland to press a table's keys. |
| **ydotool Path** | `tools.ydotool_path` | empty | Needed on Wayland to press a table's keys. |
| **nvidia-smi Path** | `tools.nvidia_smi_path` | empty | Needed to read NVIDIA graphics cards. |
| **nvtop Path** | `tools.nvtop_path` | empty | Needed to read graphics cards VPinFE cannot read itself. |

## Hardware

### Hardware > Displays

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Screen** | `windows.playfield.screen_id` | `0` |  |
| **Mounting** | `windows.playfield.orientation` | `landscape` | Tells themes the screen's shape, and rotates nothing. Choices: `landscape` (Landscape), `portrait` (Portrait). |
| **Rotation** | `windows.playfield.rotation` | `0` | On top of any turn your operating system makes. Choices: `0` (0°), `90` (90°), `180` (180°), `270` (270°). |
| **Screen** | `windows.backglass.screen_id` | empty |  |
| **Theme Window Bounds** | `windows.backglass.override` | empty | The window's real position and size, as x, y, width, height, passed to the theme.  Does not move the window.  Empty means the theme measures it. |
| **Screen** | `windows.scoreview.screen_id` | empty |  |
| **Theme Window Bounds** | `windows.scoreview.override` | empty | The window's real position and size, as x, y, width, height, passed to the theme.  Does not move the window.  Empty means the theme measures it. |
| **Screen** | `windows.topper.screen_id` | empty |  |
| **Enable Real DMD** | `real_dmd.enabled` | `false` |  |
| **Enable PIN2DMD** | `real_dmd.pin2dmd_enabled` | `false` |  |
| **Pixelcade Serial Port** | `real_dmd.pixelcade_serial_port` | empty |  |
| **ZeDMD Serial Port** | `real_dmd.zedmd_serial_port` | empty |  |
| **ZeDMD Wi-Fi Address** | `real_dmd.zedmd_wifi_address` | empty |  |

### Hardware > Input

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Previous** | `input.previous` | `key:ArrowLeft,key:ShiftLeft,pad:standard/button:14,pad:standard/button:6,opd:left_flipper` |  |
| **Next** | `input.next` | `key:ArrowRight,key:ShiftRight,pad:standard/button:15,pad:standard/button:7,opd:right_flipper` |  |
| **Page Previous** | `input.page_previous` | `key:PageUp,key:ArrowUp,pad:standard/button:12,pad:standard/button:4,opd:left_magna` |  |
| **Page Next** | `input.page_next` | `key:PageDown,key:ArrowDown,pad:standard/button:13,pad:standard/button:5,opd:right_magna` |  |
| **Select** | `input.select` | `key:Enter,pad:standard/button:0,opd:start,opd:launch` |  |
| **Back** | `input.back` | `key:Escape,key:KeyB,pad:standard/button:1,opd:exit` | Closes a menu, or goes up to collections from the game wheel. |
| **Menu** | `input.menu` | `key:KeyM,pad:standard/button:9,opd:fire` |  |
| **Collection Menu** | `input.collection_menu` | `key:KeyC,pad:standard/button:8,opd:extra_ball` |  |
| **Tutorial** | `input.tutorial` | `key:KeyT` |  |
| **Quit** | `input.exit` | `key:Escape@hold:1500,key:KeyQ,pad:standard/button:1@hold:1500,opd:exit@hold:1500` |  |
| **Take Picture** | `input.take_picture` | empty | First press pauses, second takes a picture, Back resumes. |

### Hardware > Output

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Enable DOF** | `dof.enabled` | `false` |  |
| **DOF Config Tool API Key** | `dof.config_tool_api_key` | empty | Copy it from Cabinets in the DOF Config Tool. |
| **Download Config** | `dof.download_config` | `weekly` | Choices: `never` (Never), `daily` (Daily), `weekly` (Weekly), `monthly` (Monthly). |

### Hardware > Recording

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Record With** | `capture.recorder` | `screen` | Choices: `screen` (Screen Recording), `vpx` (Visual Pinball (faster, records every screen at once)). |
| **Playfield** | `capture.playfield` | `both` | Choices: `both` (Image and Video), `image` (Image Only), `video` (Video Only), `none` (Nothing). |
| **Backglass** | `capture.backglass` | `both` | Choices: `both` (Image and Video), `image` (Image Only), `video` (Video Only), `none` (Nothing). |
| **Score View** | `capture.scoreview` | `both` | Choices: `both` (Image and Video), `image` (Image Only), `video` (Video Only), `none` (Nothing). |
| **Topper** | `capture.topper` | `both` | Choices: `both` (Image and Video), `image` (Image Only), `video` (Video Only), `none` (Nothing). |
| **Full Single Screen** | `capture.playfield_fss` | `none` | Choices: `both` (Image and Video), `image` (Image Only), `video` (Video Only), `none` (Nothing). |
| **Sound** | `capture.sound` | `false` |  |
| **Sound From** | `capture.sound_source` | empty |  |
| **Save As** | `capture.scoreview_saves_as` | `scoreview` | Choices: `scoreview` (Score View), `full_dmd` (Full DMD), `real_dmd` (Real DMD). |
| **Length** | `capture.length` | `30` |  |
| **Wait** | `capture.wait` | `30` |  |
| **Frame Rate** | `capture.fps` | `30` | Choices: `30`, `60`. |
| **Size** | `capture.size` | `screen` | Choices: `1920` (1920 on the Long Side), `screen` (Screen's Own). |
| **Video Format** | `capture.video_codec` | `auto` | Choices: `auto` (Automatic), `h264` (H.264), `vp9` (VP9). |
| **Playfield Orientation** | `capture.playfield_orientation` | `bottom_right` | Choices: `bottom_right` (Bottom at Right), `bottom_left` (Bottom at Left), `upright` (Upright). |
| **Record Command** | `capture.record_command` | empty |  |
| **Encode Command** | `capture.encode_command` | empty | Turns each recording into the stored file. |

## Library

### Library > Folders

| Setting | Key | Default | What it does |
|---|---|---|---|
| **PinMAME Folder** | `library.pinmame_folder` | empty | For tables without a pinmame folder of their own. |
| **New ROMs Go In** | `library.new_roms_in` | `game` | Games with a PinMAME folder of their own keep their ROMs there. Choices: `game` (Each game's folder), `shared` (The PinMAME Folder). |
| **Ask Where a New Game Goes** | `automatic.ask_where_new_games_go` | `true` | When off, games go to the folder marked for them. |
| **New Games Folder** | `automatic.new_games_location` | empty |  |
| **Manufacturer Logos Folder** | `media.manufacturer_logos_dir` | empty | Put one image per manufacturer here, named for the manufacturer. |

### Library > Media

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Playfield Media** | `media.playfield_variant` | `table` | Choices: `table` (Standard), `fss` (Full Single Screen), `desktop` (Desktop). |
| **Playfield Resolution** | `media.playfield_resolution` | `4k` | Choices: `4k` (4K), `1k` (1K). |
| **Playfield Video Resolution** | `media.playfield_video_resolution` | `1k` | Choices: `4k` (4K), `1k` (1K). |
| **Images** | `media.preferred_picture` | `auto` | The format Convert starts with for images. Automatic follows its advice. Choices: `auto` (Automatic), `png` (PNG), `webp` (WebP), `jpg` (JPG). |
| **Sounds** | `media.preferred_sound` | `auto` | The format Convert starts with for sounds. Automatic follows its advice. Choices: `auto` (Automatic), `mp3` (MP3), `ogg` (OGG). |
| **Quality** | `media.preferred_quality` | `standard` | Choices: `standard` (Standard), `high` (High). |
| **Keep Originals** | `media.keep_originals` | `auto` | Copies each original to Backups first. Choices: `auto` (Automatic), `keep` (Keep in Backups), `discard` (Don't Keep). |
| **Wheel Set** | `media.wheelset` | empty | Games without this style keep their own wheel. |

### Library > Automatic

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Reload** | `automatic.refresh_minutes` | `0` | Slow over a network share. Choices: `0` (Never), `60` (Hourly), `360` (Every 6 Hours), `1440` (Daily). |
| **Match New Games** | `automatic.match_new_games` | `true` | Uses the game's folder name to find it. |
| **Update Game Details** | `automatic.update_game_details` | `false` | Your own edits stay. |
| **Download Media for New Games** | `automatic.get_media_for_new_games` | `true` | Never replaces your own media. |
| **Update Downloaded Media** | `automatic.update_downloaded_media` | `true` | Never touches your own media. |
| **Delete Pictures Older Than** | `automatic.delete_pictures_older_than` | `0` | Kept pictures stay. Choices: `0` (Never), `30` (1 Month), `90` (3 Months), `180` (6 Months), `365` (1 Year). |
| **Pictures Kept per Game** | `automatic.pictures_kept_per_game` | `0` | Choices: `0` (All), `1`, `3`, `5`, `10`. |
| **Keep Jobs For** | `automatic.keep_jobs_for` | `30` | Choices: `7` (1 Week), `30` (1 Month), `90` (3 Months), `365` (1 Year). |

### Library > Discovery

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Shelf Order** | `manager.discovery_shelf_order` | empty | Top to bottom order of Discovery's Home shelves. Set on the Discovery page. |
| **Shelves to Hide** | `manager.hidden_discovery_shelves` | empty | Shelves Discovery's Home leaves out. Set on the Discovery page. |
| **Virtual Pinball Spreadsheet** | `automatic.download_spreadsheet` | `daily` | Used for matching, game details and new VPS releases. Choices: `never` (Never), `daily` (Daily), `weekly` (Weekly), `monthly` (Monthly). |
| **Show Updates** | `automatic.show_updates` | `true` | On the menu, in Discovery and on each game. |

## Frontend

### Frontend > Presentation

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Cabinet Mode** | `presentation.cab_mode` | `false` | Larger text, and no controls that need a mouse. |
| **Playfield Media Rotation** | `presentation.playfield_media_rotation` | `auto` | Choices: `auto` (Auto), `0` (0°), `90` (90°), `180` (180°), `270` (270°). |
| **Playfield Media Priority** | `presentation.playfield_media_priority` | `video` | Choices: `video` (Video), `image` (Image). |
| **Backglass Media Priority** | `presentation.backglass_media_priority` | `video` | Choices: `video` (Video), `image` (Image). |
| **Score View Media Priority** | `presentation.scoreview_media_priority` | `video` | Choices: `video` (Video), `image` (Image). |
| **Score View Shows** | `presentation.scoreview_shows` | `scoreview` | Full DMD falls back to Score View. Choices: `scoreview` (Score View), `full_dmd` (Full DMD), `real_dmd` (Real DMD), `nothing` (Nothing). |
| **Real DMD Media Priority** | `presentation.real_dmd_media_priority` | `color` | Choices: `color` (Color), `standard` (Standard). |
| **Plays** | `presentation.play_numbers` | `game` | Used for sorting and by themes. Choices: `game` (Whole game), `table` (Table that plays), `launcher` (Launcher program's count). |

### Frontend > Behaviors

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Page By** | `behavior.paging_group` | `sort` | Choices: `sort` (Letter, Year or Rating), `count` (Number of Games). |
| **Games per Page** | `behavior.paging_size` | `10` |  |
| **Tables in the Frontend** | `behavior.tables_in_frontend` | `one_per_game` | Choices: `one_per_game` (One per Game), `every_table` (Every Table). |
| **Open On** | `behavior.startup_collection` | empty |  |
| **Select the Last Table Played** | `behavior.restore_last_table` | `true` |  |
| **Splash Screen** | `behavior.splashscreen` | `false` |  |
| **When the Frontend Quits** | `behavior.on_frontend_quit` | `quit` | Choices: `quit` (Quit VPinFE), `keep` (Keep VPinFE Running). |
| **Ask Before Quitting or Powering Off** | `behavior.confirm` | `false` | Closing the frontend never asks. |
| **Hide Quit from the Main Menu** | `behavior.hide_quit_button` | `false` |  |
| **Mute Frontend Audio** | `behavior.mute_audio` | `false` | Tables still play their own sound. |
| **Run When Idle** | `behavior.attract_enabled` | `true` |  |
| **Start After** | `behavior.attract_idle` | `60` |  |
| **Show Each Game For** | `behavior.attract_step_time` | `8` |  |
| **Order** | `behavior.attract_order` | `random` | Choices: `random` (Random), `in_order` (In Order). |
| **When a Button Is Pressed** | `behavior.attract_on_return` | `restore` | Choices: `restore` (Return to the Selected Game), `stay` (Stay on the Game Showing). |
| **Play Game Sound** | `behavior.attract_audio` | `false` |  |
| **Loading Screen** | `behavior.loading_screen` | `table_video` | Choices: `table_video` (The Table's Loading Video), `table_image` (The Table's Loading Image), `table_playfield` (The Table's Playfield Image), `theme_video` (The Theme's Loading Video), `theme_image` (The Theme's Loading Image), `my_video` (A Video You Choose), `my_image` (An Image You Choose), `spinner` (Spinner), `off` (Off). |
| **Loading Screen** | `behavior.loading_screen_fallback` | `table_image` | Choices: `table_video` (The Table's Loading Video), `table_image` (The Table's Loading Image), `table_playfield` (The Table's Playfield Image), `theme_video` (The Theme's Loading Video), `theme_image` (The Theme's Loading Image), `my_video` (A Video You Choose), `my_image` (An Image You Choose), `spinner` (Spinner). |
| **When the Loading Video Ends** | `behavior.loading_screen_ends` | `stop` | Choices: `stop` (Stop on the Last Frame), `repeat` (Repeat). |
| **Launch Audio** | `behavior.launch_audio` | `table` | Choices: `table` (The Table's Launch Audio), `theme` (The Theme's Launch Audio), `mine` (A Sound You Choose), `off` (Off). |
| **Launch Audio** | `behavior.launch_audio_fallback` | `silence` | Choices: `table` (The Table's Launch Audio), `theme` (The Theme's Launch Audio), `mine` (A Sound You Choose), `silence` (Silence). |

### Frontend > Themes

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Active Theme** | `themes.active` | `Revolution` |  |
| **Theme Lists** | `themes.registries` | `https://raw.githubusercontent.com/vpinfe/themes/main/themes.json` | Only the VPinFE Theme List adds themes on its own. |
| **Single Themes** | `themes.repositories` | empty | Used over a Theme List's theme of the same name. |
| **Check Sources** | `themes.refresh` | `daily` | Choices: `never` (Never), `daily` (Daily), `weekly` (Weekly), `monthly` (Monthly). |

### Frontend > Table Commands

| Setting | Key | Default | What it does |
|---|---|---|---|
| **When Any Table Starts** | `table_commands.on_start` | empty | Run before every table and before its launcher's own commands. |
| **When Any Table Exits** | `table_commands.on_exit` | empty | Run after every table, even one that never started. |
| **A Failure Stops the Launch** | `table_commands.start_required` | `false` | When off, the table starts anyway. |

### Frontend > Browser

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Engine** | `browser.engine` | `webkit` | WebKit is the recommended engine for macOS. Choices: `webkit` (WebKit), `chromium` (Chrome). |
| **Browser Program** | `chromium.path` | empty |  |
| **Default Options** | `chromium.defaults` | `true` | Full screen and autoplay, without Chrome's prompts. |
| **Skip** | `chromium.options_exclude` | empty | Built-in options to drop, named without their value. |
| **Additional Options** | `chromium.options` | empty | A wrong option can stop the browser starting. |

## Settings no page offers

These are read from the configuration file, or set by a feature that draws them itself.

| Setting | Key | Default | What it does |
|---|---|---|---|
| **Media Kinds to Hide** | `library.hidden_media_kinds` | empty | Kinds of media this library does not collect. VPinFE stops showing and counting them; the files stay where they are. |
| **Asset Kinds to Hide** | `library.hidden_asset_kinds` | empty | Kinds of supporting file this library does not collect - an all-EM library has no ROMs. A table that will not launch still says so. |
| **Online Sources to Hide** | `library.hidden_sources` | empty | Online sources VPinFE does not search for files. |
| **Checks to Hide** | `library.hidden_checks` | empty | Library checks that stay quiet. A check left on reports every table it finds a gap in. |
| **Flyer Name** | `library.flyer_name` | `visual_pinball` | Other frontends look for Visual Pinball's name. Choices: `visual_pinball` ((GameInfo)), `vpinfe` ((Flyer)). |
| **Instruction Card Name** | `library.instruction_card_name` | `visual_pinball` | Other frontends look for Visual Pinball's name. Choices: `visual_pinball` ((GameHelp)), `vpinfe` ((InstructionCard)). |
| **Switched-Off Extensions** | `extensions.switched_off` | empty | Extensions that stay unloaded. One installed later starts switched on. |
| **Loading Video You Choose** | `behavior.loading_video_file` | empty |  |
| **Loading Image You Choose** | `behavior.loading_image_file` | empty |  |
| **Launch Audio You Choose** | `behavior.launch_audio_file` | empty |  |
| **Device Name** | `device.name` | empty | Defaults to its hostname. |
| **Features** | `device.features` | `library,frontend,devices,overview` |  |
| **Language** | `device.language` | `auto` | Your table names are never translated. Choices: `auto` (Auto), `en` (English). |
| **When VPinFE Starts** | `device.start_with` | `frontend` | Choices: `frontend` (Open the Frontend), `manager` (Open the Manager), `background` (Run in the Background). |
| **Channel** | `device.update_channel` | `stable` | Beta gets updates first and may be unstable. Choices: `stable` (Stable), `beta` (Beta). |
| **Chunk Size** | `vpxmobile.chunk_size` | `1048576` | Lower it if sends fail on a weak connection. |
| **Send Mobile Settings** | `vpxmobile.send_masked_config` | `false` | For devices on a Visual Pinball older than 10.9. |
| **Mobile INI Word** | `vpxmobile.config_mask` | `mobile` | The word before .ini in a settings file made for a device. |

## Kept by VPinFE

VPinFE writes these itself; they are listed so a configuration file that holds them is not a surprise.

| Key | Default |
|---|---|
| `general.game_root_dir` | empty |
| `device.setup_pending` | `false` |
| `vpinplay.sync_on_exit` | `false` |
| `vpinplay.api_endpoint` | `https://api.vpinplay.com:8888` |
| `vpinplay.user_id` | empty |
| `vpinplay.initials` | empty |
| `vpinplay.machine_id` | empty |
