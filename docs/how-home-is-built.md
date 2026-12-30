# How Samsung Home is built

Found on a 2024 Q80D with Tizen 9, by reading the databases and the .NET code and by testing on the TV. Other models and versions can differ.

## Programs

| Program | What it does |
|---|---|
| `com.samsung.tv.csfs` | Draws Home. A .NET program: `/opt/usr/apps/com.samsung.tv.csfs/bin/csfs.dll`. **Must stay enabled**, or the TV may not finish the next start. |
| `com.samsung.tv.home.media` ("HomeMedia") | Fills the page: rows, tabs, tiles, recommendations. |
| `com.samsung.tv.home.sidebar` ("HomeSidebar") | Fills the left menu. |
| `com.samsung.tv.store` | The Apps page and App Settings. |

`csfs` loads its views from `/opt/usr/apps/com.samsung.tv.coba.edenview/shared/res/`. Two files matter here:

- `ViewPluginPages.dll`: the page, its rows, scrolling, focus and background
- `ViewPluginFullHomeTiles.dll`: the top banner and the tiles

They are debug builds, so the code inside is easy to read with common .NET tools. When Home is stopped, the TV starts it again by itself within about two seconds.

## The two databases

Both are SQLite files in `/opt/usr/home/owner/apps_rw/`. Home reads them when it starts.

| Database | Contains |
|---|---|
| `com.samsung.tv.home.media/shared/trusted/sqlite.db` | the page tree |
| `com.samsung.tv.home.sidebar/shared/trusted/sqlite.db` | the left menu **and the background of the page** |

The important table is `TableEntity`:

- `UID`, `parentUID`: number of the entry and of its parent. Numbers can change, so match entries by `componentID`.
- `componentID`: what it is, for example `d/launcher`
- `childEntityList`: the children in the order on screen, joined with `_`, for example `11_17_20`
- `UIJson`: title, pictures, colours and more

The part of the tree that we use:

```text
d/media.category                  the page
├─ d/topbanner                    the top banner
│  └─ …  d/topbanner.default      its picture, title and subtitle
└─ d/tabs                         the tab row
   └─ d/tab.layer.ug              For You, Live, Apps
      └─ d/ug.tab@ForYou          the rows of "For You"
         ├─ d/launcher            the app row
         │  └─ d/launcher.layer   the tiles: d/webapp@<app id>
         ├─ d/continuewatchrow    Continue Playing
         └─ …                     about 30 recommendation rows
```

The order of the app tiles is also stored outside the database, in the system setting `db/eden/launcher/list` and in two cache files. HomeMedia
writes all of them. Add and remove tiles with the TV's own menus and they stay in step.

Recommendations come from a server and are cached in `.ContentsBrowserCache.1` and `.2` in HomeMedia's data folder. HomeMedia builds the rows from this cache.

## Background layers

From back to front. All sizes in the code are in units of 8 pixels, for a screen of 1920x1080 (240x135 units).

1. **The video.** It shows wherever everything above is transparent. Black without a signal.
2. **`FullView.categoryRootLayout`** in `csfs.dll`. Its colour is `bg_colorchip` from the entry `d/media.category` of the *sidebar* database. Our patch lets it show a picture.
3. **`BackgroundView`** in `ViewPluginPages.dll`. It uses the same value. If that is not a colour name, it falls back to a dark teal with 98 % opacity.
4. **The top banner** in `ViewPluginFullHomeTiles.dll`: a picture of 240x66 units, dark gradients at the left and the bottom, and a dark layer over the rest of
   the page. The colour name of that layer (`CC_Home_BG_Dim_Home`) is fixed in the code. The database cannot change it.
5. **Left menu, tabs and rows.** The closed menu is a picture (`sidebar_fold_bg`), the open menu a colour (`CC_HomeBG_Side_Home`). The thin light line at its edge is
   `lighting_url`; only file names that end in `svg` are accepted there.

## Colours

Colours have names, for example `CC_HomeBG_Main_Home`. A table maps each name to a colour and an opacity. Home uses `HomeCustom_ColorTable.json`, and there are
**four identical copies**, in the folders `com.samsung.tv.csfs`, `com.samsung.tv.SAFCommonPlugin`, `com.samsung.tv.coba.newhome` and
`com.samsung.tv.coba.pconscreen` below `/usr/apps/com.samsung.tv.theme-resource/shared/res/`. Change all four, or you see no difference.

**A good way to find a layer:** give one colour name the value `#FF00FF`, restart Home and take a screenshot. What turns magenta is your layer.

## Files, mounts and namespaces

- `/usr/apps` is read-only. To replace a file there, mount another file over it (`mount --bind`).
- Every start of Home gets its own mount namespace, a copy that follows the one of process 1. A mount made in a root shell stays in that shell.
  This one reaches Home: `nsenter -t 1 -m mount --bind <our file> <their file>`
- The other way round, the root shell can keep an **old copy** of a mount that is already gone. To see what Home sees, read the file through
  `/proc/<pid of csfs>/root/<path>`.
- The `bin` folder of `csfs` is an overlay of its own at every start. Mounts over files in it have no effect. `csfs.dll` must be changed in place.
- `csfs` runs the precompiled `bin/.native_image/csfs.ni.dll` if it exists. Move it away, or a patched `csfs.dll` is ignored. The two view files have no precompiled copy.
- Change a mounted file in place (`cat new > file`). `mv` and `sed -i` make a new file, and the mount keeps showing the old one.
- **Never write into a DLL that a running Home uses.** Home crashes.
- Pictures named in the database must be in the resource folder of an app, for example `/opt/usr/apps/com.samsung.tv.coba.newhome/shared/res/`, with owner
  `tizenglobalapp:root` and label `User::Home` (`chsmack -a User::Home <file>`). Anywhere else you get a broken-picture symbol.

## Screenshots

```sh
dbus-send --system --print-reply --dest=org.enlightenment.wm /org/enlightenment/wm \
  org.enlightenment.wm.info.dump_screen string:/tmp/screen.png
```

This saves the menus as 1920x1080 PNG. Video is never in it.
