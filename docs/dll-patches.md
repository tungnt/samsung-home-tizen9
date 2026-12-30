# Inside the DLL patches

The database can hide rows and swap pictures. Three things it cannot do: show a photo behind the whole page, move the app row, and show a clock. These are
decided in the code. This page explains how we found the right places, how the original logic works, and what we changed.

It explains the ideas in our own words. Samsung's code, exact positions in the files and finished patches are left out on purpose.

## How we found the places

Home is written in .NET. The compiled files still contain the names of classes and methods, and all texts. The two view files are debug builds, which makes them
even easier to follow. Our way, again and again:

1. **Find the layer on screen.** Give one colour name a bright magenta in the colour table, restart Home, take a screenshot.
2. **Find the text in the code.** Search the DLLs for that colour name, a style name or a field from the database, and list the methods that use it.
3. **Follow the callers** until it is clear where the value comes from.
4. **Change one thing, take a screenshot.**
5. **Compare the code before and after.** Only the intended methods may differ.

Most changes keep the size of the method. New logic goes where the method only wrote log messages, so nothing else in the file has to move. Only the clock needs
really new code. We added it with Mono.Cecil, which writes the whole file again.

## 1. The photo behind everything

**The problem.** The page has a field for its background, but it accepts only the *name of a colour*. Three layers are involved, one behind the other.

**Layer one: `FullView.SetBGColor` in `csfs.dll`.** It fills the root of the page. The logic, simplified:

```text
original:  if the value is a known colour name → use this colour
           else                                → use a fixed default colour

ours:      if the value is a known colour name → use this colour
           else                                → use the value as the path of a picture
```

The root is a normal view that can show a picture, Samsung only never uses that here. We gave up the default colour, and its space was enough for the new
line. With a normal colour name nothing changes, so the patched file also works with the original Home.

It had no effect at first: the TV was running the precompiled copy `csfs.ni.dll`. With that file moved away, the TV compiles the patched one at the start.

**Layer two: `BackgroundView.CreateBackground` in `ViewPluginPages.dll`.** This view lies above the root and gets the same value. A path is not a colour name, so
it chose *its* default: a dark teal with 98 % opacity. The photo was there, but behind an almost solid wall. We replaced the name of this default colour with one that
is fully transparent. The same default is used in a second method, which we left alone.

**Layer three: the dark layer of the top banner** in `ViewPluginFullHomeTiles.dll`. Its colour name is fixed in the code, but the colour behind the name comes from the colour
table. So no patch is needed: we made the colour transparent in the table.

## 2. The position of the app row

**The page does not scroll.** When the app row got the focus, the page jumped up. Each row style has fixed settings in the code. The app row used the scroll type
`offset`: move the row to a fixed place near the top. Another type already exists, `fit`: move only if the row is not fully visible. We changed this one word.
The same setting in the database is ignored for styles that the code knows.

**The row sits near the bottom.** Rows are stacked from top to bottom, so the height of the banner decides where the app row is. All sizes are in units of 8 pixels:

| | Original | Ours |
|---|---|---|
| Banner | 43 | **83** |
| Tab row | 23 | 23 |
| App row | 21 | 21 |
| Sum (screen: 135) | 87 | 127 |

The tiles begin 3.5 units inside their row: (83 + 23 + 3.5) × 8 = pixel 876. If the sum is higher than 135, the page starts to scroll again. The banner has a second
value for its content height. It needs the same number, or a bright band stays when the edit mode darkens the page.

**The focus skips the hidden tabs.** This was the hardest part. The tab row is invisible, but it must stay in the page, because without it the app row never gets
the focus. And the original code always sends the focus to the tabs first, so the focus disappeared on something that nobody can see. Two changes work together:

- **`FSScrollViewBridge.IsItemFocusable`:** a row with the title `none` cannot take the focus. We give the tab row that title in the database. Other pages with tabs work as before.
- **`FSScrollView.TrySetFocus`:** if the target is the header and its tab row cannot take the focus, go to the first app instead. The framework only refuses a target that
  cannot take the focus. It does not look for another one, so the first change alone is not enough.

A third, small change removes the frame picture around the tabs.

## 3. Tile corners

Two constants set the corners of all tiles on Home. Both went from 4 units (32 pixels) to 2 units (16 pixels).

## 4. The clock

**The idea.** The top banner (`VPTopBannerImageView`) has two text boxes, for a title and a subtitle. We had made the banner transparent and its texts empty, so the boxes were there,
in the right font and colour, without a job. The clock only fills them:

```text
when the banner is created    → start a timer, 5 seconds
when the banner is updated    → own title empty? show time and date. Otherwise show the title as usual
on each tick                  → write time and date, but only if the text has changed
when the banner is destroyed  → stop the timer
```

**Details that mattered:**

- The timer must stop with the banner. Otherwise it would keep an old banner alive and write into it.
- A text is only set when it is different. So the screen is drawn again once a minute, not every five seconds.
- The boxes were made for centred text in the middle of the banner. We made them wider, moved them up and aligned them to the right.
- Our first version showed "…" instead of the time. The box was 10 units high, too low for the large text. With 14 units it works.
- The patch uses functions that the file already used, with one exception: the call for the local time. It needs no new libraries.

## What we would tell others

- **Look for a switch that already exists.** `fit`, the picture background and the empty text boxes were all there. The best patches changed one word or one number.
- **Data before code.** What a trigger or the colour table can do needs no patch, and it survives an update of the program more easily.
- **A patch belongs to one version.** After every update of the program all places must be found again.
