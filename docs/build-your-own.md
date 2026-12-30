# Build your own version

For people who want to do something similar on their own TV, alone or with a coding agent. We share what we know, but no finished files. You write your own code, for the
version on your own TV, **at your own risk**. A mistake can stop the TV from starting, and we cannot repair it for you.

Read [Restart, undo and dangers](boot-and-undo.md) first. We tested on one TV only: Q80D, Tizen 9.0, build `T-PTMDDEUC-0090`. Everything here can be different on yours.

## What you need

- A TV that is already rooted, and a way to run commands as root (we use Vetro). Rooting is not part of this research, see [Credits](../CREDITS.md).
- `sqlite3` on the TV or on your computer, and a way to copy files in both directions
- For the code part: a .NET decompiler or `dnfile`/`dncil` to read, Mono.Cecil or a small script to change
- Your own copies of the files, taken from your own TV. Do not publish them, they belong to Samsung.

## Rules for you and your agent

An agent can copy this list into its instructions.

1. **Read before you write.** First find out the model, the Tizen version and the firmware. Compare the programs, tables and names with this research. If something is missing or different, stop and look closer.
2. **Never switch off `com.samsung.tv.csfs`.** The TV may not finish the next start.
3. **Back up first:** both databases and every file you will touch, on the TV and on a computer. Check that the copies are complete.
4. **Write the undo step before the change,** and test it early, while the change is still small.
5. **One change at a time.** Then restart Home and take a real screenshot.
6. **Never write into a DLL while Home uses it.** Prepare a new file next to it, stop Home, swap, start Home. The TV starts Home again by itself within about two seconds.
7. **Tie each patch to one exact file.** Save the checksum of *your* original and refuse every other file. Also check the old value at each place before you replace it.
8. **Do not guess positions or numbers** in a DLL. Find them in the file from this TV.
9. **The owner decides** before anything is written to the TV, and before a restart of the TV.
10. **Leave alone:** boot files, system partitions, firmware, and everything that is not needed for Home.

## A good order

Each step is useful by itself. You can stop after any of them. Steps 1 to 3 need no DLL patch.

| Step | Goal | Done when |
|---|---|---|
| 0 | Look only: screenshots, copies, list of entries in both databases | you can show the page tree of your own TV |
| 1 | Only the app row, no banner text and picture | the rows stay away after HomeMedia was restarted |
| 2 | Wide tiles | the tiles are rounded rectangles |
| 3 | Colour table and first overlay | one colour turns magenta in a screenshot |
| 4 | Photo as background | the photo is visible, also after HomeMedia was restarted |
| 5 | App row does not scroll, sits lower, hidden tabs get no focus | the first app has the focus when Home opens, and every direction key does something sensible |
| 6 | Clock | it changes with the minute, and opening Home many times does not start more timers |
| 7 | Apply again after a restart | everything is back after a real restart, and nothing happens if nothing is missing |

Before step 7, a restart removes all overlays. That is a good safety net, so do step 7 last. It does not undo the databases and `csfs.dll`.

## Steps 1 and 2: the fields

All in `UIJson` of the table `TableEntity`, except the children:

| Entry | Field | Meaning |
|---|---|---|
| `d/ug.tab@ForYou` | column `childEntityList` | the rows. We keep only the `UID` of `d/launcher` |
| `d/tab.layer.ug` | column `childEntityList` | the tabs. We keep only the `UID` of `d/ug.tab@ForYou` |
| `d/topbanner.default` | `focused_bg_icon`, `extension.wide_bg_icon` | the banner picture |
| | `title`, `subtitle` | the banner text |
| `d/ug.tab@ForYou` | `title`, `unfocused_bg_icon` | text and picture of the tab |
| `d/tabs` | `title` | we write `none`, as a sign for our patch in step 5 |
| `d/webapp@<app id>` | `focused_icon`, `unfocused_icon` | the tile picture. Ours are 600x336 pixels, shown as 200x112 |
| `d/media.category` | `extension.bg_colorchip` | the background: colour name, or with the patch a path |
| | `extension.sidebar_fold_bg` | the picture behind the closed left menu |
| | `extension.lighting_url` | the thin light line. Must end in `svg` |

The last entry must be changed in **both** databases, the others are only in the one of HomeMedia.

Each rule is a pair of triggers, one for `insert` and one for `update`. The idea:

