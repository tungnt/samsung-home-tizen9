# A clean Samsung Home on Tizen 9

How the home screen of a 2024 Samsung TV is built, and how we turned it into one row of apps, a full-screen photo and a clock. No tabs, no
recommendations.

We like the [arn0-tv](https://github.com/NelsonEU/arn0-tv) launcher and took inspiration from it. But it is a separate, third-party launcher that
runs instead of Samsung Home. We wanted the same calm look in the TV's own home screen, so we patch the native Samsung Home app.

> **This is research, not a finished mod.** We share what we found, so that you or your coding agent can write your own code from it: start with
> [Build your own version](docs/build-your-own.md). There are no scripts, no patches and no Samsung files here.
>
> **Everything you do with it is at your own risk.** It needs root, it changes Samsung's own programs, and a mistake can stop the TV from starting.

| Before | After |
|---|---|
| ![Original Samsung Home](images/before-home.jpg) | ![Our Samsung Home](images/after-home.jpg) |
| ![Original Home, left menu open](images/before-menu.jpg) | ![Our Home, left menu open](images/after-menu.jpg) |

All four are real screenshots from the same TV, taken within a few minutes on 2026-12-30. Only the account name in the menu was painted out.
The two tiles on the right of the app row (PlayStation and the four squares) are small private apps.

## The TV

| | |
|---|---|
| TV | Samsung Q80D, 65 inch, 2024, European model (GQ65Q80D) |
| System | Tizen 9.0, build `T-PTMDDEUC-0090` |
| Root | [samsung_tizen_tv_root](https://github.com/commit-regrets/samsung_tizen_tv_root) |
| Root commands, boot hook, domain filter | [Vetro](https://github.com/andrearicci93/vetro) 0.7.5 |

## What we learned, in short

1. **Home is a page tree in a database.** Rows, tabs, tiles and their pictures are entries in an SQLite file. Most of the clean-up is data, not code.
2. **Samsung writes its values back.** A simple `UPDATE` is lost at the next refresh. A database trigger that puts our value back holds.
3. **The page background is in another database** than the page itself: the one of the left menu.
4. **File overlays must be made in the namespace of process 1.** Mounts from a normal root shell never reach Home. Our first tests were worthless because of this.
5. **Precompiled code wins.** A patched `csfs.dll` is ignored as long as its precompiled copy (`csfs.ni.dll`) is there.
6. **Small patches are enough.** Most of what we needed was already in the code: one other word, one other number, two unused text boxes. See [Inside the DLL patches](docs/dll-patches.md).

## Does it use more and more memory?

**So far we see no growth, but the test is not finished.** A small script on the TV writes down the memory every five minutes during normal use: apps, live TV and Home.
Until 2026-12-30 it covers 9.5 hours with the TV on. We leave out the first 15 minutes after each start, because Home is still loading then.

| Program | Measured over | Memory, start → end | Trend |
|---|---|---|---|
| Samsung Home with our patches, longest run | 3.1 hours | 52 → 47 MB | flat |
| HomeMedia (fills the page) | 8.6 hours | 77 → 69 MB | up and down between 54 and 78 MB |
| HomeSidebar (fills the left menu) | 9.2 hours | 34 → 33 MB | flat |

- **Stress test:** we opened the Apps page and went back to Home 80 times. Memory was 52 MB before and 47 MB after.
- **Open files and threads** of Home, which would also show a leak, stayed the same in the longest run.
- **The highest value** of Home was 82 MB, in one run with an app open. It fell again to 65 MB.
- **Processor:** Home itself needs about 0.1 to 0.3 % of one core at rest, with the clock running.

What this does **not** show:

- **No run of Home was long enough yet.** We want at least six hours without a restart of Home before we call it "no leak". The log runs until 2027-01-05.
- **We did not measure the original Home,** so we cannot say if ours needs more or less memory than Samsung's.
- **One side effect is real:** HomeMedia uses 4 to 5 % of one processor core most of the time, 8 to 13 % with live TV, and 14 to 15 % in the last half hour we measured, after a
  restart. We think it keeps asking for the recommendations that we block, but this is not proven.

## Contents

| | |
|---|---|
| [docs/how-home-is-built.md](docs/how-home-is-built.md) | programs, databases, background layers, colours, namespaces |
| [docs/what-we-changed.md](docs/what-we-changed.md) | what we changed and why, from data to code |
| [docs/dll-patches.md](docs/dll-patches.md) | **the core of the research:** how we found the places in the code, and how photo, row position and clock work |
| [docs/build-your-own.md](docs/build-your-own.md) | **for you and your agent:** rules, order of work, fields and names to look for, checks |
| [docs/boot-and-undo.md](docs/boot-and-undo.md) | how it survives a restart, how we went back to the original, and what is dangerous |
| [docs/dead-ends.md](docs/dead-ends.md) | what did not work |
| [CREDITS.md](CREDITS.md) | the work of others that this is built on |

This project is not connected to Samsung. Product names and logos belong to their owners. Everything here comes without any guarantee.
Our text: [MIT licence](LICENSE).
