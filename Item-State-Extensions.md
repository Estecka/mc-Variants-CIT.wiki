# Item State Properties

Item States (resources under the `items/` folder) are the vanilla way of changing an item's model. Those can be used to provide a second layer of variance to an item, on top of the modules from this mod.

See also: [Minecraft Wiki: Item Model Definition](https://minecraft.wiki/w/Items_model_definition)

> [!IMPORTANT]
> 
> Transforms used inside item states cannot be debugged using the `walkthrough` command, nor any other command.
>

> [!IMPORTANT]
> 
> The performance impact of using the property below is unknown, but is certainly worse than using similar properties inside a module.
> When possible, prefer letting the modules handle the different item variant.
> 
> So far the only known use case would be for [combinatorial models](https://github.com/Estecka/mc-Variants-CIT/issues/167#issuecomment-6445064477), which are not supported by this mod's asset generation.
>


## Property: `variants-cit:item_property`
**Usable in models:** `condition`, `range_dispatch`, `select`

Uses one of Variants-CIT's [item properties](https://github.com/Estecka/mc-Variants-CIT/wiki/Item-Properties) as a source of data, instead of a vanilla property.

Used in `condition`, this simply checks whether the property output some data.

Used in `select`, this expects the property to output a string.

Used in `range_dispatch`, this expects the property to output a number. All number types are accepted, but will be converted to float.
Note that string representations of numbers are *not* automatically accepted; use a [`parse_float`](./Transforms#transform-parse_int-parse_float-parse_long-parse_double) transform to do the conversion.

### Example
```jsonc
{
	"type": "select",
	"property": "variants-cit:item_property",
	"variants-cit:item_property": {
		"property": "dyed_color",
		"transform": {
			"function": "remap_number",
			"map": {
				"16711680‬": "red",
				"255":      "blue"
			}
		},
		"fallback": "white"
	},
	"cases": [
		{ "when": "white", "model": { "type": "model", "model": "item/white_dye"  } },
		{ "when": "red",   "model": { "type": "model", "model": "item/red_dye"    } },
		{ "when": "blue",  "model": { "type": "model", "model": "item/blue_dye"   } }
	],
	"fallback": { "type": "model", "model": "item/barrier" }

}
```

## Property: `variants-cit:precondition`
**Usable in models:** `condition`

Uses a Variants-CIT [Preconditions](./Precondition%20Cheat-Sheet) to check which model should apply.

### Example
```jsonc
{
	"type": "condition",
	"property": "variants-cit:precondition",
	"variants-cit:precondition": {
		"display_name": { "regex": ".*" },
		"lore": { "regex": ".*" },
	},
	"on_true":  { "type": "model", "model": "item/diamond" },
	"on_false": { "type": "model", "model": "item/barrier" }
}
```
