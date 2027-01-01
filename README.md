# BeeTrade releases

```lua
loadstring(game:HttpGet("https://github.com/samigullindima507-eng/bee-trade-release/releases/latest/download/script.lua"))()
```

The release configures the public HTTPS VPS price catalogue automatically. No GitHub
token, local bridge or running Windows PC is required. Roblox and the executor still
run on the playing device. A fresh device needs the executor's HTTP and file APIs.
Android executor compatibility and the mobile interface have not been verified on hardware.

Version 1.10.52 checks all outgoing copies before auto-accepting, including manually added items.
Green Plus can request missing sticker payment when free Beequip extras are permitted; their value remains excluded.
Configuration behavior is unchanged. The effect-safety and log-storage changes from 1.10.50 remain included.
Native crash resolution remains unverified. Previously deleted components require a normal rejoin.
Payment negotiation preserves the main merchandise while partial payment grows.
Outgoing Beequips stay disabled by default.
Personal presets, account files, private service keys
and upstream proxy credentials are excluded. Existing local settings are retained.
The public price catalogue has request limits; private endpoint access is not included.
Keep the device clock synchronized for the script's existing price freshness checks.
