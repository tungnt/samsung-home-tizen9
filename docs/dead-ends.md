# What did not work

| We tried | What happened |
|---|---|
| Setting another program as home (`db/appfw/home_appid`) | Tizen 9 ignores it. The Home key still opened Samsung Home. |
| Mounts from a normal root shell | Never visible to Home. All tests we made this way were worthless and had to be repeated. |
| Mounts over files in `csfs/bin/` | Not visible either. Every start has its own overlay there. |
| Patching `csfs.dll` alone | Ignored while the precompiled `csfs.ni.dll` is there. |
| Background fields in the *page* database (`bg_colorchip`, `color_table`, `bg_bottom_resource`) | No effect on the background at the start of Home. It comes from the left menu's database. But when HomeMedia rebuilt the page later, the photo was gone, so it must be in both. |
| Changing one of the four colour tables | No difference. All four must change. |
| A 16:9 photo as the banner picture | Squeezed into a wide box of 240x66 units. The banner cannot fill the screen. |
| Pictures in `/opt/usr/data/` | Broken-picture symbol. Only resource folders of apps work. |
| `layer_height` on `d/topbanner` | The banner disappeared and the app row jumped to the top. |
| Copies of an empty row as space above the app row | The whole page broke. |
| Removing the tab row from the page | The app row could not get the focus any more. |
| `scroll_type` in the database | Ignored. For known row styles the value is fixed in the DLL. |
| Switching HomeMedia off | Clean and quiet, but the edit button of the app row and App Settings stop working. |
| Blocking the recommendations with `rtc/db/comss/gpmurl/terra` | Works until the next restart, then the old address is back. |
| Trimming `.ContentsBrowserCache` | Works until the next refresh from the server. |
| A trigger for one exact list of rows | Failed as soon as Samsung sent another list. |
| A start script in `/opt/usr/share/systemd/system/` | Never read. `/etc` is read-only. |
| Overwriting a DLL while Home runs | Home crashes (SIGBUS). |

Tips that saved time: change one thing at a time, take a real screenshot instead of trusting your eyes, and if a result makes no sense, check first whether someone
used the remote.
