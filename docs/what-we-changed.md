# What we changed

This describes what we did on our own TV, and why. Finished patches are left out on purpose. If you want to write your own, see [Build your own version](build-your-own.md).

From easy to deep, there are three levels: data, files and code. Most of the result comes from the first one.

## 1. Data: database triggers

HomeMedia and HomeSidebar write their own values again and again. So a changed value does not last. We added database triggers that change it back
each time: 14 for the page and 2 for the left menu.

| Result | Entry | New value |
|---|---|---|
| Only the app row | `d/ug.tab@ForYou` | children = only `d/launcher` |
| No banner picture and text | `d/topbanner.default` | transparent picture, empty title and subtitle |
| No Live and Apps tabs | `d/tab.layer.ug` | children = only For You |
| The last tab is invisible | `d/ug.tab@ForYou`, `d/tabs` | no text and picture; a special title marks the row for our patch (see 3) |
| Photo as background | `d/media.category` in **both** databases | path of the photo instead of a colour name (see 3) |
| See-through left menu | `d/media.category` in both databases | own shadow picture, empty picture for the light line |
| Rectangular tiles | `d/webapp@<app id>` | own wide pictures |

What we learned:

- Entries must be matched by `componentID`, not by a fixed list of numbers. Our first rule matched one exact list. When Samsung sent a new one, the recommendations were back.
- The tab row must stay in the page. Without it the app row cannot get the focus. So we hide it.
- Home takes the shape of a tile from its picture. A square picture becomes the round shape, a wide one a rounded rectangle. No patch needed.
- Seven wide tiles and the edit button fit on the screen. With eight, the row scrolls.
- The hidden Apps page still exists. The program `com.samsung.tv.store` can be started directly.

## 2. Files: overlays

Eight files are covered by our own versions, without changing the originals. The overlays are gone after a restart and are mounted again each time.

| Overlay | Effect |
|---|---|
| the 4 copies of the colour table | page colours transparent, open left menu 60 % dark; five values differ from the original |
| the 2 pictures of the gradient below the banner | no dark line across the photo |
| `ViewPluginPages.dll`, `ViewPluginFullHomeTiles.dll` | see 3 |

## 3. Code: three patched DLLs

Some things are fixed in the code and cannot be changed with data:

| File | What we changed |
|---|---|
| `csfs.dll` | `FullView.SetBGColor`: a background that is not a colour name is shown as a picture |
| `ViewPluginPages.dll` | `BackgroundView.CreateBackground`: the dark teal over the photo becomes transparent |
| | the page does not scroll when the app row gets the focus |
| | the app row is near the bottom, and the hidden tab row gets no focus |
| `ViewPluginFullHomeTiles.dll` | tile corners of 16 instead of 32 pixels |
| | `VPTopBannerImageView`: time and date at the top right |

**How we found these places and how each change works: [Inside the DLL patches](dll-patches.md).** That is the most interesting part of this research.

Such patches fit exactly one version of a file. Ours check that first and refuse every other version.

## 4. Recommendations

The triggers hide the rows. In addition, a domain filter on the TV blocks the server where the recommendations come from. The filter alone is not enough: after a
restart HomeMedia can load the list before the filter is active.

One side effect: HomeMedia now uses 4 to 5 % of one processor core most of the time, and up to 15 % at some times. Very likely it tries the blocked address again and again, but we
have not proven it, and not solved it.

## Known limits

- A Samsung update changes the DLLs, and then the patches do not fit any more. We keep firmware updates off.
- We check since 2026-12-29 whether our changes use more and more memory. Nothing points to that so far, but no run was long enough for a final answer. The numbers are in the [README](../README.md).
