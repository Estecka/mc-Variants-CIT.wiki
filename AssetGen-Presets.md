# Asset Generator Presets
Using built-in presets is the easy way to change an item's texture by providing only textures. Not much deeper knowledge of assetgen should be required to use those presets.

To use them, just set your module's `assetGen` option to one of the values listed below:

```json
{
	"type": "...",
	"modelPrefix": "...",
	"assetGen": "item_model/generated"
}
```

## Custom Presets

Assetgen presets are data-driven. Your packs can include additional presets to be reused across multiple module. See here for how to write [Custom Asset Generators](./Asset-Generation#custom-asset-generators).

Presets are stored under `assets/*/variants-cit/assetgen_presets/*`.
For reference, you can find the existing presets [here](https://github.com/Estecka/mc-Variants-CIT/tree/HEAD/src/main/resources/assets/variants-cit/variants-cit/assetgen_presets).

**When refering to a preset, the default namespace is `variants-cit:`, not `minecraft:` !**  
This means you can refer to built-in presets without specifying the namespace, but any preset you create in the `minecraft` namespace needs that namespace to be explicitely specified.

## Built-in Presets
- Presets: `item_model`
	- [`item_model/bow`](#preset-item_modelbow)
	- [`item_model/crossbow`](#preset-item_modelcrossbow)
	- [`item_model/fishing_rod`](#preset-item_modelfishing_rod)
	- [`item_model/generated`](#preset-item_modelgenerated)
	- [`item_model/goat_horn`](#preset-item_modelgoat_horn)
	- [`item_model/handheld`](#preset-item_modelhandheld)
	- [`item_model/handheld_rod`](#preset-item_modelhandheld_rod)
	- [`item_model/player_head`](#preset-item_modelplayer_head)
	- [`item_model/shield_no_pattern`](#preset-item_modelshield_no_pattern)
	- [`item_model/spear`](#preset-item_modelspear)
	- [`item_model/trident`](#preset-item_modeltrident)
	- [`item_model/trident_gui_only`](#preset-item_modeltrident_gui_only)
- Presets: `equippable`
	- [`equipment/elytra`](#preset-equipmentelytra)
	- [`equipment/ghast`](#preset-equipmentghast)
	- [`equipment/horse`](#preset-equipmenthorse)
	- [`equipment/humanoid`](#preset-equipmenthumanoid)
	- [`equipment/llama`](#preset-equipmentllama)
	- [`equipment/nautilus`](#preset-equipmentnautilus)
	- [`equipment/saddle`](#preset-equipmentsaddle)
	- [`equipment/wolf`](#preset-equipmentwolf)
- Presets: `trim_pattern`
	- [`trim_pattern/humanoid`](#preset-trim_patternhumanoid)


## Hook: `item_model`
### Preset: `item_model/bow`
Creates models and items states with the same structure as the vanilla bow.
This expects additional textures or baked models with the following suffixes:
- `_pulling_0`
- `_pulling_1`
- `_pulling_2`


### Preset: `item_model/crossbow`
Creates models and items states with the same structure as the vanilla crossbow.
This expects additional textures or baked models with the following suffixes:
- `_arrow`
- `_rocket`
- `_pulling_0`
- `_pulling_1`
- `_pulling_2`


### Preset: `item_model/fishing_rod`
Creates models and items states with the same structure as the vanilla fishing rod.
This expects additional textures or baked models with the following suffixes:
- `_cast`


### Preset: `item_model/generated`
Creates basic models and item states for a simple item with no animation. Most items will use this option.
This is equivalent to the old-school option `"modelParent":"item/generated"`.


### Preset: `item_model/goat_horn`
Creates models and items states similar to the vanilla goat horn.

No additional texture needs be provided for the tooting animation.
Custom tooting models can be provided with a `_tooting` suffix. Do note that this a **SUFFIX**, unlike the vanilla goat horn which uses `tooting_` as a *prefix*.


### Preset: `item_model/handheld`
Creates basic models and item states for a simple tool with no animation.
This is equivalent to the old-school option `"modelParent":"item/handheld"`.


### Preset: `item_model/handheld_rod`
Creates basic models and item states for a rod-like item with no animation. (stick, blaze rods,..)
This is equivalent to the old-school option `"modelParent":"item/handheld_rod"`.


### Preset: `item_model/player_head`
Creates basic models and item states for head-like items. This is equivalent to the old-school option `"modelParent":"variants-cit:item/player_head"`.

The expected texture for this model is 64x64 pixels, and is formatted like a player skin:

![bbhead.png](./bbhead.png)


### Preset: `item_model/spear`
**This preset is only supported on MC 1.21.11 and onward.**

Creates models and items states similar to the vanilla spear.
This expects additional textures suffixed with:
- `_in_hand`.


### Preset: `item_model/trident`
Creates models and items states similar to the vanilla trident.

This expects additional textures suffixed with:
- `_in_hand`

or additional baked models suffixed with:
- `_in_hand`
- `_throwing`

The auto-generated `_throwing` model will use the `_in_hand` texture.

Generated models will have the same shape as the vanilla trident, and expect a similarly formatted texture.
**Unlike vanilla, the `_in_hand` texture must be located in the same folder as the GUI textures** (like for any other non-trident preset).


### Preset: `item_model/trident_gui_only`
Creates item models for a trident, but only replace the inventory texture. The in-hand model will use the vanilla model and texture.


## Hook: `equippable`


### Preset: `equipment/elytra`
Creates single-layer equipment models for an elytra. The elytra will use the player's cape texture if any.
This expects textures for the following layers:
- `wings/`


### Preset: `equipment/ghast`
**This is preset is only supported on MC 1.21.6 and onward.**

Creates equipment models for happy ghast harnesses.
This expects textures for the following layers:
- `happy_ghast_body/`


### Preset: `equipment/horse`
Creates equipment models for horse armors and saddles.

This expects textures for the following layers:
- `horse_armor/`
- `horse_saddle/`
- `skeleton_horse_saddle/`
- `zombie_horse_saddle/`


### Preset: `equipment/humanoid`
Creates two-layers equipment models for humanoid armors.
This expects textures for the following layers:
- `humanoid/`
- `humanoid_leggings/`
- `humanoid_baby/` **(MC 26.1+)**


### Preset: `equipment/llama`
Creates equipment models for carpets.

This expects textures for the following layers:
- `llama_body/`


### Preset: `equipment/nautilus`
**This is preset is only supported on MC 1.21.11 and onward.**

Creates equipment models for nautilus armors and saddles.
This expects textures for the following layers:
- `nautilus_body/`
- `nautilus_saddle/`


### Preset: `equipment/saddle`
**This is preset is only supported on MC 1.21.5 and onward.**

Creates equipment models for a saddle which supports all animals.
This expects textures for the following layers:
- `camel_saddle/`
- `donkey_saddle/`
- `horse_saddle/`
- `mule_saddle/`
- `pig_saddle/`
- `skeleton_horse_saddle/`
- `strider_saddle/`
- `zombie_horse_saddle/`
- `nautilus_saddle/` **(MC 1.21.11+)**
- `camel_husk_saddle/` **(MC 1.21.11+)**

Providing all layers is not strictly required, however the generated json model still expects them all, and thus will show a missing texture if equipped to the wrong animal.


### Preset: `equipment/wolf`
Creates equipment models for wolf armor.

This expects textures for the following layers:
- `wolf_body/`



## Hook: `trim_pattern`
### Preset: `trim_pattern/humanoid`
Creates trim models for humanoid armors.
This expects textures for the following layers:
- `humanoid/`
- `humanoid_leggings/`
