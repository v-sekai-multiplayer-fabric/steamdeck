# steamdeck — Steam Deck environment as a podman quadlet

A rootless podman **quadlet** that runs the Steam Deck software environment on an x86_64 host. The
Deck is x86_64 (AMD APU), so this runs **natively** — no translation. Games on the Deck run inside the
**Steam Runtime "sniper"** container; this is that exact image, with the Deck display profile.

## quadlets/steamdeck.container

```sh
cp quadlets/steamdeck.container ~/.config/containers/systemd/
systemctl --user daemon-reload && systemctl --user start steamdeck
podman exec -it systemd-steamdeck bash      # Steam Runtime 3 (sniper), x86_64, SteamDeck=1
```

Verified: `Steam Runtime 3 (sniper) / x86_64 / SteamDeck=1 1280x800`, auto-restart.

Image: `registry.gitlab.steamos.cloud/steamrt/sniper/platform` (the official Steam Linux Runtime that
Steam Deck games execute in). Env sets `SteamDeck=1`, `SteamGamepadUI=1`, and the 1280×800 display
profile. No OLED/HDR tuning.
