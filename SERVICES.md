# Outside services

pin-mods has no server of its own and sends nothing anywhere. It leans on the things below.

| Service | Used for | If it is down or missing |
|---|---|---|
| Claude Code (the mod host) | Everything: it loads the mods, draws the band, keeps the pin in the session. | No band. The mod interface is new and can change between releases, so an update can break the band until the mods are updated. |
| GitHub | Install and updates (`claude plugin marketplace add nicopalazzo/pin-mods`), and the `check` workflow. | You cannot install or update. Installed mods keep working. |
| Steps shelf plugin (optional) | The "➕ Shelf" and "↻ Shelf" buttons in `pin`. | The buttons send a message Claude cannot act on. Pinning and ticking still work. |
