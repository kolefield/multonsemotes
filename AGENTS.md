# Multons Emotes

The installed addon folder is `SkateBetterEmotes`. It extends `TwitchEmotes` on WoW Retail and WoW Forever.

## Add an emote

1. Use the exact requested trigger, including case and colons. Check `skate_better_emotes.lua` and the installed TwitchEmotes pack for an existing entry with that trigger.
2. Save the image as a 32-bit TGA with alpha in `Emotes/`. Use a power-of-two canvas. For a static emote, 32×32 or 64×64 works with the existing preview slots. Preserve the source proportions and use transparent padding when needed. For example, `:tuna:` fits the full 3:4 portrait into a 48×64 area centered on a 64×64 canvas. Follow the requested framing if a crop is needed.
3. In `skate_better_emotes.lua`, add the trigger to `defaultPack` with the texture path and display size, such as `[":tuna:"] = "Interface\\AddOns\\SkateBetterEmotes\\Emotes\\tuna.tga:28:28"`. Add the same trigger as both key and value in `emoticons`. Append it to `dropdown_2` for **Multons Emotes 2**. The `/emotes` browser and autocomplete read `defaultPack` automatically.
4. For an animation, follow the `:scuba:` example. Stack equal-size square frames vertically in playback order from the top, with any power-of-two padding below the last frame. Key `animatedPack` by the texture path without the display-size suffix. Set `nFrames`, `frameWidth`, `frameHeight`, `imageWidth`, `imageHeight`, and `framerate` to match the asset. Use a frame rate that matches the source timing when it is uniform.

## Verify the change

- Decode the exported TGA and inspect orientation, alpha, framing, and legibility at chat size. For an animation, also check frame order and that playback wraps before the padding.
- Verify exact-trigger chat replacement, autocomplete, **Multons Emotes 2**, and `/emotes`. When a trigger includes colons, confirm that the bare name stays as text. Test against the installed Retail and Forever TwitchEmotes copies when available. A Lua 5.1 check with WoW UI mocks can verify registration and replacement offline. Report live rendering separately.
- When updating an installed copy, check for local changes first. Copy the texture and updated Lua into the client's `Interface/AddOns/SkateBetterEmotes` folder and verify both against the repo. Keep game tests muted unless the user requests audio.
- For a requested release, update the version in `SkateBetterEmotes.toc` and follow the requested Git and publishing scope.
