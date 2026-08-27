# DeeCloset

Personal fork of [ItemRack](https://www.curseforge.com/wow/addons/itemrack) for bug fixes and small quality-of-life tweaks. Keeps the in-game addon folder / SavedVariables named `ItemRack` so it drops in over the upstream install with no data loss.

## Why

Upstream ItemRack (v4.42 Anniversary) has a bug where **manual set swaps pick the wrong variant when you're already wearing an item with the same name but different gems/enchants**. Two "Bulwark of Kings" — one +18 stam, one +12 agi — get treated as interchangeable, so swapping to a set that specifies one won't swap you off the other.

Root cause: `ItemRack.SameID` (used by `IsSetEquipped` and the swap decision loop) compares only the base itemID, not enchants/gems. Fix is coming in a branch.

## Credits

- **Gello** — original ItemRack
- **Rottenbeer, Roadblock** — Classic port
- **Bl4ut0** — Anniversary port

This fork just carries a few extra patches. Please support the upstream authors.

## Install

Drop the `ItemRack` folder into your `Interface\AddOns\` directory (replace the vendor copy). Your `ItemRackUser` / `ItemRackSettings` / `ItemRackEvents` saved variables carry over unchanged.

## License

Follows upstream ItemRack's license terms.