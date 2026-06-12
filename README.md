# gptoggle — GlobalProtect Toggle

Toggle GlobalProtect VPN from Spotlight or terminal, without the app auto-starting on login.

## Usage

### From Spotlight
Open `gptoggle.app` — it toggles automatically: loads if GlobalProtect is stopped, unloads if running.

### From terminal
```bash
gptoggle          # toggle (load if stopped, unload if running)
gptoggle load     # force load + open app
gptoggle unload   # force unload + kill app
```

## Install

1. Move `gptoggle.app` to `/Applications` or `~/Applications`
2. Place the `gptoggle` script somewhere in your `$PATH` (e.g. `~/bin/gptoggle`)
3. Disable GlobalProtect autostart (already done if you use the script)

## License

GPL-3.0-only, with permission to create derivative works under the same license.
