### NTsync issues

If you enabled NTsync in `osu-wine --edit-config`, as of **wine-osu** 10.12 it is known to cause random freezes in song select for some people. 
- Disabling it and going back to `fsync` should fix it.

### Change reported Windows version

Apparently **.NET** under Wine has seemingly better performance in song select (especially with heavy ones) using older Windows versions.
- Run `osu-wine --winecfg`
- Change Windows version to `Windows 2003`

This should help with heavy lagging.
- If you're wondering why this isn't default, it's because it caused crashes for some people. Better safe than sorry! 🍸 