```text
after an insert or update of an entry
  when  it is the entry we mean (by componentID)
  and   the JSON is valid
  and   the value is not already ours          ← without this line the trigger can call itself again and again
  do    write our value into this entry
```

Look up `UID`s inside the trigger, do not write fixed numbers. If the wanted entry does not exist, do nothing. Test on a copy of the database first.

## Step 3: the colours

Five values in the colour table, only the opacity changes:

| Colour name | Ours |
|---|---|
| `CC_HomeBG_Main_Home`, `CC_Home_BG_Main_Home` | 0 |
| `CC_HomeBG_Dim_Home`, `CC_Home_BG_Dim_Home` | 0 |
| `CC_HomeBG_Side_Home` (open left menu) | 60 |

Lay your table over all four copies. Also cover `home_i_bg_banner_gradient_bottom.webp` and `home_i_bg_banner_gradient_bottom_2k.webp`
with an empty picture, or a dark line stays across the photo. See [How Samsung Home is built](how-home-is-built.md) for the namespace rule.

## Steps 4 to 6: where to look in the code

The logic is explained in [Inside the DLL patches](dll-patches.md). These are the names to search for:

| Goal | File | Class and method | Look for |
|---|---|---|---|
| Photo, layer one | `csfs.dll` | `FullView.SetBGColor` | the default colour `CC_BG1298` |
| Photo, layer two | `ViewPluginPages.dll` | `BackgroundView.CreateBackground` | the default colour `CC_BG1198`. We use the transparent `CC_BG200` |
| No scrolling | `ViewPluginPages.dll` | constructor of `MediaAppsLineDetail02` | `scroll_type`: `offset`, better `fit` |
| Row position | `ViewPluginPages.dll` | constructor of `MediaTopBannerLineDetail01` | `layer_height` and `content_height`, both 43 |
| Hidden tabs, part one | `ViewPluginPages.dll` | `FSScrollViewBridge.IsItemFocusable` | the answer for the row with the title `none` |
| Hidden tabs, part two | `ViewPluginPages.dll` | `FSScrollView.TrySetFocus` | the end of the method, where the target is known |
| No frame around the tabs | `ViewPluginPages.dll` | `TabNListLayerView.CreateViews` | the picture `home_i_bg_tab.9.png` |
| Corners | `ViewPluginFullHomeTiles.dll` | static constructor of `VPGUIDef` | `UNIT_CORNER_RADIUS_SIZE` and `UNIT_CORNER_RADIUS_SIZE_TYPE` |
| Clock | `ViewPluginFullHomeTiles.dll` | `VPTopBannerImageView`: `Create`, `UpdateView`, `Destroy` | the text boxes `title` and `subtitle` |

For the focus you need to know how the page counts: group 0 is the header, with the banner as item 0 and the tab row as item 1. Group 1 is the app row. Our rule in
`TrySetFocus`: if the target is group 0, the header has a tab row, there is a group 1, and the tab row cannot take the focus, then the target becomes group 1, item 0.

For the clock, the box sizes in units of 8 pixels:

| | Original | Ours |
|---|---|---|
| Title box | 182 x 22 | 224 x 14 |
| Subtitle box | 182 x 12 | 224 x 5 |
| Space at the top | 10 | 2 |

**Check every patched DLL on the computer before it goes to the TV:** open it again with the decompiler, and compare all methods with the original. Only the ones you
wanted to change may differ.

**Put it on the TV:** the two view files as overlays, `csfs.dll` in place with `csfs.ni.dll` moved away.

## If something goes wrong

- **The page looks broken:** remove your triggers, restore the original values, restart HomeMedia and then Home.
- **Home crashes after a view patch:** remove the overlay in the namespace of process 1, then restart Home.
- **Home crashes after a change of `csfs.dll`:** put the original file back, move `csfs.ni.dll` back, restart Home. Do it **before** you restart the TV.
  We never needed this and have not tested it, so try it once on purpose while everything still works.
- **A change has no effect:** check the namespace, all four colour tables and `csfs.ni.dll`. Then look at [What did not work](dead-ends.md).

So keep a root connection that works without Home, and test it before the first change.

## What is still open

- Why HomeMedia uses 4 to 15 % of one processor core while the recommendations are blocked
- Whether the changes need more memory over many days
- Other models and other versions of Tizen. If you find out more, we would like to hear about it.
